---
title: "Go Programlama Dili ve Uygulamaları"
category: [other]
---

# Go Programlama Dili ve Uygulamaları

<div>
<h2 dir="auto" tabindex="-1">Temel kavramlar</h2>
<ul dir="auto">
<li>Çevirici programlar, derleyiciler yorumlayıcılar</li>
<li>İşletim Sistemleri</li>
<li>IDE <em>(Integrated Development Environment)</em> programları</li>
<li>Temel sayı sistemleri</li>
<li>Go programlama dili hakkında temel bilgiler</li>
<li>Go ortamının kurulması</li>
<li>Hello, World programı</li>
<li>Fonksiyon bildirimi</li>
<li>Fonksiyonların çağrılması</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-tür-kavramı" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#t%C3%BCr-kavram%C4%B1" aria-hidden="true"></a>Tür kavramı</h2>
<ul dir="auto">
<li>Go’da temel türler</li>
<li>Tamsayı türleri, gerçek sayı türleri, <em>char</em> türü ve <em>boolean</em> türü</li>
<li>Değişkenler ve faaliyet alanı</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-fonksiyonlar" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#fonksiyonlar" aria-hidden="true"></a>Fonksiyonlar</h2>
<ul dir="auto">
<li>Fonksiyonların geri dönüş değerleri</li>
<li><em>return</em> deyimi</li>
<li>Fonksiyonların parametre değişkenleri</li>
<li>Matematiksel işlem yapan yararlı metotlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-sabitler" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#sabitler" aria-hidden="true"></a>Sabitler</h2>
<ul dir="auto">
<li>Sabit kavramı</li>
<li>Sabitlerin türleri</li>
<li>Tamsayı sabitleri</li>
<li>Gerçek sayı sabitleri</li>
<li>bool türden sabitleri</li>
<li>Karakter sabitleri</li>
<li>Escape sequence karakterler</li>
<li>Tamsayı sabitlerinin hexadecimal, binary ve octal gösterilişleri</li>
<li>Gerçek sayı sabitlerinin bilimsel gösterilişi</li>
<li>Sabit bildiriminde alttire karakterinin kullanımı</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-temel-operatörler" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#temel-operat%C3%B6rler" aria-hidden="true"></a>Temel Operatörler</h2>
<ul dir="auto">
<li>Operatörlerin sınıflandırılması</li>
<li>Operatör önceliği</li>
<li>Aritmetik Operatörler</li>
<li>Karşılaştırma operatörleri</li>
<li>Mantıksal operatörler</li>
<li>Mantıksal operatörlerin kısa devre davranışları</li>
<li>Atama operatörü</li>
<li>İşlemli atama operatörleri</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-kontrol-deyimleri" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#kontrol-deyimleri" aria-hidden="true"></a>Kontrol deyimleri</h2>
<ul dir="auto">
<li><em>if</em> deyimi</li>
<li><em>for</em> döngü deyimi</li>
<li><em>break</em> ve <em>continue</em> deyimleri</li>
<li><em>switch</em> deyimi</li>
<li><em>select</em> deyimi</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-tür-dönüştürmeleri" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#t%C3%BCr-d%C3%B6n%C3%BC%C5%9Ft%C3%BCrmeleri" aria-hidden="true"></a>Tür dönüştürmeleri</h2>
<ul dir="auto">
<li>Farklı türlerin birbirine atanması</li>
<li>İşlem öncesi otomatik tür dönüşümleri</li>
<li>Tür dönüştürme operatörü</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-paketler" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#paketler" aria-hidden="true"></a>Paketler</h2>
<ul dir="auto">
<li>Paket kavramı</li>
<li>Paket oluşturma</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-adres-kavramı" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#adres-kavram%C4%B1" aria-hidden="true"></a>Adres kavramı</h2>
<ul dir="auto">
<li>Adres kavramı</li>
<li>Stack ve heap alanları</li>
<li>Ömür <em>(storage duration)</em> kavramı</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-göstericiler-pointers" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#g%C3%B6stericiler-pointers" aria-hidden="true"></a>Göstericiler (Pointers)</h2>
<ul dir="auto">
<li>Gösterici kavramı</li>
<li>Gösterici kavramı</li>
<li>Gösterici parametreli fonksiyonlar</li>
<li><em>call by value</em> ve <em>call by value</em> kavramları</li>
<li>Göstericiye geri dönen fonksiyonlar</li>
<li>Göstericiyi gösteren göstericiler <em>(pointer to pointrs)</em></li>
<li><em>null</em> adres kavramı ve <em>nil</em> sabiti</li>
<li><em>nil</em> sabitinin (null adresin) kullanını</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-yapılar" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#yap%C4%B1lar" aria-hidden="true"></a>Yapılar</h2>
<ul dir="auto">
<li>Yapı bildirimleri</li>
<li>Yapı elemanlarına erişim</li>
<li>Yapı türünden göstericiler</li>
<li>Örnek yararlı yapılar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-rassal-sayı-üretimi" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#rassal-say%C4%B1-%C3%BCretimi" aria-hidden="true"></a>Rassal sayı üretimi</h2>
<ul dir="auto">
<li>Rassal sayı üretimi</li>
<li>Rassal sayı üretimi için kullanılan fonksiyonlar</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-goda-yazılarla-string-işlemler" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#goda-yaz%C4%B1larla-string-i%C5%9Flemler" aria-hidden="true"></a>Go&#8217;da yazılarla (string) işlemler</h2>
<ul dir="auto">
<li>String kavramı</li>
<li>Yaz ile işlem yapan Fonksiyonlar</li>
<li><em>strings</em> paketi</li>
<li>Yazılarla işlem yapan diğer paketler</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-temel-algoritma-analizi" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#temel-algoritma-analizi" aria-hidden="true"></a>Temel algoritma analizi</h2>
<ul dir="auto">
<li>Algoritmanın karmaşıklığı</li>
<li>Karmaşıklığın ölçütü</li>
<li>Karmaşıklığın gösterimine ilişkin notasyonlar</li>
<li><em>Big O</em> notasyonu ile çeşitli karmaşıklık durumlarının incelenmesi</li>
<li>O(1), O(logn), O(n), O(n * Logn), O(n ^ 2), O(n ^ 3), &#8230; , O(n ^ k) karmaşıklıkları</li>
<li>O(k ^ n), O(n!) gibi özel karmaşıklıklar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-diziler-arrays-ve-uygulamalar" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#diziler-arrays-ve-uygulamalar" aria-hidden="true"></a>Diziler <em>(Arrays)</em> ve uygulamalar</h2>
<ul dir="auto">
<li>Dizi tanımlama</li>
<li>Diziye ilişkin nesnelerin bellekteki durumu</li>
<li>Dizi elemanlarına erişim</li>
<li>Dizilere ilk değer verilmesi</li>
<li>Dizilerin fonksiyonlara geçirilmesi</li>
<li>Dizi döndüren fonksiyonlar</li>
<li>Dizilere ilişkin temel algoritmaların yazımı</li>
<li>Dizilere ilişkin yararlı fonksyionların yazımı</li>
<li>Dizilerde bazı sıralama algoritmaları: kabarcık sıralaması <em>(bubble sort)</em> ve seçerek sıralama <em>(selection sort)</em> algoritmaları</li>
<li>Yapı dizileri</li>
<li>Gösterici dizileri</li>
<li>Örnek programlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-slices" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#slices" aria-hidden="true"></a>Slices</h2>
<ul dir="auto">
<li>Slice kavramı</li>
<li>Slice tanımlama</li>
<li>Global slice fonksiyonları (len, cap, append, copy ve diğerleri)</li>
<li>Slice ile ilgili işlemler</li>
<li>Nil slice</li>
<li>Örnek uygulamalar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-range" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#range" aria-hidden="true"></a>range</h2>
<ul dir="auto">
<li>range kavramı</li>
<li>range anahtar söcüğü ve kullanımı</li>
<li>Örnek uygulamalar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-arayüzler-interfaces" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#aray%C3%BCzler-interfaces" aria-hidden="true"></a>Arayüzler (Interfaces)</h2>
<ul dir="auto">
<li>Arayüz kavramı</li>
<li>Arayüzlerin kullanını</li>
<li>Örnek uygulamlar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-hataların-ela-alınması-error-handling" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#hatalar%C4%B1n-ela-al%C4%B1nmas%C4%B1-error-handling" aria-hidden="true"></a>Hataların Ela Alınması (Error Handling)</h2>
<ul dir="auto">
<li>Standart error arayüzü</li>
<li>Standart fonksiyonlarda hata işlemleri</li>
<li>Hataların ele alınmasına yönelik fonksiyonların yazılması</li>
<li>Örnek uygulamalar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-çöp-toplayıcı-garbage-collector" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#%C3%A7%C3%B6p-toplay%C4%B1c%C4%B1-garbage-collector" aria-hidden="true"></a>Çöp Toplayıcı <em>(garbage collector)</em></h2>
<ul dir="auto">
<li>Nesnelerin ömürleri</li>
<li>Nesnelerin seçilebilir <em>(garbage collected)</em> duruma gelmesi</li>
<li>Çöp toplayıcı&#8217;nın çalışma biçimi</li>
<li>Çöp toplayıcıya ilişkin kullanılan bazı algoritmalar</li>
</ul>
<h2 dir="auto" tabindex="-1"><a id="user-content-programın-komut-satırı-argümanları" class="anchor" href="https://github.com/CSD-1993/Online-Go-Programlama-Dili-ve-Uygulamalari-Kursu-9-Eylul-2023/blob/main/kurs_icerigi.md#program%C4%B1n-komut-sat%C4%B1r%C4%B1-arg%C3%BCmanlar%C4%B1" aria-hidden="true"></a>Programın Komut Satırı Argümanları</h2>
<ul dir="auto">
<li>Program ve Process kavramları</li>
<li>Programın komut satırı argümanları</li>
<li>Progamın giriş noktası (entry point) olan main metodunun parametresi ve anlamı</li>
<li>Örnek uygulamalar</li>
</ul>
<h2>* <strong>Kurs ücreti duyuru sayfasında belirtilmektedir.</strong></h2>
<p>Bu kurs C ve Sistem Programcıları Derneği ve Sistem Bilgisayar işbirliği ile düzenlenmektedir.</p>
</div>
