<div align="center">

# OnSite — Saha Satış CRM'i

**Saha satış temsilcileri için ziyaret, numune ve teklif takip sistemi. Canlıda, gerçek bir müşteri tarafından kullanılıyor.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Durum](https://img.shields.io/badge/durum-canlıda-brightgreen)

</div>

> **Bu repo bir vitrindir.** Proje bir müşteriye özel geliştirildiği için kaynak kodu kapalıdır.
> Aşağıdaki ekran görüntülerindeki bütün firma, kişi ve rakamlar **uydurma demo verisidir**.

<p align="center"><img src="docs/ekran-goruntuleri/02-ana-sayfa.png" alt="Ana sayfa" width="900"></p>

## Ne yapıyor?

Bir dağıtım firmasının saha satış ekibi; restoran, otel, pastane gibi müşterileri ziyaret eder, numune bırakır,
teklif verir. Bu süreç önceden Excel dosyalarında ve telefon notlarında yürüyordu. OnSite hepsini tek yerde toplar:

- **Müşteri kartı:** şubeler, yetkililer, mevcut tedarikçi ve rakip kullanımı, geçmiş tüm hareketler
- **Ziyaret kaydı:** telefondan hızlı giriş, görüşülen kişi, bırakılan numune, sonraki adım
- **Numune takibi:** teslim → deneme → olumlu / olumsuz; takip süresi geçenler için hatırlatma
- **Teklifler:** kalemli teklif, PDF çıktısı, e-postayla gönderim, kazanıldı / kaybedildi analizi
- **Takvim ve yapılacaklar:** planlı ziyaretler, geciken işler
- **Raporlar:** temsilci, bölge ve dönem bazında ziyaret, numune dönüşümü ve satış hunisi
- **Excel içe / dışa aktarma:** mevcut müşteri listelerinin sisteme alınması
- **Yönetim:** kullanıcılar ve roller, tanımlar (ürün, marka, bölge), değişiklik geçmişi
- **Mobil uyumlu:** temsilci sahada telefondan kullanır

## Ekran görüntüleri

<table>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/03-musteriler.png" alt="Müşteriler"><br><sub>Müşteri listesi ve filtreler</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/05-ziyaretler.png" alt="Ziyaretler"><br><sub>Geçmiş ziyaretler</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/09-teklifler.png" alt="Teklifler"><br><sub>Teklifler ve kazanma oranı</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/10-teklif-detay.png" alt="Teklif detayı"><br><sub>Teklif detayı ve PDF önizleme</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/12-raporlar.png" alt="Raporlar"><br><sub>Raporlar ve satış hunisi</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/11-takvim.png" alt="Takvim"><br><sub>Takvim</sub></td>
</tr>
</table>

<details>
<summary><b>Tüm ekran görüntüleri</b></summary>

<table>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/01-giris.png" alt="Giriş"><br><sub>Giriş</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/04-musteri-karti.png" alt="Müşteri kartı"><br><sub>Müşteri kartı</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/06-ziyaret-detay.png" alt="Ziyaret detayı"><br><sub>Ziyaret detayı</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/07-numuneler.png" alt="Numuneler"><br><sub>Numuneler</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/08-numune-detay.png" alt="Numune detayı"><br><sub>Numune durumu ve geçmişi</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/18-yeni-ziyaret.png" alt="Yeni ziyaret"><br><sub>Yeni ziyaret (temsilci)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/19-temsilci-ana-sayfa.png" alt="Temsilci ana sayfası"><br><sub>Temsilci ana sayfası</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/14-kullanicilar.png" alt="Kullanıcılar"><br><sub>Kullanıcılar ve roller</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/15-degisiklik-gecmisi.png" alt="Değişiklik geçmişi"><br><sub>Değişiklik geçmişi</sub></td>
<td width="50%"><img src="docs/ekran-goruntuleri/16-tanimlar.png" alt="Tanımlar"><br><sub>Tanımlar</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ekran-goruntuleri/17-veri-aktarimi.png" alt="Veri aktarımı"><br><sub>Excel içe / dışa aktarma</sub></td>
<td width="50%"></td>
</tr>
</table>

<p align="center">
<img src="docs/ekran-goruntuleri/20-mobil-ana-sayfa.png" alt="Telefonda ana sayfa" width="260">&nbsp;&nbsp;
<img src="docs/ekran-goruntuleri/21-mobil-yeni-ziyaret.png" alt="Telefonda yeni ziyaret" width="260"><br>
<sub>Telefon görünümü</sub>
</p>

</details>

## Mimari

```mermaid
flowchart TB
    U[Tarayıcı / telefon] --> W[React + TypeScript<br/>Vite]
    W -->|HTTPS| C[Caddy<br/>TLS, güvenlik başlıkları, zaman aşımları]
    C --> N[nginx<br/>statik arayüz]
    C --> API[FastAPI async<br/>110 uç nokta]
    API --> S[Servis katmanı<br/>iş kuralları]
    S --> DB[(PostgreSQL 16<br/>firma yalıtımı, değişiklik günlüğü tetikleyicileri)]
    API --> M[SMTP<br/>davet, 2 adımlı giriş, bildirim]
    B[Yedekleme<br/>günlük döküm + sunucu dışı kopya] --> DB
```

## Mühendislik

| | |
|---|---|
| Test | ~2.340 backend testi (gerçek PostgreSQL'e karşı), %97 kapsam alt sınırı, 166 uçtan uca tarayıcı testi |
| Mutasyon testi | Güvenlik çekirdeğindeki 11 modülde 916 mutant, açıklanmamış hayatta kalan yok |
| Kimlik | Argon2, zorunlu e-posta ile 2 adımlı giriş, JWT RS256, httpOnly çerezde yenileme belirteci, oturum iptali |
| Yetki | Rol tabanlı; her uç noktanın sınıflandırması ve firmalar arası erişim (IDOR) matrisi testlerle doğrulanır |
| Çok kiracılılık | Her tabloda `tenant_id`, veritabanı tetikleyicisi ve bileşik yabancı anahtarlarla yalıtım |
| Güvenlik taramaları | Trivy, pip-audit, npm audit, gitleaks; OWASP ZAP baseline: 0 FAIL |
| Dağıtım | Sürüm etiketiyle otomatik dağıtım: tam test → yedek → build → migration → sağlık kontrolü → hata olursa otomatik geri dönüş |
| İşletim | Sertleştirilmiş Docker Compose, günlük yedek ve geri yükleme provası, izleme, KVKK veri envanteri, olay müdahale planı |
| Süreç | Kendi yazdığım [mühendislik ve canlıya alma yönergeleri](https://github.com/umt00/muhendislik-standartlari) ve 106 maddelik üretim kontrol listesi |

## Teknolojiler

**Backend:** Python 3.12, FastAPI (async), SQLAlchemy 2.0, Alembic, Pydantic v2, uv
**Veritabanı:** PostgreSQL 16
**Frontend:** React, TypeScript, Vite, Tailwind CSS, Playwright
**Altyapı:** Docker Compose, Caddy, nginx, GitHub Actions

## Ekip

İki kişilik ekip tarafından geliştirildi:

- **[Umut Arslan](https://github.com/umt00):** test altyapısı, güvenlik sertleştirmesi, CI/CD ve otomatik dağıtım, canlıya alma süreci, mühendislik standartları, backend geliştirme
- **[Hüdayi Kamil Balcılar](https://github.com/hdayibal):** backend ve frontend geliştirme

Geliştirme, yapay zekâ kodlama ajanlarıyla ve önceden yazılmış kurallarla yürütüldü.
