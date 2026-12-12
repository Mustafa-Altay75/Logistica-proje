# Logistica

Uluslararası taşımacılık, lojistik ve akıllı depo yönetimi için geliştirilmiş responsive web sitesi ve istemci taraflı yönetici paneli.

## Proje Kapsamı

- **Ana Sayfa (`index.html`):** Otomatik geçişli hizmet slider'ı, güncel duyuru kartları, anlık navlun ve teslimat süresi hesaplayıcı.
- **Kurumsal Sayfalar (`about.html`, `misyon-vizyon.html`):** Firma tanıtımı, misyon, vizyon ve birim bilgileri.
- **Hizmetler ve Detay (`service.html`, `urun-detay.html`):** Lojistik ve depo hizmetleri listesi ile URL parametresiyle (`?id=`) dinamik yüklenen hizmet detay sayfası.
- **Duyurular (`duyurular.html`):** Modal detay pencereleri, ekli belge bilgisi ve tarihe göre yeniden eskiye sıralanan duyuru arşivi.
- **İstatistikler (`charts.html`):** Chart.js ile oluşturulmuş aylık yük hacmi, taşıma modu dağılımı ve verimlilik grafikleri.
- **İletişim (`contact.html`):** Google Haritalar konum entegrasyonu ve `mailto:` yönlendirmeli şikayet/öneri formu.
- **Yönetici Paneli (`admin/`):** Sunucu kodu gerektirmeden `localStorage` üzerinden görsel önizlemeli yeni hizmet/ürün ve duyuru ekleme, listeleme ve silme.

## Kullanılan Teknolojiler

- HTML5, CSS3 (Poppins yazı tipi ve özel CSS değişkenleri)
- Bootstrap 5
- JavaScript (ES6+, `localStorage`)
- Chart.js, Owl Carousel, WOW.js

## Klasör Yapısı

```text
Logistica-proje/
├── index.html
├── about.html
├── misyon-vizyon.html
├── service.html
├── urun-detay.html
├── duyurular.html
├── charts.html
├── contact.html
├── css/
├── js/
├── img/
└── admin/
    ├── login.html
    ├── index.html
    ├── urun-ekle.html
    └── duyuru-ekle.html

## Kullanım

Projeyi indirdikten sonra `index.html` dosyasını tarayıcıda veya VS Code Live Server ile açabilirsiniz. Yönetici paneline `/admin/login.html` üzerinden ulaşılabilir.
