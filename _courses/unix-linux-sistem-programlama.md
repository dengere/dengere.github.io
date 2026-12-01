---
title: "Unix/Linux Sistem Programlama"
category: [linux, system, c]
---

# Unix/Linux Sistem Programlama

<div>
<p><span style="color: #0000ff;"><a style="color: #0000ff;" href="https://us02web.zoom.us/meeting/register/qkuxsIeRRoCW5GKDRRCGqA#/registration"><strong>Kursumuza ön kayıt yaptırmak için bu bağlantıyı kullanabilirsiniz.</strong></a></span></p>
<p><strong>Açıklama:</strong> Bu kurs UNIX sistemlerinin üzerinde sistem programlama faaliyetlerini yürütecek kişilere yöneliktir. Konular genel olarak tüm UNIX sistemlerini içerecek biçimde ele alınıp açıklanmakta ve sistemler arasındaki farklılıklar ayrıca değerlendirilmektedir.</p>
<p><strong>Online UNIX/Linux Sistem Programlama Kurs İçeriği(560 Saat)</strong></p>
<p><strong>Temel Kavramlar</strong></p>
<ul>
<li>Kurs için gereken temel kavramların gözden geçirilmesi</li>
<li>Kaynak yöneticisi olarak işletim sistemleri</li>
<li>İşletim sistemlerinin tarihsel gelişimi</li>
<li>UNIX türevi sistemlerin tarihsel gelişimi</li>
<li>Özgür Yazılım ve Açık Kaynak Kod akımları</li>
<li>UNIX türevi sistemlere yönelik standartlar</li>
<li>Dağıtım (distribution) kavramı.</li>
<li>Belli başlı Linux dağıtımları ve bu dağıtımlar arasındaki ilişkiler</li>
<li>Proses kavramı</li>
<li>Proseslerin kontrol blokları</li>
<li>Çok prosesli (multiprocessing) çalışma ve zaman paylaşımlı (time sharing) CPU kullanımı</li>
<li>Preemptive işletim sistemlerinin temel özellikleri</li>
<li>Kavramsal olarak POSIX fonksiyonları, Standart C Fonksiyonları ve işletim sisteminin sistem fonksiyonları</li>
<li>POSIX fonksiyonlarında başarısızlık durumunun tespit edilmesi ve eele alınması</li>
</ul>
<p><strong>Login İşlemleri</strong></p>
<ul>
<li>Sisteme giriş ve login işlemi</li>
<li>Kullanıcı ve grup kavramları</li>
<li>Kullanıcı ve grup isimleri</li>
<li>Login sırasında yapılan kontroller</li>
<li>Linux dizin yapısının incelenmesi (/bin dizini, /lib dizini, /usr dizini, /mnt dizini, …)</li>
</ul>
<p><strong>Temel Dosya İşlemleri</strong></p>
<ul>
<li>Proseslerin kullanıcı ve grup id’leri</li>
<li>Proseslerin ek grup id’leri (supplemantary group ids)</li>
<li>Kullanıcı ve grup bilgilerinin elde edilmesi</li>
<li>Yol ifadelerinin anlamı, mutlak ve göreli yol ifadeleri</li>
<li>Prosesin çalışma dizininin (current working directory) anlamı, elde edilmesi ve değiştirilmesi</li>
<li>UNIX/Linux sistemlerinde dosya işlemleri ve temel POSIX dosya fonksiyonları (open, read, write, lseek, close)</li>
<li>Dosyaların ve dizinlerin erişim hakları ve anlamları</li>
<li>Ayrıcalıklı (root) erişim hakkına sahip prosesler</li>
<li>Dosya bilgilerinin elde edilmesi ve stat fonksiyonları</li>
<li>Yardımcı dosya fonksiyonları (chmod, remove, chown, …)</li>
<li>Dizinler üzerinde işlemler (dizinlerin yaratılması, yok edilmesi, dizinlerin erişim özellikleri, …)</li>
<li>Dizin içerisindeki girişlerin elde edilmesi</li>
<li>Dizin ağacının özyinelemeli olarak dolaşılması</li>
</ul>
<p><strong>Önbellek (cache) Kavramı ve Linux Çekirdeğinin Uyguladığı Önbellek Mekanizmaları</strong></p>
<ul>
<li>Önbellek sistemleri</li>
<li>Linux çekirdeğinde “buffer cache” ve page cache” sistemleri</li>
<li>Kullanıcı modundaki (user mode) dosya işlemlerinde gerçekleştirilen ön bellek (tampon) sistemleri</li>
<li>C Programlama Dilinin stdio kütüphanesi tarafından uygulanan önbellek mekanizması</li>
<li>stdin, stdout ve stderr dosyalarının kullanıcı düzeyinde önbelleklenmesi</li>
<li>Linux çekirdeğinin “page cache”, “dentry cache” ve “i-node cache” sistemleri</li>
</ul>
<p><strong>Dosya Yönlendirmeleri</strong></p>
<ul>
<li>Dosya betimleyicilerinin (file descriptors) anlamı</li>
<li>Linux çekirdeğinde dosya nesneleri ve dosyalara ilişkin veri yapıları</li>
<li>Dosya yönlendirmesinin yapılması (dup ve dup2 fonksiyonlarının kullanımı)</li>
<li>stdin, stdout ve stderr dosyalarının yönlendirilmesi</li>
</ul>
<p><strong>İşlemcilerin Koruma Mekanizmaları ve KullanıcıModu (User Mode) / Çekirdek Modu (KernelMode) Proses Kavramı</strong></p>
<ul>
<li>Koruma mekanizmasının anlamı</li>
<li>Bellek ve komut korumaları</li>
<li>Proseslerin bellek izolasyonu hakkında temel bilgiler</li>
<li>Çekirdeğin kendini kullanıcı modundaki (user mode) prosesler tarafından koruması</li>
<li>Kullanıcı modu (user mode) ve çekirdek modu (kernel mode) kavramları</li>
<li>Prosesin kullanıcı modundan çekirdek moduna geçmesi ve geri dönmesi (user mode/kernel mode transition)</li>
</ul>
<p><strong>İşlemcilerin Sayfalama (Paging) Mekanizmları ve Sanal Bellek (Virtual Memory) Kullanımı</strong></p>
<ul>
<li>İşlemcilerin sayfalama mekanizması</li>
<li>Intel ve ARM işlemcilerinde sayfalama mekanizması</li>
<li>Sayfa tabloları (page tables)</li>
<li>Çok prosesli çalışmalarda sayfa tablolarının organizasyonu</li>
<li>Sayfalama için kullanılan içsel kesmeler</li>
<li>Sanal bellek mekanizması</li>
<li>Linux çekirdeğinin sanal bellek gerçekleştirimi hakkında temel bilgiler</li>
<li>32 bit ve 64 bit Linux proseslerinin sanal belleğe yüklenmesi</li>
<li>Linux sistemlerinde proseslerin bellek alanlarının izole edilmesi</li>
</ul>
<p><strong>Proseslerin Yaratılması ve Proseslerle İlgili Temel İşlemler</strong></p>
<ul>
<li>Üst (parent) ve alt proses (child) kavramları</li>
<li>Proseslerin id değerleri</li>
<li>fork fonksiyonunun kullanımı</li>
<li>fork işleminin çekirdek tarafından gerçekleştirilmesi</li>
<li>fork işleminde üst prosesten alt prosese aktarılan bilgiler</li>
<li>exec işleminin anlamı</li>
<li>exec fonksiyonları</li>
<li>fork ve exec fonksiyonlarının birlikte kullanılması</li>
<li>Prosesler üzerine işlemler yapan POSIX fonksiyonları</li>
<li>Proseslerin exit kodları ve anlamı</li>
<li>Alt proseslerin beklenmesi ve wait fonksiyonları</li>
<li>init prosesi</li>
<li>Hortlak (zombie) prosesler, hortlaklığın nedeni ve ortadan kaldırılması</li>
<li>Öksüz (orphan) prosesler</li>
<li>Proseslerin kod, data ve stack alanları</li>
</ul>
<p><strong>Proseslerin Çevre Değişkenleri (Environment Variables)</strong></p>
<ul>
<li>Proseslerin çevre değişkenlerinin anlamı ve önemi</li>
<li>Çevre değişkenlerinin değerlerinin elde edilmesi ve değiştirilmesi</li>
<li>Prosesin çevre değişken listesinin elde edilmesi</li>
<li>Çevre değişkenlerinin Linux çekirdeği tarafından organize edilme biçimleri</li>
<li>Çevre değişkenlerinin alt proseslere aktarılması</li>
</ul>
<p><strong>Prosesler Arası Haberleşmeler (Interprocess</strong> <strong>Communications</strong><strong>)</strong></p>
<ul>
<li>Prosesler arası haberleşmenin anlamı ve önemi</li>
<li>İsimli ve isimsiz boru haberleşmeleri (named/unnamed pipes)</li>
<li>Boru haberleşmeleri yoluyla client/server tarzı uygulamalar</li>
<li>Linux çekirdeğinin boru haberleşmesini sağlama biçimi</li>
<li>Paylaşılan bellek alanları (shared memory) yoluyla prosesler arası haberleşme</li>
<li>Paylaşılan bellek alanlarının System 5 ve modern POSIX fonksiyonlarıyla oluşturulması</li>
<li>Paylaşılan bellek alanlarının Linux çekirdeği tarafından gerçekleştirimi</li>
<li>Paylaşılan bellek alanlarında senkronizasyon sorunu</li>
<li>Bellek tabanlı dosyalar (memory mapped files)</li>
<li>Mesaj kuyrukları yöntemi</li>
<li>Mesaj kuyruklarının System 5 ve modern POSIX fonksiyonlarıyla oluşturulması ve kullanılması</li>
<li>Aynı makinenin prosesleri arasında haberleşmede kullanılan diğer yöntemler</li>
</ul>
<p><strong>Thread’lerle İşlemler</strong></p>
<ul>
<li>Genel olarak thread kavramı</li>
<li>Thread’lerin kullanılma gerekçeleri</li>
<li>POSIX&#8217;in pthread kütüphanesinin tanıtımı</li>
<li>Thread’lerin yaratılması ve ve sonlanması</li>
<li>Thread’lerin özellikleri (thread attributes)</li>
<li>Thread’lerin sonlanmasının beklenmesi</li>
<li>Thread’lerin yok edilmesi (therad cancellation)</li>
<li>Thread’lerin bloke olması</li>
<li>Çok thread’li uygulamalar</li>
<li>Thread’ler arası haberleşmeler</li>
<li>Thread senkronizasyonun anlamı</li>
<li>Mutex senkronizasyon nesnelerinin kullanımı</li>
<li>Mutex özelliklerinin değiştirilmesi</li>
<li>Semaphore senkronizasyon nesnelerinin kullanımı</li>
<li>Farklı proseslerin thread’leri arasında senkronizasyon</li>
<li>Okuma/yazma kilitleri</li>
<li>Koşul Değişkenleri condition variables)</li>
<li>Interlock işlemleri</li>
<li>Kilitlenmeye yol açmayan veri yapıları (lock-free data sturctures) hakkında temel bilgiler</li>
<li>Thread’e özgü alanlar (thread specific data)</li>
<li>Fonksiyonların thread güvenliliği (thread safety)</li>
<li>Linux çekirdeğinin thread gerçekleştirimi</li>
<li>POSIX thread çizelgelemesi ve thread öncelikleri</li>
<li>Linux sistemlerinde thread çizelgelemesinin ayrıntıları</li>
<li>Thread havuzları (thread pools) ve thread havuzlarının gerçekleştirimleri</li>
</ul>
<p><strong>Sinyal (Signal) İşlemleri</strong></p>
<ul>
<li>Sinyal kavramı</li>
<li>POSIX sinyallerinin tanıtımı</li>
<li>Sinyallerin oluşması ve proseslere gönderilmesi</li>
<li>Sinyallerin ele alınması, signal ve sigaction fonksiyonlarının kullanımı</li>
<li>Proseslere sinyal gönderilmesi ve kill fonksiyonun kullanımı</li>
<li>Sinyallerin bloke edilmesi</li>
<li>Sinyaller ve thread’ler</li>
<li>Gerçek zamanlı sinyaller</li>
<li>Sinyaller yoluyla proses senkronizasyonu</li>
<li>Sinyaller tarafından kesilen sistem fonksiyonlarının yeniden başlatılması</li>
</ul>
<p><strong>Proseslere İlişkin Ayrıntılar</strong></p>
<ul>
<li>Proses grupları</li>
<li>Terminal Kavramı</li>
<li>Oturum (session) kavramı</li>
<li>İş (job) kavramı ve iş kontrol sinyalleri</li>
</ul>
<p><strong>Proseslerin Kaynak Kullanımı</strong></p>
<ul>
<li>Proseslerin kullandığı kaynaklar</li>
<li>Proseslerin kaynak limitlerinin elde edilmesi ve değiştirilmesi</li>
<li>Proseslerin kaynak kullanımlarının sınırlandırılması</li>
</ul>
<p><strong>Daemon Prosesler (Linux Servis Programları)</strong></p>
<ul>
<li>Daemon kavramı ve daemon proseslerin aşağı seviyeli incelenmesi</li>
<li>Daemon’ların yazımı ve kullanımı</li>
<li>Daemon’lara ilişkin ayrıntılı işlemler</li>
</ul>
<p><strong>Linux Sistemlerinde Proseslere İlişkin Yetenekler (Proc</strong><strong>ess</strong><strong> Capabilities)</strong></p>
<ul>
<li>Linux sistemlerinde proses yetenekleri (process capabilities) kavramı</li>
<li>Proses yeteneklerinin listesi ve anlamı</li>
<li>Proses yeteneklerinin set edilmesi ve üst prosesten alt prosese aktarılması</li>
</ul>
<p><strong>Sistemlerinde Tarih ve Zaman İşlemleri</strong></p>
<ul>
<li>Tarih ve zaman işlemleri yapan standart C fonksiyonları ve POSIX fonksiyonları</li>
<li>Bölgesel ayarlar ve locale işlemleri</li>
<li>Linux çekirdeğinde zamanlama işlemleri</li>
<li>Sistem zamanının güncellenmesi</li>
</ul>
<p><strong>Sistemlerinde Statik ve Dinamik (Shared) Kütüphaneler</strong></p>
<ul>
<li>Kütüphane (library) kavramı</li>
<li>Statik ve dinamik kütüphaneler arasındaki farklılıklar</li>
<li>Statik kütüphanelerin yaratılması ve kullanılması</li>
<li>Dinamik kütüphanelerin yaratılması ve kullanılması</li>
<li>Dinamik kütüphanelerin yüklenmesi</li>
<li>Konumdan bağımsız kod (position independent code) kavramı</li>
<li>Dinamik kütüphanelerde versiyonlama</li>
<li>Dinamik kütüphane kullanan uygulamaların konuşlandırılması</li>
<li>Dinamik kütüphanelerin programın çalışma zamanı sırasında dinamik biçimdeyüklenmesi ve kullanılması</li>
<li>Dinamik kütüphaneler konusunda kullanılan yardımcı programlar</li>
</ul>
<p><strong>İleri Dosya İşlemleri</strong></p>
<ul>
<li>Proseslerin kök dizinleri</li>
<li>Dosya özelliklerinin değiştirilmesi</li>
<li>Dosyaların kilitlenmesi (file locks)</li>
<li>Dosya sistemi üzerinde gerçekleşen olayların ele alınması</li>
<li>Asenkron dosya işlemleri</li>
<li>select ve poll fonksiyonlarının kullanımı</li>
<li>Dosya delikleri (file holes)</li>
<li>Dosya tamponlarının yönetilmesi</li>
<li>Dosya sisteminin mount edilmesi</li>
<li>Otomatik mount işlemleri</li>
<li>Linux çekirdeğinin mount işlemlerini ele alma biçimi</li>
</ul>
<p><strong>UNIX/Linux Sistemlerinde Soket Programlama</strong></p>
<ul>
<li>Bilgisayar ağları hakkında temel bilgiler</li>
<li>Haberleşme protokollerine kısa bir bakış</li>
<li>IP protokol ailesi</li>
<li>OSI katmanları ve IP protokol ailesi katmanları</li>
<li>Berkeley soket arayüzü ve soket kütüphanesinin kullanımı</li>
<li>TCP/IP client/server programlama</li>
<li>Client/server programlamadaki mesa formatları</li>
<li>Çok client’lı uygulamalar ve çok client’lı uygulamalarda izlenecek stratejiler</li>
<li>IP protokol ailesinin uygulama katmanına ilişkin bazı protokolleri hakkında açıklamalar (telnet, pop3, imap, http &#8230;) ve bunlara ilişkin client programların yazımı</li>
<li>UDP/IP uygulamaları</li>
<li>UNIX domain soketlerinin kullanımı</li>
<li>Ölçeklenebilir (scaleable) dağıtık uygulamaların gerçekleştirilmesine yönelik stratejiler</li>
<li>Linux çekirdeğinin protokol mimarisi (Linux TCP/IP stack)</li>
<li>Network sniffer programlar ve pcap kütüphanesinin kullanımı</li>
</ul>
<p><strong>Proc ve Sys Dosya Sistemleri</strong></p>
<ul>
<li>Proc ve Sys dosya sistemlerinin tanıtımı</li>
<li>Proc ve Sys dosya sistemlerinin girişlerinin anlamı</li>
<li>Proc ve Sys dosya sistemlerinin okunması ve yazılması</li>
<li>Proc ve Sys Dosya sistemlerinin Linux çekirdeği tarafından gerçekleştirimi</li>
</ul>
<p><strong>X Window Sistemleri ve GUI Çalışma Modeli</strong></p>
<ul>
<li>XWindow Sistemlerinin Genel Yapısı ve GUI çalışma modeli</li>
<li>XWindow sistemlerinde aşağı seviyeli GUI işlemlerinin temelleri</li>
<li>XWindow sistemleri üzerine kurulu olan yüksek seviyeli GUI kütüphanelerine ilişkin temel bilgiler</li>
</ul>
<p><strong>Object ve Executable Dosya Formatları</strong></p>
<ul>
<li>Object dosya ve executable dosya kavramları</li>
<li>ELF formatının incelenmesi</li>
<li>ELF formatı üzerinde işlem yapan programlar</li>
<li>GNU BFD kütüphanesinin temel kullanımı</li>
<li>Object dosyaların link edilmesi</li>
<li>Relocation işlemi</li>
<li>Flat binary dosyaların oluşturulması</li>
</ul>
<p><strong>Linux&#8217;ta Kullanılan Dosya Sistemlerinin Disk Organizasyonları</strong></p>
<ul>
<li>Linux sistemlerinin kullandığı dosya sistemlerinin tanıtımı</li>
<li>Linux&#8217;ta disk sektörlerinin okunması ve yazılması</li>
<li>Loopback aygıtlar</li>
<li>I-Node tabanlı dosya sistemlerinin disk organizasyonları</li>
<li>Dosyaların i-node bilgileri</li>
<li>Hard link ve soft link kavramları</li>
<li>Ext-2, Ext-2 ve Ext-4 sistemlerinin disk organizasyonu ve bu dosya sistemlerinin aşağı seviyeli incelenmesi</li>
</ul>
<p><strong>Linux Sistemlerinde Boot Süreci</strong></p>
<ul>
<li>Linux sistemlerinin boot edilmesi</li>
<li>Boot sürecinin ayrıntıları</li>
<li>Çekirdeğin boot parametreleri (kernel boot parameters)</li>
<li>Çekirdek imaj dosyasının yüklenmesi</li>
<li>Boot işlemi sırasında işlem gören çeşitli sistem dosyaları ve işlevleri</li>
<li>Boot işleminden sonra yaratılan temel prosesler</li>
</ul>
<p><strong>Linux Çekirdek Kodlarının İncelenmesi</strong></p>
<ul>
<li>Linux çekirdek kodlarının dizin organizasyonu</li>
<li>Linux çekirdek kodlarının genel yazım biçimi</li>
<li>Linux çekirdek kodlarında kullanılan temel veri yapıları</li>
<li>Linux çekirdeğindeki dinamik tahsisat sistemleri (buddy allocator, slab allocator, …)</li>
<li>Linux çekirdekleri arasındaki versiyon farklılıkları</li>
</ul>
<p><strong>Linux Çekirdeğinin Yeniden Derlenmesi</strong></p>
<ul>
<li>Linux çekirdeğinin derlemesi</li>
<li>Linux modüllerinin eklenip çıkartılması</li>
<li>Linux kaynak kodlarında değişiklikler yapılması</li>
</ul>
<p><strong>Linux Aygıt Sürücüleri</strong></p>
<ul>
<li>Aygıt sürücülerin anlamı</li>
<li>Linux aygıt sürücü mimarisinin tanıtımı</li>
<li>Linux çekirdek modüllerinin yazımı</li>
<li>Çekirdek modüllerinin yüklenmesi ve boşaltılması</li>
<li>Karakter aygıt sürücülerinin yazımı</li>
<li>Aygıt sürücülerde senkronizasyon işlemleri</li>
<li>Aygıt sürücülerde bekleme kuyruklarının yaratılması ve bloke işlemlerinin sağlanması</li>
<li>Aygıt sürücülerde bellek tahsisatları</li>
<li>Aygıt sürücülerin IO portlarını kullanması</li>
<li>Aygıt sürücülerde kesme işlemlerinin yönetilmesi</li>
<li>Blok aygıt sürücülerinin yazımı</li>
<li>Blok aygıt sürücülerinde bellek haritalaması ve DMA kullanımı</li>
<li>USB aygıt sürücüleri</li>
</ul>
<p><span style="color: #0000ff;"><a style="color: #0000ff;" href="https://us02web.zoom.us/meeting/register/qkuxsIeRRoCW5GKDRRCGqA#/registration"><strong>Kursumuza ön kayıt yaptırmak için bu bağlantıyı kullanabilirsiniz.</strong></a></span></p>
<p>*Kurs ücreti duyuru sayfasında belirtilmektedir.</p>
<p><strong>* Kursumuz gerçek zamanlıdır. Derslerimiz interaktif olarak yapılmaktadır.</strong></p>
<p><strong>Bu kurs C ve Sistem Programcıları Derneği ve Sistem Bilgisayar işbirliği ile düzenlenmektedir.</strong></p>
</div>
