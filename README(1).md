# Masalsı Pırıltı

**İrem Akpınar · Programlamaya Giriş · Final Projesi**

[Web sitesini ziyaret et](https://ireem1622-ops.github.io/masalsi-pirilti-final/)

Masalsı Pırıltı, sekiz geleneksel masalı Türkçe, İngilizce ve Almanca okuyabileceğiniz veya dinleyebileceğiniz bir web sitesidir. Vize projesinde geliştirdiğim siteye, final aşamasında okuma geçmişi, metin analizine dayalı masal önerileri ve Vikipedi araması ekledim.

## Okuma deneyimi

- Masalları temaya ve tahmini okuma süresine göre filtreleyebilir, kitap veya metin görünümünde okuyabilirsiniz.
- Yazı boyutunu, gece ve gündüz modunu, yağmur, kar veya şömine efektlerini seçebilirsiniz.
- Favorileriniz, ayraçlarınız ve okuma geçmişiniz tarayıcınızda saklanır. **Okudum** seçeneğiyle tamamladığınız masalları, toplam kelime sayısını ve aktif okuma sürenizi takip edebilirsiniz.

## Metin analizi ve masal önerileri

Google Colab’da Python ile sekiz Türkçe masalı temizledim, tek tek kelimelerin sıklığını hesapladım ve anahtar kelimeleri belirledim. Sonuçları sütun grafiği ve kelime bulutuyla görselleştirdim. Masal kartlarındaki kelime sayıları, Türkçe metinlerin uzunluklarını karşılaştırmayı kolaylaştırır.

**Bu masalı sevdiysen** bölümünde iki öneri sunulur. İlki aynı temadan seçilir. İkincisi, farklı temalardaki masallar arasından kelime kullanımı en yakın olanıdır. Bu karşılaştırmada TF-IDF ve kosinüs benzerliği kullanılır.

## API entegrasyonu

- **Wikipedia API** aranan kavramın özetini ve kaynak bağlantısını okuma ekranında gösterir.
- **Translator API** desteklenen tarayıcılarda masalı cihaz üzerinde yeniden çevirir. Kayıtlı İngilizce ve Almanca metinler de kullanılabilir.
- **Web Speech API** masalları seslendirir. Ses seçenekleri cihaza ve tarayıcıya göre değişir.

## Analizi çalıştırma

Depodaki `.ipynb` dosyasını [Google Colab](https://colab.research.google.com/) üzerinden açıp hücreleri sırayla çalıştırın. İstendiğinde masalları içeren `.txt` dosyasını yükleyin. Önerileri siteye aktarmak için son hücrede güncel HTML dosyasını seçin. Hücre, güncellenmiş `index.html` dosyasını indirir.

## Kaynaklar

Her masalın kaynağı, okuma ekranında metnin sonunda yer alır.
