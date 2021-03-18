# GİRİŞ

Tavlama Benzetimi Algoritması ile Türkiye’nin 81 İlinin En Kısa Turunun Bulunması projesi “Microsoft Visual Studio” ve “C#” programlama dili kullanılarak hazırlanmıştır.  Bu proje bir konsol uygulamasıdır. Türkiye’nin illeri arasındaki mesafeler Karayolları Genel Müdürlüğü resmi sitesinden “İller Arası Mesafe Cetveli” kullanılarak hesaplanmıştır.

## Tavlama Benzetimi
	TB algoritması,  ilk  olarak  1983  yılında  Kirkpatrick,  Gelatt  ve  Vecchi tarafından sunulmuş olup,  optimizasyon  problemlerinin  çözümü  için  geliştirilmiş  bir  yerel  arama algoritmasıdır. 
TB algoritması  adını  erimiş  metalin  soğutulması  işlemi  olan,  tavlama  işleminden almaktadır. Bu işlemde metalik yapıdaki kusurları azaltmak için bir materyal ısıtılır, daha büyük kristal boyuta ve minimum enerji ile katı kristal duruma yavaşça soğutulur. Tavlama işlemi, sıcaklığın ve soğuma katsayısının dikkatlice kontrolünü gerektirir. Tavlama işlemi sonucunda oluşan kristalleşme, metalin mekanik özelliklerini iyileştiren moleküler  yapısındaki  değişikliklerle  oluşmaktadır.  Tavlama  işlemindeki  ısının davranışı,  optimizasyondaki  kontrol  parametresiyle  aynı  gibi  görülür.  Isının,  daha  iyi sonuçlara doğru algoritmaya rehberlik eden bir rolü vardır. Bu durum ancak kontrollü bir tutum  içinde,  ısının  kademeli  olarak  düşürülmesiyle  yapılabilir.  Eğer  ısı aniden düşürülürse, algoritma lokal minimum ile durur. TB algoritması; birçok değişkene sahip fonksiyonların maksimum veya minimum değerlerinin bulunması için, özellikle de birçok  yerel  minimuma  sahip  doğrusal  olmayan  fonksiyonların  minimum  değerlerinin bulunması için tasarlanmıştır. 
Tavlama benzetimi algoritmasında; sıcaklık, sıcaklığın düşürülmesi, tekrar işlemi (döngü) gibi parametreler vardır. Algoritmada bir başlangıç aday çözümü belirlenip, bu çözüm başlangıçta  en  iyi  çözüm olarak  kabul  edilir.  Başlangıç  aday  çözümünün  kopyasına “tweak”  işlemi  (başlangıç  aday  çözümüne  ufak  bir  değişiklik  yaparak  yeni  bir  çözüm üretme  işlemi)    uygulanır.  Daha  sonraki  adımlarda  ise  en  iyi  çözüm  kabul  edilen başlangıç aday çözümü ile yeni üretilen çözümün hangisinin daha iyi olduğu (kaliteleri) veya 0-1 arasında üretilen bir rassal sayının <𝑒((Kalite(Y)− Kalite(B))/sıcaklık)  durumu araştırılır.  Eğer  yeni  sonuç  daha  iyi  ise  en  iyi  çözüm  olarak  yeni  çözüm  atanır.  Sıcaklık parametresi,   tavlama  yönteminde  başlangıçta  belirlenen  bir  değerdir.  Bu  değer, oluşturulan  döngünün  sonunda,  belirli  bir  oranda  (sıcaklığın  düşürülme  parametresi kadar) azaltılır. Bu işlemler en iyi çözüm bulunana kadar veya algoritmanın çalıştırılması için belirlenen  bir süre bitene kadar veya sıcaklık parametresi sıfır veya sıfırdan küçük olana kadar sürdürülebilir.



## Başlangıç Çözüm Algoritması
	Programda başlangıç çözümü oluşturma algoritması olarak iki farklı algoritma kullanılıyor. Bu iki algoritmanın ilki minimum turu bulmaya odaklı olan ve daha başarılı bir sonuç elde edilmesini sağlayan bir yöntem iken, ikinci algoritma ise rastgele tur oluşturur. Program sonucunda daha başarılı olduğu için ilk algoritma kullanılıyor. 
İyileştirilmiş Algoritma Adımları:
1.	Veri tabanındaki ilk şehri (01 Plaka Adana) başlangıç ve bitiş noktası olarak belirle.
2.	Bulunulan şehirden gidilebilecek ve henüz gidilmemiş olan en yakın şehri seç ve git.
3.	Gidilen mesafeyi toplam mesafeye ekle.
4.	Tüm illere gidildi mi? Kontrol et. Eğer gidildiyse bir sonraki adıma devam et, gidilmediyse adım 2 ye dön.
5.	Bulunulan şehirden başlangıç şehrine git ve gidilen mesafeyi toplam mesafeye ekle.
6.	Algoritmayı bitir.

