# Masalsı Pırıltı

**Programlamaya Giriş – Final Projesi**

## Proje Hakkında

Masalsı Pırıltı, geleneksel masalları dijital ortamda etkileşimli bir okuma deneyimiyle buluşturan bir web sitesidir. Vize projesi temel alınarak geliştirilen çalışma, web tasarımı, Python ile metin analizi, veri görselleştirme ve API entegrasyonunu bir araya getirir.

## Web Sitesinin Özellikleri

- Sekiz farklı masal ve temaya göre filtreleme
- Masal arama ve okuma süresine göre filtreleme
- Masal kartlarında kelime sayısı ve tahmini okuma süresi
- Etkileşimli kitap görünümü, sayfa çevirme ve kitap kapanış animasyonları
- Metin görünümü ve yazı boyutu seçenekleri
- Türkçe, İngilizce ve Almanca dil seçenekleri
- Sesli masal anlatımı
- Gece ve gündüz modu
- Yağmur, kar ve şömine atmosferleri
- Favori masallar ve kitap ayraçları
- Okudum özelliği ve kişisel okuma geçmişi
- Tamamlanan masal sayısı, toplam kelime sayısı ve aktif okuma süresi
- Tema ve metin benzerliğine dayalı masal önerileri
- Wikipedia üzerinden kelime ve kavram araştırma
- Mobil cihazlara uyumlu arayüz

## Metin Analizi ve Veri Görselleştirme

Sekiz masalın Türkçe metinleri bir TXT dosyasında toplanarak Google Colab ortamında Python ile analiz edilmiştir. Metin temizleme, toplam kelime sayısının hesaplanması, Unigram yöntemiyle kelime sıklığı analizi ve anahtar kelime çıkarımı gerçekleştirilmiştir. Elde edilen sonuçlar sütun grafiği ve kelime bulutu ile görselleştirilmiştir.

Masallar kelime sayılarına göre karşılaştırılmış ve elde edilen veriler masal kartlarına entegre edilmiştir. Böylece kullanıcıların masal uzunluklarını karşılaştırarak tercih yapabilmeleri amaçlanmıştır.

“Bu masalı sevdiysen” özelliği kapsamında kullanıcılara iki farklı masal önerilmektedir. İlk öneri aynı temaya sahip masallardan, ikinci öneri ise TF-IDF ve kosinüs benzerliği yöntemleri kullanılarak kelime kullanımı bakımından benzerlik gösteren masallardan seçilmektedir.

## API Entegrasyonu

Wikipedia API, kullanıcıların okuma sırasında merak ettikleri kelime ve kavramları araştırabilmeleri amacıyla kullanılmıştır. API üzerinden elde edilen başlıklar, kısa açıklamalar ve kaynak bağlantıları okuma ekranında sunulmaktadır.

Translator API ile desteklenen tarayıcılarda cihaz üzerinden anlık çeviri yapılabilmektedir. Ayrıca İngilizce ve Almanca metinlere kayıtlı çeviriler üzerinden erişilebilmektedir.

Web Speech API, masalların sesli olarak dinlenebilmesini sağlamaktadır.

Çevrimiçi servislerin kullanılabilirliği internet bağlantısına, çeviri ve seslendirme seçenekleri ise tarayıcı ve cihaz desteğine bağlı olarak değişebilir.

## Kullanılan Teknolojiler

- HTML, CSS ve JavaScript
- Python ve Google Colab
- Counter, Matplotlib, WordCloud ve scikit-learn
- Wikipedia API, Translator API ve Web Speech API
- localStorage
- GitHub ve GitHub Pages

## Proje Erişimi

Web sitesi GitHub Pages üzerinden, metin analizi ve veri görselleştirme çalışmaları ise Google Colab üzerinden incelenebilir.

[Web sitesini ziyaret et](https://ireem1622-ops.github.io/masalsi-pirilti-final/)

## Kaynaklar

Projede kullanılan masal metinlerinin kaynakları web sitesinin ilgili bölümlerinde belirtilmiştir.
