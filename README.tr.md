# IBM QRadar ile Linux Yetki Yükseltme Tespiti

[English overview](README.md) · [Kural kataloğu](rules/README.md) · [AQL sorguları](queries/README.md)

Bu proje, Linux sisteminde gerçekleşen yetkili işlemlerin **auditd ile kaydedilmesini, QRadar'a iletilmesini, ayrıştırılmasını, korelasyonla tespit edilmesini ve SOC analisti tarafından incelenmesini** uçtan uca anlatır. Amaç yalnızca alarm üretmek değil, alarmın neden oluştuğunu anlayabilmektir.

## Nereden başlamalıyım?

| Adım | Ne yapıyoruz? | Rehber |
|---|---|---|
| 1 | Debian üzerinde auditd ve rsyslog ile veri topluyoruz. | [Kurulum ve kontrol](docs/01-lab-setup.md) |
| 2 | Audit alanlarını QRadar'da kullanılabilir hale getiriyoruz; KERN_MODULE için event mapping yapıyoruz. | [Parsing ve DSM](docs/02-parsing.md) |
| 3 | Root shell, kimlik değişimi, su ve MOTD olaylarını ayırıyoruz. | [Root shell ve MOTD](docs/03-root-shell.md) |
| 4 | Kernel modül işlemleri ve başarısız yükleme girişimleri için BB ve CRE kuralları oluşturuyoruz. | [Kernel modülü kuralları](docs/04-kernel-modules.md) |
| 5 | Test ediyoruz; hatalı kuralı düzeltiyoruz ve SOC incelemesi yapıyoruz. | [Test sonuçları ve triage](docs/05-validation.md) |

İngilizce teknik bölümlerde QRadar ekranındaki terimler korunmuştur. Aşağıdaki Türkçe anlatım ile birlikte ilerleyebilirsiniz.

## 1. Verinin kaynağını anlayalım

Debian üzerinde auditd kullanıyoruz. Örnek kurallar [audit.rules.example](lab/audit.rules.example) dosyasında yer alıyor. Üç ana anahtar var:

- `root_exec`: audit login kullanıcısı normal kullanıcı olan ve root yetkisiyle başarılı bir program çalıştıran kayıtlar.
- `identity_change`: UID/GID değiştiren syscall girişimleri; başarılı olanları QRadar'da filtreliyoruz.
- `kernel_modules`: çekirdek modülü ekleme/çıkarma syscall girişimleri.

`auid` oturumu başlatan kullanıcıyı takip eder; `euid=0` işlemin root etkili yetkisinde olduğunu gösterir. `auid=4294967295` atanmış login kimliği olmadığını ifade eder.

auditd ve rsyslog servisleri kontrol edilir. Örnekte TCP 514 üzerinden QRadar'a log gönderiliyor; üretim ortamı için korumalı taşıma ve değişiklik yönetimi gerekir. QRadar'da **Log Activity** ekranında Linux OS olayları görünmeden kural oluşturma aşamasına geçilmemelidir.

![Audit ve servis kontrolleri](evidence/host-health.jpg)

## 2. Parsing ve Event Mapping

**Admin → DSM Editor** veya örnek olaylardan DSM Editor açılır. Linux OS türü seçilir. Custom Event Properties alanında AUID, EUID, PID, PPID, Syscall, Success, Executable, Event ID, Module gibi değerler çıkarılır. Kuralda kullanılacak alanlar için **Enable for use in Rules, Forwarding Profiles and Search Indexing** seçeneği ve kapsam kontrol edilir.

Aynı audit işlemi farklı log satırlarına bölünebilir. Örneğin:

- `type=KERN_MODULE`: modül adı.
- `type=SYSCALL`: işlemin sonucu, syscall, PID, AUID ve çalıştırılan program.

Bu iki kaydı eşleştirmek için zaman damgası ve seri numarasından oluşan **tam Audit ID** kullanılır. Sadece son seri numarası kullanılmaz; reboot veya farklı zamanlarda aynı seri tekrar edebilir.

QRadar başlangıçta KERN_MODULE olayını Unknown Authentication Event olarak gösteriyordu. DSM Editor → **Event Mappings → +** bölümünde Event ID `KERN_MODULE` ve Event Category `Linux Auth Server` ikilisi, **Linux Kernel Module Activity** adlı QID ile eşleştirildi. Yeni loglarla doğrulandı.

![DSM mapping sonucu](evidence/dsm-mapped.jpg)