Rastgele Algoritma Adımları:
1.	İl sayısı boyutunda bir dizi oluştur.
2.	Dizi[i] değerine 0-81 arasında tamsayı değeri ata.
3.	Diziyi karıştır.
4.	Dizinin ilk elemanını turun başlangıç ve bitiş şehri olarak ata.
5.	Dizinin sonraki elemanına eşit gelen şehre git ve mesafeyi toplam mesafeye ekle.
6.	Tüm illere gidildi mi? Kontrol et. Eğer gidildiyse bir sonraki adıma devam et, gidilmediyse adım 4’e dön.
7.	Bulunulan şehirden başlangıç şehrine git ve gidilen mesafeyi toplam mesafeye ekle.
8.	Algoritmayı bitir.

## Tavlama Benzetimi Çözüm Algoritması
	Tavlama benzetimi algoritmasındaki değişkenlerden ikisi sıcaklık ve sıcaklık değiştirmeden önce yapılan iterasyon sayısıdır. Sıcaklık ve iterasyon sayısının kontrollü bir şekilde arttırılmasıyla beraber daha başarılı sonuçlar gözlemlenmiştir. Sıcaklığı fazla yükseltmek sıçramaların daha uzağa gitmesi sebebiyle sonucu minimumdan uzaklaştırmıştır, bu sebeple sıcaklık başlangıç değeri “100” olarak belirlenmiştir. İterasyon sayısı ideal bir sonuç için “10000” olarak belirlenmiştir (iterasyon sayısının arttırılması algoritmanın çalışma süresini uzattığı için daha yüksek belirlenmemiştir).
	İyileştirilmiş başlangıç çözümü ile algoritma başlatılır. Sıcaklık değeri 3’ düşene kadar döngü döner ve her 10000 iterasyon sonrası sıcaklık değeri 1 eksiltilir.  O anki kabul edilen çözüm üzerindeki en büyük uzunluk değeri bulunur ve çözüm içerisinden rastgele bir şehir seçilir. Bu iki şehrin turdaki konumları değiştirilir ve çözüm tekrar hesaplanır. Bulunan tur uzunluğu o anki kabul edilen turdan daha kısa ise yeni çözüm direkt olarak kabul edilir ve o iterasyon sona erer. Eğer bulunan tur, kabul edilen turdan daha büyük ise o zaman 0,1 arasında rastgele bir sayı üretilir ve e^delta/sıcaklık üretilen rastgele sayıdan büyük mü diye kontrol edilir ve eğer büyük ise kabul edilir ve o anki çözümümüz değişmiş olur, değil ise kabul edilmez ve iterasyon sona erer(delta=kabul edilen çözüm-karşılaştırılan çözüm). Her “daha iyi” sonuçta en iyi sonuçla karşılaşma yapılır ve gerekirse güncellenir.


# SONUÇ
	Elde edilen sonuçlara bakılarak farklı sıcaklık ve farklı iterasyon değerlerinin programın çalışma süresi ile sonuç turunu etkilediği gözlemlendi. Başlangıç sıcaklığını yükseltmek sonucu çoğu derlemede başarıdan uzaklaştırırken, başlangıç iterasyon sayısını yükseltmek sonucu iyileştirerek sürenin uzamasına sebep oldu. 
	En başarılı sonuç ise 11125 km’lik  16 - 77 - 67 - 74 - 78 - 37 - 57 - 55 - 52 - 28 - 69 - 25 - 49 - 13 - 12 - 62 - 23 - 44 - 46 - 80 - 33 - 7 - 15 - 32 - 64 - 20 - 48 - 9 - 35 - 45 - 10 - 17 - 22 - 39 - 59 - 34 - 41 - 54 - 81 - 14 - 6 - 71 - 18 - 19 - 5 - 60 - 66 - 40 - 68 - 51 - 50 - 38 - 58 - 24 - 29 - 61 - 53 - 8 - 75 - 36 - 76 - 4 - 65 - 30 - 73 - 56 - 72 - 21 - 47 - 63 - 2 - 27 - 79 - 31 - 1 - 70 - 42 - 3 - 43 - 26 - 11 – 16 turu elde edildi.
 


## KAYNAKÇA

•	Gezgin Satıcı Problemlerinin Metasezgiseller ile Çözümü
İstanbul Üniversitesi İşletme Fakültesi Dergisi
September 2014

https://www.researchgate.net/publication/327680402_Gezgin_Satici_Problemlerinin_Metasezgiseller_ile_Cozumu

•	The Theory and Practice of Simulated Annealing
April 2006

https://www.researchgate.net/publication/225260290_The_Theory_and_Practice_of_Simulated_Annealing

•	Traveling Salesman
October 2017

https://www.researchgate.net/publication/320271929_Traveling_salesman

•	Türkiye Karayolları Genel Müdürlüğü
İller Arası Mesafe Cetveli

https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwiY26bfr6PtAhVI1xoKHRZFBHcQFjAAegQIBRAC&url=https%3A%2F%2Fwww.kgm.gov.tr%2FSiteCollectionDocuments%2FKGMdocuments%2FRoot%2FUzakliklar%2Filmesafe.xls&usg=AOvVaw1nR68WmkiS1DkVMFudylYF
