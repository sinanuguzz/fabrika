# 🏭 Akıllı Fabrika - Smart Factory Management System

Akıllı Fabrika projesi, modern IoT ve web teknolojilerini kullanarak fabrika süreçlerini yönetmek için geliştirilmiş eksiksiz bir Docker tabanlı uygulamadır.

## 📋 İçindekiler

- [Özellikler](#özellikler)
- [Teknolojiler](#teknolojiler)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Servis Erişim Bilgileri](#servis-erişim-bilgileri)
- [Varsayılan Kullanıcı Bilgileri](#varsayılan-kullanıcı-bilgileri)
- [Proje Yapısı](#proje-yapısı)
- [Konfigürasyon](#konfigürasyon)

## ✨ Özellikler

- 🐳 **Docker ile Tam Konteynerizasyon** - Tüm servisler Docker ile yönetilir
- 🗄️ **PostgreSQL Veritabanı** - Güçlü ve güvenilir veri yönetimi
- 🔴 **Redis Cache** - Hızlı veri erişimi ve önbellekleme
- 📡 **MQTT Broker** - IoT cihazları için gerçek zamanlı mesajlaşma
- ⚡ **FastAPI Backend** - Modern ve hızlı Python web framework
- 🎨 **Modern Web Arayüzü** - Kullanıcı dostu frontend
- 🛠️ **PGAdmin** - Veritabanı yönetimi için görsel arayüz

## 🛠️ Teknolojiler

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - ORM (Object-Relational Mapping)
- **Uvicorn** - ASGI server
- **Paho MQTT** - MQTT client library
- **Redis** - Caching library

### Database & Cache
- **PostgreSQL 15** - İlişkisel veritabanı
- **Redis Alpine** - In-memory data store

### Message Broker
- **Eclipse Mosquitto** - MQTT message broker

### Frontend
- **Nginx** - Web server
- **HTML/CSS/JavaScript** - Modern web teknolojileri

### DevOps
- **Docker** - Konteynerizasyon
- **Docker Compose** - Multi-container orkestrasyon

## 📥 Kurulum

### Gereksinimler

Sisteminizde aşağıdaki yazılımların kurulu olması gerekmektedir:

- [Docker](https://www.docker.com/get-started) (v20.10+)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2.0+)

### Adımlar

1. **Projeyi klonlayın:**
```bash
git clone <repository-url>
cd akilli-fabrika-backend
```

2. **Çevre değişkenlerini ayarlayın:**

`.env` dosyası zaten yapılandırılmış durumda. İsterseniz değerleri düzenleyebilirsiniz:

```bash
# .env dosyasını düzenleyin
notepad .env  # Windows
nano .env     # Linux/Mac
```

3. **Docker konteynerlerini başlatın:**
```bash
docker-compose up -d
```

4. **Servislerin durumunu kontrol edin:**
```bash
docker-compose ps
```

## 🚀 Kullanım

### Tüm Servisleri Başlatma

```bash
docker-compose up -d
```

### Servisleri Durdurma

```bash
docker-compose down
```

### Logları İzleme

Tüm servislerin logları:
```bash
docker-compose logs -f
```

Belirli bir servisin logları:
```bash
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

### Servisleri Yeniden Başlatma

```bash
docker-compose restart
```

### Verileri Temizleme (Dikkat: Tüm veriler silinir!)

```bash
docker-compose down -v
```

## 🌐 Servis Erişim Bilgileri

| Servis | URL | Port | Açıklama |
|--------|-----|------|----------|
| **Frontend** | http://localhost:3000 | 3000 | Web arayüzü |
| **Backend API** | http://localhost:8000 | 8000 | REST API endpoint |
| **API Dokümantasyonu** | http://localhost:8000/docs | 8000 | Swagger UI |
| **PGAdmin** | http://localhost:5050 | 5050 | PostgreSQL yönetim arayüzü |
| **PostgreSQL** | localhost:5432 | 5432 | Veritabanı bağlantısı |
| **Redis** | localhost:6379 | 6379 | Cache bağlantısı |
| **MQTT Broker** | localhost:1883 | 1883 | MQTT protokolü |
| **MQTT WebSocket** | localhost:9001 | 9001 | MQTT over WebSocket |

## 🔐 Varsayılan Kullanıcı Bilgileri

### PostgreSQL Database
- **Host:** localhost
- **Port:** 5432
- **Database:** factory_db
- **Username:** admin
- **Password:** admin123

### PGAdmin Web Interface
- **URL:** http://localhost:5050
- **Email:** admin@admin.com
- **Password:** admin123

#### PGAdmin'de PostgreSQL Bağlantısı Kurma:

1. http://localhost:5050 adresine gidin
2. Email ve şifre ile giriş yapın
3. Sol panelde **Servers** > **Add New Server**
4. **General** sekmesinde:
   - Name: `Factory DB`
5. **Connection** sekmesinde:
   - Host name/address: `db`
   - Port: `5432`
   - Maintenance database: `factory_db`
   - Username: `admin`
   - Password: `admin123`
6. **Save** butonuna tıklayın

### MQTT Broker (Mosquitto)
- **Host:** localhost
- **Port (MQTT):** 1883
- **Port (WebSocket):** 9001
- **Authentication:** Anonymous (Anonim erişim açık)

### Backend API
- **URL:** http://localhost:8000
- **Health Check:** http://localhost:8000/health
- **API Docs:** http://localhost:8000/docs

## 📁 Proje Yapısı

```
akilli-fabrika-backend/
├── backend/
│   ├── Dockerfile              # Backend konteyner tanımı
│   ├── requirements.txt        # Python bağımlılıkları
│   └── main.py                 # FastAPI uygulaması
├── frontend/
│   ├── Dockerfile              # Frontend konteyner tanımı
│   └── index.html              # Web arayüzü
├── mosquitto/
│   └── config/
│       └── mosquitto.conf      # MQTT broker konfigürasyonu
├── docker-compose.yml          # Docker orkestrasyon dosyası
├── .env                        # Çevre değişkenleri (GİZLİ!)
└── README.md                   # Bu dosya
```

## ⚙️ Konfigürasyon

### Çevre Değişkenleri (.env)

Tüm hassas bilgiler ve portlar `.env` dosyasında saklanır:

```env
# PostgreSQL
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin123
POSTGRES_DB=factory_db
POSTGRES_PORT=5432

# PGAdmin
PGADMIN_EMAIL=admin@admin.com
PGADMIN_PASSWORD=admin123
PGADMIN_PORT=5050

# Redis
REDIS_PORT=6379

# MQTT Broker
MQTT_PORT=1883
MQTT_WS_PORT=9001

# Backend
BACKEND_PORT=8000

# Frontend
FRONTEND_PORT=3000
```

**⚠️ Güvenlik Notu:** Üretim ortamında `.env` dosyasını asla git'e eklemeyin! Şifreleri mutlaka değiştirin!

### Port Değiştirme

Portları değiştirmek için `.env` dosyasını düzenleyin ve servisleri yeniden başlatın:

```bash
# .env dosyasını düzenleyin
notepad .env

# Servisleri yeniden başlatın
docker-compose down
docker-compose up -d
```

## 🔧 Geliştirme

### Backend Geliştirme

Backend kodlarını düzenledikten sonra:

```bash
docker-compose restart backend
```

### Frontend Geliştirme

Frontend dosyalarını düzenledikten sonra:

```bash
docker-compose restart frontend
```

### Veritabanı Migration

```bash
docker-compose exec backend python -m alembic upgrade head
```

## 🐛 Sorun Giderme

### Konteynerler Başlamıyor

```bash
# Tüm konteynerleri durdurun ve yeniden başlatın
docker-compose down
docker-compose up -d

# Logları kontrol edin
docker-compose logs
```

### Port Çakışması

Eğer portlar başka bir uygulama tarafından kullanılıyorsa, `.env` dosyasındaki port numaralarını değiştirin.

### Veritabanı Bağlantı Hatası

```bash
# PostgreSQL konteynerinin çalıştığını kontrol edin
docker-compose ps db

# PostgreSQL loglarını kontrol edin
docker-compose logs db
```

### MQTT Bağlantı Problemi

```bash
# Mosquitto loglarını kontrol edin
docker-compose logs broker

# MQTT test bağlantısı
docker-compose exec broker mosquitto_pub -t "test" -m "hello"
```

## 📝 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

## 👥 Katkıda Bulunma

1. Fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişikliklerinizi commit edin (`git commit -m 'Add some amazing feature'`)
4. Branch'inizi push edin (`git push origin feature/amazing-feature`)
5. Pull Request açın

## 📞 İletişim

Sorularınız için issue açabilirsiniz.

---

**Made with ❤️ for Smart Factory Management**

