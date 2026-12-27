Masalsı Pırıltı
Programlamaya Giriş – Final Projesi
Proje Hakkında
Masalsı Pırıltı, geleneksel masalları dijital ortamda etkileşimli bir okuma deneyimiyle buluşturan bir web sitesidir. Vize projesi temel alınarak geliştirilen çalışma, web tasarımı, Python ile metin analizi, veri görselleştirme ve API entegrasyonunu bir araya getirir.
Web Sitesinin Özellikleri
- Sekiz farklı masal, metin içinde arama ve temaya veya tahmini okuma süresine göre filtreleme
- Masal kartlarında kelime sayısı ve tahmini okuma süresi
- Etkileşimli kitap görünümü, sayfa çevirme ve kitap kapanış animasyonları
- Metin görünümü ve yazı boyutu seçenekleri
- Türkçe, İngilizce ve Almanca dil seçenekleri
- Sesli masal anlatımı
- Gece ve gündüz modu
- Yağmur, kar ve şömine atmosferleri
- Favori masallar ve kitap ayraçları
- Kitap ve metin görünümlerinde Okudum seçeneğiyle tamamlanan masalları kaydetme
- Okuma geçmişinde tamamlanan masal sayısı, toplam kelime sayısı ve aktif okuma süresi
- Bu masalı sevdiysen bölümünde temaya ve kelime benzerliğine dayalı öneriler
- Wikipedia üzerinden kelime ve kavram araştırma
- Mobil cihazlara uyumlu arayüz
Metin Analizi ve Veri Görselleştirme
Sekiz masalın Türkçe metinleri bir TXT dosyasında toplanarak Google Colab ortamında Python ile analiz edilmiştir. Metinler temizlenmiş, kelimelerin tekrar sayıları Unigram yöntemiyle hesaplanmış ve anahtar kelimeler belirlenmiştir. Kelime sıklıkları sütun grafiği ve kelime bulutu ile görselleştirilmiştir.

Masallar kelime sayılarına göre karşılaştırılmıştır. Okurların masal seçerken metin uzunluklarını karşılaştırabilmesi için Türkçe masal kartlarında kelime sayıları tahmini okuma süresinin yanında gösterilir.

Okura bir masalı tamamladığında iki yeni masal önerilir. İlk öneri aynı temadan seçilir. İkinci öneri için TF-IDF yöntemiyle kelimelerin her masaldaki ayırt edici ağırlığı hesaplanır. Kosinüs benzerliği kullanılarak farklı temalardaki masallar arasından kelime kullanımı en yakın olanı seçilir.
API Entegrasyonu
Wikipedia API, okurların merak ettikleri kavramları masaldan ayrılmadan araştırmalarını sağlar. Arama sonuçlarındaki başlıklar, kısa açıklamalar ve makale bağlantıları okuma ekranında gösterilir.

İngilizce ve Almanca metinler sitede kayıtlıdır. Desteklenen tarayıcılarda Translator API ile masallar cihaz üzerinde yeniden çevrilebilir. Web Speech API ise sesli anlatım için kullanılır.

Çevrimiçi arama için internet bağlantısı gerekir. Cihazda çeviri ve seslendirme seçenekleri tarayıcı ve cihaz desteğine göre değişebilir.
Kullanılan Teknolojiler
- HTML, CSS ve JavaScript
- Python ve Google Colab
- Counter, Matplotlib, WordCloud ve scikit-learn
- Wikipedia API, Translator API ve Web Speech API
- localStorage
- GitHub ve GitHub Pages
Proje Erişimi
Web sitesi GitHub Pages üzerinden ziyaret edilebilir. Metin analizi ve masal önerileri için kullanılan kodlar, proje deposundaki .ipynb dosyası Google Colab’da açılarak incelenebilir.

Web sitesini ziyaret et
Kaynaklar
Projede kullanılan masal metinlerinin kaynakları web sitesinin ilgili bölümlerinde belirtilmiştir.
