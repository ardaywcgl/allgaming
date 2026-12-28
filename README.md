# HepsiGaming

Oyun donanımları için fiyat karşılaştırma platformu. Ürün arama, kategori ve marka sayfaları, ürün karşılaştırma, fiyat geçmişi grafiği, sohbet asistanı ve yönetim paneli içerir.

> Proje geliştirme aşamasındadır. Şu an tek fiyat kaynağı (Trendyol) için scraper bulunur.

## Mimari

| Klasör | Teknoloji | Görevi |
|---|---|---|
| `frontend` | Next.js 16, React 19, TypeScript, Tailwind CSS 4 | Mağaza arayüzü ve yönetim paneli |
| `backend` | FastAPI, SQLAlchemy (async), PostgreSQL, Redis | REST API, JWT ile giriş, rol bazlı yetkilendirme |
| `scrapers` | Celery, Playwright | Fiyat toplama görevleri |
| `nginx`, `infra` | Nginx, PostgreSQL 16, Redis 7 | Ters vekil sunucu ve servis ayarları |

## Öne çıkanlar

- Ürün arama, kategori ve marka filtreleri
- Fiyat geçmişi uç noktası ve Chart.js ile grafik
- Kural tabanlı, Türkçe ve İngilizce çalışan sohbet asistanı
- Yönetim panelinde CSV ile ürün yükleme, yorum onayı, kullanıcı rolleri ve site ayarları

## Çalıştırma

Gereksinim: Docker ve Docker Compose.

```bash
git clone https://github.com/ardaywcgl/allgaming.git
cd allgaming
cp .env.example .env   # SECRET_KEY ve parolaları doldurun
docker compose up --build
```

- Arayüz: http://localhost:3000
- API: http://localhost:8000 (`DEBUG` açıkken belgeler `/api/docs` adresinde)

## Geliştirici

Yasir Arda Ayvacıoğlu
