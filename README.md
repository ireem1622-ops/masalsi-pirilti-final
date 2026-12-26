# Masalsı Pırıltı

**Programlamaya Giriş – Final Projesi**

## Proje Hakkında

Masalsı Pırıltı, geleneksel masalları dijital ortamda etkileşimli ve kişiselleştirilebilir bir okuma deneyimiyle buluşturan bir web sitesidir.

Vize projesi temel alınarak geliştirilen bu çalışma; web tasarımı, Python ile metin analizi, veri görselleştirme ve API entegrasyonunu bir araya getirir.

Projenin amacı, geleneksel masalları dijital ortamda erişilebilir hale getirirken kullanıcıların okuma deneyimini zenginleştirmek ve masal metinlerini veri analizi yoluyla incelemektir.

## Web Sitesinin Özellikleri

- Sekiz farklı masal
- Temaya göre filtreleme ve masal arama
- Etkileşimli kitap görünümü ve sayfa çevirme animasyonu
- Metin görünümü ve yazı boyutu seçenekleri
- Türkçe, İngilizce ve Almanca dil seçenekleri
- Sesli masal anlatımı
- Gece ve gündüz modu
- Yağmur, kar ve şömine atmosferleri
- Favori masallar ve kitap ayraçları
- Wikipedia üzerinden kelime ve kavram araştırma
- Kelime Atlası
- Mobil cihazlara uyumlu arayüz

## Metin Analizi

Web sitesinde yer alan sekiz masalın metinleri bir TXT dosyasında toplanmış ve Google Colab ortamında Python kullanılarak analiz edilmiştir.

Analiz sürecinde aşağıdaki işlemler gerçekleştirilmiştir:

- TXT dosyasının Python ortamına aktarılması
- Toplam kelime sayısının hesaplanması
- Metinlerin küçük harfe dönüştürülmesi
- Türkçe karakterlerin dikkate alınması
- Noktalama işaretlerinin temizlenmesi
- Belirlenen gereksiz kelimelerin ayıklanması
- Unigram yöntemiyle kelimelerin tek tek incelenmesi
- Kelime tekrar sıklıklarının hesaplanması
- En sık kullanılan kelimelerin belirlenmesi

## Veri Görselleştirme

Metin analizi sonucunda elde edilen veriler Google Colab ortamında görselleştirilmiştir.

- Sütun grafiği: En sık kullanılan kelimelerin tekrar sayılarını karşılaştırmak amacıyla hazırlanmıştır.
- Kelime bulutu: Masallarda öne çıkan kelimelerin kullanım sıklıklarına göre görsel olarak sunulmasını sağlar.

## Analiz Bulguları

Analiz sonucunda altın, demiş, sonra, kız, küçük ve şehzade gibi kelimelerin masal metinlerinde sıklıkla kullanıldığı görülmüştür.

Altın ve şehzade gibi kelimeler geleneksel masallardaki karakterleri ve anlatı unsurlarını yansıtırken, demiş ve sonra gibi kelimeler masalların anlatım biçimi hakkında bilgi vermektedir.

Bu sonuçlar, masalların ortak kelime kullanımını ve anlatım özelliklerini anlamaya yardımcı olmaktadır.

## API Entegrasyonu

### Wikipedia API

Kullanıcıların masal okurken karşılaştıkları kelime ve kavramları araştırabilmeleri amacıyla kullanılmıştır. Kullanıcının aradığı kavram doğrultusunda çevrimiçi bilgiye erişilmesini sağlar.

### Çeviri Entegrasyonu

Masalların farklı dillerde okunabilmesini sağlamak amacıyla Türkçe, İngilizce ve Almanca dil seçenekleri sunulmuştur. Çeviri özelliği, kullanıcıların kendi dil tercihlerine göre okuma deneyimlerini kişiselleştirmelerini amaçlar.

### Web Speech API

Masalların sesli olarak dinlenebilmesi amacıyla kullanılmıştır. Kullanıcıların yalnızca okuyarak değil, dinleyerek de masallarla etkileşim kurmalarını sağlar.

Çeviri ve çevrimiçi araştırma özelliklerinin kullanılabilirliği internet bağlantısına ve ilgili servislerin yanıtlarına bağlıdır. Seslendirme seçenekleri tarayıcıya ve cihaza göre farklılık gösterebilir.

## Proje Bütünlüğü

Web tasarımı, metin analizi, veri görselleştirme ve API entegrasyonu, masal okuma deneyimini geliştirmek amacıyla bir araya getirilmiştir.

Python ile gerçekleştirilen metin analizi, web sitesindeki Kelime Atlası bölümünün içerik yaklaşımıyla ilişkilendirilmiştir. API entegrasyonları ise kullanıcıların farklı dillerde okuma, sesli dinleme ve kavram araştırma gibi ihtiyaçlarına yönelik geliştirilmiştir.

Böylece proje, yalnızca masal okunabilen bir web sitesi olmanın ötesinde etkileşimli bir dijital okuma deneyimi sunmaktadır.

## Kullanılan Teknolojiler

- HTML
- CSS
- JavaScript
- Python
- Google Colab
- Counter
- Matplotlib
- WordCloud
- Wikipedia API
- Web Speech API
- LocalStorage
- GitHub
- GitHub Pages

## Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| index.html | Web sitesinin kaynak kodları |
| Masalsi_Pirilti_Masal_Metinleri.txt | Metin analizinde kullanılan masal metinleri |
| Masalsi_Pirilti_Metin_Analizi.ipynb | Python analiz kodları ve veri görselleştirmeleri |
| README.md | Proje açıklaması ve kullanım bilgileri |

## Projenin Kullanımı

Web sitesi, GitHub Pages bağlantısı üzerinden ziyaret edilebilir veya index.html dosyası bir web tarayıcısında açılarak incelenebilir.

Metin analizi çalışması, IPYNB uzantılı dosya üzerinden Google Colab ortamında incelenebilir. Analizin yeniden çalıştırılması için TXT uzantılı masal metinleri dosyasının Colab ortamına yüklenmesi gerekir.

## Proje Bağlantıları

- [Masalsı Pırıltı – Web Sitesi](https://ireem1622-ops.github.io/masalsi-pirilti-final/)
- [GitHub Proje Deposu](https://github.com/ireem1622-ops/masalsi-pirilti-final)

## Kaynaklar

Projede kullanılan masal metinlerine ait kaynaklar web sitesinin ilgili bölümlerinde belirtilmiştir.
