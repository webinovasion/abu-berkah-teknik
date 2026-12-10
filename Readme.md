# 🏗️ CV Abu Berkah Teknik — Company Profile

[![Astro](https://img.shields.io/badge/Astro-v4-ff5d01?logo=astro&logoColor=white)](https://astro.build/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Deploy](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com/)

> **Website company profile** untuk **CV Abu Berkah Teknik** — perusahaan jasa engineering Mechanical, Electrical, HVAC, Plumbing, dan Pengadaan Barang Teknik di area Jabodetabek.

---

## 📖 Tentang Project

Website ini dibangun untuk mendukung kebutuhan digital marketing dan kredibilitas bisnis CV Abu Berkah Teknik sebagai kontraktor engineering terpercaya di Jabodetabek.

### ✨ Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 🚀 **Astro + Tailwind** | Build statis yang cepat, SEO-friendly, dan zero JavaScript oleh default |
| 📱 **Responsif** | Tampilan optimal di semua ukuran layar (mobile-first) |
| ♿ **Aksesibilitas** | Skip-to-content, ARIA labels, kontras warna, dan navigasi keyboard |
| 🔍 **SEO Optimized** | Canonical URL, Open Graph, Twitter Card, Schema.org (LocalBusiness, Article, BreadcrumbList) |
| ⚡ **Performa** | Gambar lazy-load, font lokal (Inter), CSS di-minify, dan build statis |
| 📱 **WhatsApp Integration** | Tombol floating WA, form kontak langsung ke WhatsApp, dan CTA di setiap section |
| 🧩 **Component-Based** | Setiap section adalah komponen terpisah, mudah di-maintain dan diperbarui |

---

## 🛠️ Tech Stack

| Teknologi | Versi | Kegunaan |
|-----------|-------|----------|
| [Astro](https://astro.build/) | v4 | Static site generator & framework |
| [Tailwind CSS](https://tailwindcss.com/) | v3 | Styling utility-first |
| [Font Awesome](https://fontawesome.com/) | v6 | Icon library |
| [Inter Font](https://rsms.me/inter/) | Lokal | Typography (font-face) |
| [TypeScript](https://www.typescriptlang.org/) | — | Type checking untuk script |
| [Vercel](https://vercel.com/) | — | Hosting & deployment |

---

## 📁 Struktur Folder

```
abuberkah-teknik/
├── astro.config.mjs          # Konfigurasi Astro
├── tailwind.config.mjs       # Konfigurasi Tailwind CSS
├── postcss.config.mjs        # Konfigurasi PostCSS
├── package.json              # Dependencies & scripts
├── Readme.md                 # Dokumentasi ini
│
├── public/                   # Aset statis
│   ├── assets/
│   │   ├── images/           # Gambar (logo, hero, about, projects)
│   │   ├── fonts/            # Font Inter (woff2)
│   │   └── icons/            # Font Awesome (css + webfonts)
│   ├── robots.txt
│   └── sitemap.xml           # Sitemap otomatis (21 halaman)
│
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   └── BaseLayout.astro      # Wrapper semua halaman (SEO, Navbar, Footer)
│   │   └── ui/
│   │       ├── Navbar.astro
│   │       ├── Footer.astro
│   │       ├── FloatingWA.astro
│   │       ├── ProjectCard.astro
│   │       └── WAButton.astro
│   │   └── sections/
│   │       ├── AboutSection.astro
│   │       ├── CTASection.astro
│   │       ├── ContactSection.astro
│   │       ├── FAQSection.astro
│   │       ├── GoogleMapsSection.astro
│   │       ├── HeroSection.astro
│   │       ├── PortfolioSection.astro
│   │       ├── ProcessSection.astro
│   │       ├── ProjectListSection.astro
│   │       ├── SektorLayananSection.astro
│   │       ├── ServicesSection.astro
│   │       ├── ServicesUnggulanSection.astro
│   │       └── VisiMisiSection.astro
│   │
│   ├── data/
│   │   └── projects.json             # Data semua proyek (15 item)
│   │
│   ├── pages/
│   │   ├── index.astro               # Beranda
│   │   ├── layanan.astro             # Halaman layanan
│   │   ├── proyek.astro              # Daftar proyek
│   │   ├── proyek/[slug].astro       # Detail proyek (dinamis)
│   │   ├── tentang-kami.astro        # Halaman tentang
│   │   ├── kontak.astro              # Halaman kontak
│   │   └── 404.astro                 # Halaman error
│   │
│   └── styles/
│       └── global.css                # Tailwind directives & font-face
│
└── dist/                             # Hasil build (production)
```

---

## 🚀 Getting Started

### Prerequisites

Pastikan sudah terinstall:
- [Node.js](https://nodejs.org/) v18 atau lebih baru
- [npm](https://www.npmjs.com/) atau [pnpm](https://pnpm.io/)

### Installation

```bash
# Clone repository
git clone https://github.com/username/abuberkah-teknik.git
cd abuberkah-teknik

# Install dependencies
npm install
```

### Development

```bash
# Jalankan development server
npm run dev

# Buka di browser: http://localhost:4321
```

### Build Production

```bash
# Build untuk production
npm run build

# Preview hasil build
npm run preview
```

---

## 📄 Halaman yang Tersedia

| Halaman | Path | Deskripsi |
|---------|------|-----------|
| Beranda | `/` | Hero, layanan, portofolio, about, CTA, kontak |
| Layanan | `/layanan/` | Detail layanan engineering, proses kerja, FAQ |
| Proyek | `/proyek/` | Daftar semua proyek dengan filter kategori |
| Detail Proyek | `/proyek/[slug]/` | Detail proyek individu (dinamis dari JSON) |
| Tentang Kami | `/tentang-kami/` | Visi & misi, keunggulan, tentang perusahaan |
| Kontak | `/kontak/` | Form kontak, Google Maps, FAQ mini |
| 404 | `/404` | Halaman tidak ditemukan |

---

## 🎨 Komponen Reusable

Setiap section dihalaman telah difaktorkan menjadi komponen terpisah di `src/components/sections/`:

- **HeroSection** — Section hero dengan judul, deskripsi, CTA, dan stats
- **ServicesSection** — Grid layanan dengan card featured
- **ServicesUnggulanSection** — Layanan unggulan dengan kartu fitur
- **SektorLayananSection** — Grid sektor yang dilayani
- **PortfolioSection** — Grid portofolio di beranda
- **ProjectListSection** — Daftar proyek dengan filter kategori
- **AboutSection** — Tentang perusahaan dengan benefit card
- **VisiMisiSection** — Visi dan misi perusahaan
- **ProcessSection** — Langkah-langkah proses kerja
- **FAQSection** — Akordion pertanyaan umum
- **ContactSection** — Info kontak + form WhatsApp
- **CTASection** — Call to action dengan tombol WhatsApp
- **GoogleMapsSection** — Embed Google Maps dengan overlay alamat

---

## 🔍 SEO & Aksesibilitas

### SEO
- ✅ Setiap halaman punya `title`, `description`, dan `canonical` yang unik
- ✅ Open Graph & Twitter Card untuk sharing media sosial
- ✅ Schema.org: LocalBusiness, Article, BreadcrumbList
- ✅ Sitemap.xml dengan 21 halaman
- ✅ Geo tags untuk local SEO (Bekasi, Jawa Barat)
- ✅ `lang="id"` di semua halaman

### Aksesibilitas
- ✅ Skip-to-content link untuk navigasi keyboard
- ✅ ARIA labels pada tombol navigasi dan FAQ
- ✅ Kontras warna yang memenuhi standar
- ✅ Semantik HTML5 yang benar
- ✅ Icon dekoratif dengan `aria-hidden="true"`

---

## 📦 Data Proyek

Semua data proyek disimpan di `src/data/projects.json`. Untuk menambah proyek baru:

```json
{
  "id": 16,
  "slug": "nama-proyek-baru",
  "title": "Nama Proyek",
  "category": "HVAC",
  "location": "Lokasi Proyek",
  "year": "2026",
  "description": "Deskripsi singkat...",
  "overview": "Deskripsi lengkap...",
  "scope": ["Installation", "Service"],
  "challenge": "Tantangan teknis...",
  "solution": "Solusi yang diterapkan...",
  "image": "/assets/images/projects/nama-file.webp",
  "featured": false
}
```

**Kategori yang tersedia:** `HVAC`, `Electrical`, `Maintenance`, `Mechanical`

---

## 🚀 Deployment

### Vercel (Recommended)

1. Push code ke GitHub
2. Hubungkan repository ke [Vercel](https://vercel.com/)
3. Vercel akan otomatis detect Astro dan build
4. Setiap push ke `main` akan otomatis di-deploy

### Manual Build

```bash
npm run build
```

Hasil build akan ada di folder `dist/`. Upload isi folder `dist/` ke hosting statis (Netlify, GitHub Pages, dll).

---

## 📞 Kontak Perusahaan

| Info | Detail |
|------|--------|
| **Perusahaan** | CV Abu Berkah Teknik |
| **WhatsApp** | +62 878 8660 1667 |
| **Email** | abuberkahteknik@gmail.com |
| **Lokasi** | Bekasi Utara, Kota Bekasi, Jawa Barat |
| **Area Layanan** | Jabodetabek |
| **Jam Kerja** | Senin–Jumat 08.00–17.00, Sabtu 08.00–14.00 |

---

## 👥 Kontribusi

Pull request sangat diterima! Untuk perubahan besar, silakan buka issue terlebih dahulu untuk membahas apa yang ingin diubah.

1. Fork repository
2. Buat branch fitur (`git checkout -b fitur/nama-fitur`)
3. Commit perubahan (`git commit -m 'feat: tambah fitur X'`)
4. Push ke branch (`git push origin fitur/nama-fitur`)
5. Buka Pull Request

---

## 📄 Lisensi

Distribusi di bawah lisensi MIT. Lihat file [LICENSE](LICENSE) untuk informasi lebih lanjut.

---

<div align="center">
  <p>Made with ❤️ for <strong>CV Abu Berkah Teknik</strong></p>
  <p>Engineering Contractor • Mechanical • Electrical • HVAC • Plumbing</p>
</div>
