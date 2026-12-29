# Claude Opus 5.6 testi: kullandığım 4 prompt

Aynı prompt'ları beş modele de verdim: Claude Opus 5.6, Opus 5.5, Fable 5.2, GPT-6.3 Astra ve GPT-6.2 Sol.

- **Araçlar:** Claude modelleri Claude Code'da, GPT modelleri Codex'te; her çalıştırma boş bir klasörde, yeni oturumda.
- **Seviye:** hepsinde High. Web araması açık, hafıza kapalı.
- **Sayılan sonuç:** her modelin ilk sonucu.

## 1 · Apollo 11'in Ay'a inişi

```text
Hedef: 20 Temmuz 1969'da Apollo 11'in Ay'a iniş anını, fareyle döndürülüp yakınlaştırılabilen, mümkün olan en gerçekçi 3B sahne olarak yap.
Rol: Tarihe ve fiziğe dikkat eden, gerçek zamanlı 3B grafikte uzman deneyimli bir web geliştiricisi gibi çalış.
Bağlam: Başlamadan önce internette Apollo 11 inişinin gerçek fotoğraflarını, görüntülerini ve kaynaklarını ara ve incele; sahneyi onlara bakarak kur. Sahnede iniş modülü, merdiven, astronot, ayak izleri, Ay yüzeyi ve gökte Dünya olsun. Sayfa açılınca kamera sahnede kısa, sinematik bir tur atsın (geniş plan, yakın plan, farklı açılar); sonra fareyle döndürülüp yakınlaştırılabilsin. Görüntü mümkün olan en gerçekçi hâlde olsun: gerçek bir kamerayla çekilmiş gibi dursun; çizgi film, oyuncak ya da düşük poligon görünümü olmasın. Gerçekçi ışık ve gölge, malzeme dokuları ve atmosfer kullan; nesnelerin ölçeği, sayısı ve yoğunluğu gerçeğe uysun.
Sınır: Tek HTML dosyası. Three.js'i ve Three.js'in eklentilerini CDN'den kullanabilirsin. Sahnede doğrudan kullanacağın doku, HDRI, 3B model, harita verisi ve görseller yalnız ücretsiz ve açık lisanslı olsun (Poly Haven, Wikimedia Commons, OpenStreetMap gibi); kullandığın her kaynağın adresini ve lisansını index.html'in başına yorum olarak yaz; yapay zekâyla ürettiğin görsel varsa onu da "yapay zekâ üretimi" diye listele. Sahnede yazı ve logo olmasın.
Doğrulama: Gölgeler tek ışık kaynağına göre doğru düşsün; gökyüzü, yüzey ve Dünya'nın konumu fiziksel olarak tutarlı olsun. Sayfayı tarayıcıda denemek için gerekirse http://127.0.0.1:8765 adresinde geçici bir yerel sunucu açabilirsin (bu port doluysa 8766'yı kullan). Denemek için başlattığın sunucu ve süreçleri işin bitince kapat; arkada çalışan hiçbir şey bırakma.
Çıktı: Klasöre tek bir index.html dosyası; başka dosya yok.
```

## 2 · Kapadokya'da balon turu

```text
Hedef: Kapadokya'da gün doğumunda bir sıcak hava balonuyla yapılan yolculuğu anlatan, kendiliğinden oynayan 60 saniyelik, mümkün olan en gerçekçi 3B film yap.
Rol: Deneyimli bir sinema görüntü yönetmeni ve gerçek zamanlı 3B grafikte uzman bir web geliştiricisi gibi çalış.
Bağlam: Başlamadan önce internette Göreme'nin, peribacalarının ve balon uçuşlarının gerçek fotoğraflarını ve görüntülerini ara ve incele; sahneyi onlara bakarak kur. Film önce dışarıdan, havalanmaya hazırlanan balonlarla açılsın; sonra kamera bir balonun sepetine geçsin ve yükselişi, vadinin üzerinden süzülüşü, öndeki ve yandaki diğer balonları, aşağıdaki peribacalarını ve kaya evlerini o balonun gözünden göstersin. Görüntü mümkün olan en gerçekçi hâlde olsun: gerçek bir kamerayla çekilmiş gibi dursun; çizgi film, oyuncak ya da düşük poligon görünümü olmasın. Gerçekçi ışık ve gölge, malzeme dokuları ve atmosfer kullan; nesnelerin ölçeği, sayısı ve yoğunluğu gerçeğe uysun.
Sınır: Tek HTML dosyası. Three.js'i ve Three.js'in eklentilerini CDN'den kullanabilirsin. Sahnede doğrudan kullanacağın doku, HDRI, 3B model, harita verisi ve görseller yalnız ücretsiz ve açık lisanslı olsun (Poly Haven, Wikimedia Commons, OpenStreetMap gibi); kullandığın her kaynağın adresini ve lisansını index.html'in başına yorum olarak yaz; yapay zekâyla ürettiğin görsel varsa onu da "yapay zekâ üretimi" diye listele. Ekranda yazı ve logo olmasın.
Doğrulama: Balonların sayısı, büyüklüğü ve aralarındaki mesafe gerçek uçuşlardaki gibi olsun; ışık gün doğumuna uysun; film akıcı olsun, sonunda başa dönsün. Sayfayı tarayıcıda denemek için gerekirse http://127.0.0.1:8765 adresinde geçici bir yerel sunucu açabilirsin (bu port doluysa 8766'yı kullan). Denemek için başlattığın sunucu ve süreçleri işin bitince kapat; arkada çalışan hiçbir şey bırakma.
Çıktı: Klasöre tek bir index.html dosyası; başka dosya yok.
```