## 3. Root shell ile meşru yetkili işlemleri ayırma

Önce root process BB'si oluşturulur. Ardından sadece shell executable listesine uyan olaylar Root Shell Execution kuralına geçirilir. `su` başarısı ve kimlik değişimi olayları ile root shell olayını aynı kaynak IP, AUID ve audit oturum numarası üzerinden bir dakika içinde ilişkilendiriyoruz.

Başarılı `su` eşleşmesi bulunmayan root shell doğrudan saldırı değildir: eksik log, farklı yetki yükseltme yöntemi veya zaman penceresi dışında kalmış olay olabilir. Bu yüzden analist ham event ve süreç ağacını kontrol eder.

MOTD login otomasyonu da root ile dash/bash çalıştırabilir. Labda `/etc/update-motd.d/10-uname` akışı incelendi. Login otomasyonu için ayrı korelasyon ile olaylara bağlam kazandırıldı; tüm shell olaylarını körlemesine whitelist etmedik.

## 4. Kernel modülü tespitlerini kurma

QRadar'da **Offenses → Rules → Actions → New Event Rule** üzerinden uygun kural veya Building Block oluşturulur. Kural adları, AQL koşulları, sıralama ve eşik değerleri [kural kataloğunda](rules/README.md).

| BB / kural | İşlevi |
|---|---|
| Kernel Module Name Observed | Modül adı kaydını sınıflandırır. |
| Successful Kernel Module Load | Başarılı init_module/finit_module syscall kayıtlarını bulur. |
| Correlated Successful Kernel Module Load | Aynı kaynak IP + Audit ID ile iki farklı event adını eşleştirir. |
| Kernel Module Load from User Session | AUID normal kullanıcı, EUID root olan başarılı load olaylarına odaklanır. |
| Failed Kernel Module Load | Başarısız load syscall olaylarını bulur. |
| Failed Kernel Module Load via Unexpected Process | Beklenmeyen executable ile oluşan başarısız yüklemeleri yükseltir. |
| Multiple Failed Kernel Module Load Attempts | Aynı IP ve AUID için 5 dakika içinde en az 3 başarısız load olayını korele eder. |

Başarılı ve başarısız olaylarda aynı syscall değerleri (x86-64: 175 veya 313) kullanılır, fark `success=yes/no` alanıdır. 176 (`delete_module`) ayrı bir unload girişimidir; load kuralının içine karıştırılmaz.

## 5. Test ve analist bakış açısı

Labın en önemli üç örneği:

- **dummy/veth:** Kontrollü yüklemelerin modül adı ve başarılı syscall kaydı aynı Audit ID ile geldi. Kullanıcı oturumu kuralının event ve offense sayacı bir arttı.
- **cpuid:** İlk bakışta yetkili modül yükleme. Parent PID incelemesi kernel paket güncellemesindeki `intel-microcode` pre-install scriptini gösterdi. Beklenen bir işlem olduğu anlaşıldı.
- **Üç başarısız girişim:** Geçersiz dosya tanıtıcısıyla yapılan kontrollü syscall testleri başarılı yükleme gerçekleştirmedi. Failed BB üç olayı yakaladı. İlk eşik kuralı 0 sonuç verirken, BB'yi doğrudan stateful testin içine alan son tasarım 1 sonuç verdi.

![Düzeltilmiş eşik testi](evidence/failed-threshold-rule.jpg)

![Bir korelasyon eşleşmesi](evidence/failed-threshold-match.jpg)

Alarm incelerken: **Kim? Hangi host? Hangi süreç? Hangi işlem? Başarılı mı? Öncesinde paket güncellemesi veya yönetim işlemi var mı?** sorularını yanıtlayın. Audit ID üzerinden kayıtları birleştirin, PID/PPID ile süreç kökenini araştırın, offense'e dahil edilen olayları kontrol edin. Tek başına alarmı saldırı kanıtı olarak kabul etmeyin.

## Sonuç ve sınırlar

Bu bir lab çalışmasıdır. Belirli bir CVE'nin exploit edildiğini kanıtlamaz; davranışsal tespit ve SOC incelemesine odaklanır. Kurallar manuel kurulacak şekilde dosyalara aktarılmıştır; otomatik QRadar import paketi değildir. Örnek yapılandırmalar, regex ve AQL sorgularını kendi ortamınızda doğrulayın.

Hazır sorgular: [AQL hunting](queries/README.md) · Teknik kaynaklar: [References](docs/references.md)

**Ayberk Kurtuluş**
