# MarketOtomasyon
#### Modüller

| Modül | Açıklama |
|-------|----------|
| 🔐 **Giriş & Yetkilendirme** | Admin/Kasiyer rolleri, login ekranı |
| 📦 **Ürün Yönetimi** | CRUD, barkod, kategori/marka, Excel toplu import |
| 📊 **Stok Takibi** | Giriş/çıkış/sayım, hareket geçmişi, kritik stok uyarısı |
| 🛒 **POS Satış** | Barkod ile ürün ekleme, KDV hesaplama, 3 ödeme tipi (Nakit/Kredi Kartı/Vadeli) |
| 📋 **Tedarikçi Yönetimi** | Tedarikçi CRUD, satın alma faturası, borç takibi |
| 👥 **Müşteri Yönetimi** | Müşteri CRUD, cari hesap, ödeme tahsilatı, bakiye ekstresi |
| 💰 **Muhasebe** | Günlük rapor, kar/zarar tablosu, KDV raporu, gider takibi |
| 📊 **Dashboard** | Özet kartlar, 30 günlük satış grafiği, en çok satanlar, kategori dağılımı |
| 🔐 **Kullanıcı Yönetimi** | Kullanıcı CRUD, rol atama, şifre sıfırlama (admin) |
| 💾 **Yedekleme** | Veritabanı yedekleme/geri yükleme |
| 📋 **Sistem Logları** | Kullanıcı hareketleri, filtreleme, eski log temizleme |
| ⚙ **Ayarlar** | Otomatik yedekleme, fiş yazıcısı, stok eşik değerleri |

**Teknoloji** | C# .NET 8, WPF (MVVM), SQLite (EF Core) |
| **Mimari** | 4 katmanlı: DAL → BLL → WPF → Tests |
| **Veritabanı** | SQLite (EF Core 8.0.11, Repository + UnitOfWork) |
| **Raporlama** | QuestPDF (fiş), ClosedXML (Excel), LiveCharts2 (grafikler) |
| **Barkod** | ZXing.Net ile barkod okuma |

#### Çalıştırma

```bash
cd MarketOtomasyon
dotnet run --project MarketOtomasyon.WPF
```

Varsayılan giriş: `admin` / `admin123`