## 3 · Elle çizilen plandan 3B ev

Prompt'la birlikte elle çizdiğiniz planın fotoğrafını da ekleyin.

```text
Hedef: Bu fotoğraftaki elle çizilmiş plandan, fareyle etrafında dönülebilen ve odalarına girilebilen, mümkün olan en gerçekçi 3B ev yap.
Rol: Mimari görselleştirme yapan, gerçek zamanlı 3B grafikte uzman deneyimli bir web geliştiricisi gibi çalış.
Bağlam: Planda çizilen her şeyi kullan: odalar, duvarlar, kapılar, pencereler, yazılı ölçüler ve evin dışında çizilenler. Odaları amacına uygun eşyalarla döşe. Sayfa açılınca kamera önce dışarıda evin ve bahçenin çevresinde, sonra içeride odalarda sinematik bir tur atsın; sonra fareyle gezilebilsin. Başlamadan önce internette benzer evlerin, malzemelerin ve eşyaların gerçek fotoğraflarını ara ve incele; evi onlara bakarak kur. Görüntü bir mimari fotoğraf gibi gerçekçi olsun; çizgi film, oyuncak ya da düşük poligon görünümü olmasın. Gerçekçi ışık ve gölge, malzeme dokuları ve atmosfer kullan; eşyaların ölçeği gerçeğe uysun.
Sınır: Tek HTML dosyası. Three.js'i ve Three.js'in eklentilerini CDN'den kullanabilirsin. Sahnede doğrudan kullanacağın doku, HDRI, 3B model, harita verisi ve görseller yalnız ücretsiz ve açık lisanslı olsun (Poly Haven, Wikimedia Commons, OpenStreetMap gibi); kullandığın her kaynağın adresini ve lisansını index.html'in başına yorum olarak yaz; yapay zekâyla ürettiğin görsel varsa onu da "yapay zekâ üretimi" diye listele. Sahnede yazı ve logo olmasın.
Doğrulama: Oda sayısı, yerleşimi ve oranları plana uysun; kapılar odaları plandaki gibi bağlasın; plandaki hiçbir öğeyi atlama. Sayfayı tarayıcıda denemek için gerekirse http://127.0.0.1:8765 adresinde geçici bir yerel sunucu açabilirsin (bu port doluysa 8766'yı kullan). Denemek için başlattığın sunucu ve süreçleri işin bitince kapat; arkada çalışan hiçbir şey bırakma.
Çıktı: Klasöre tek bir index.html dosyası; başka dosya yok.
```

## 4 · Anka kuşunun gözünden Ankara'nın yüz yılı

```text
Hedef: Bir Anka kuşunun gözünden, 1923'ten bugüne Ankara'nın değişimini anlatan, kendiliğinden oynayan 90 saniyelik, mümkün olan en gerçekçi 3B uçuş filmi yap.
Rol: Şehir tarihine dikkat eden deneyimli bir sinema görüntü yönetmeni ve gerçek zamanlı 3B grafikte uzman bir web geliştiricisi gibi çalış.
Bağlam: Kuş şu duraklarda yavaşlayıp süzülsün, aralarda hızlı geçsin: 1923 Ulus ve Birinci Meclis binası, 1930'lar Kızılay ve Güvenpark, 1953 Anıttepe ve Anıtkabir, 1960–70'ler Bahçelievler ve Tunalı Hilmi, 1989 Atakule, bugünün Ankara'sı. Başlamadan önce internette her durağın o döneme ait gerçek fotoğraflarını, haritalarını ve kaynaklarını ara ve incele; binaları, sokak düzenini ve şehir dokusunu onlara bakarak gerçeğe en yakın biçimde kur. Anka kuşu gerçekçi tüyleri olan görkemli bir kuş olsun. Kamera sabit durmasın; kuşun gözünden ve dışarıdan, sinematik açılarla dolaşsın. Görüntü mümkün olan en gerçekçi hâlde olsun: gerçek bir kamerayla çekilmiş gibi dursun; çizgi film, oyuncak ya da düşük poligon görünümü olmasın. Gerçekçi ışık ve gölge, malzeme dokuları ve atmosfer kullan; nesnelerin ölçeği, sayısı ve yoğunluğu gerçeğe uysun.
Sınır: Tek HTML dosyası. Three.js'i ve Three.js'in eklentilerini CDN'den kullanabilirsin. Sahnede doğrudan kullanacağın doku, HDRI, 3B model, harita verisi ve görseller yalnız ücretsiz ve açık lisanslı olsun (Poly Haven, Wikimedia Commons, OpenStreetMap gibi); kullandığın her kaynağın adresini ve lisansını index.html'in başına yorum olarak yaz; yapay zekâyla ürettiğin görsel varsa onu da "yapay zekâ üretimi" diye listele. Ekranda her durakta yalnız yıl ve yer adı yazsın (ör. "1930'lar · Kızılay · Güvenpark"); başka yazı ve logo olmasın.
Doğrulama: Duraklar bu sırayla gelsin, bir binayı yapıldığı yıldan önce gösterme; sokakların ve binaların yerleşimi gerçek Ankara'ya uysun; uçuş akıcı olsun, sonunda başa dönsün. Sayfayı tarayıcıda denemek için gerekirse http://127.0.0.1:8765 adresinde geçici bir yerel sunucu açabilirsin (bu port doluysa 8766'yı kullan). Denemek için başlattığın sunucu ve süreçleri işin bitince kapat; arkada çalışan hiçbir şey bırakma.
Çıktı: Klasöre tek bir index.html dosyası; başka dosya yok.
```
