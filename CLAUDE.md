# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev          # dev server at http://localhost:4321
pnpm build        # production build → dist/
pnpm preview      # preview production build locally
```

No test suite configured yet. No linter configured yet.

## Architecture

**Astro.js static site** — zero JS shipped by default. JS only added per-component via `client:*` directives.

**Styling:** Tailwind CSS v4 via `@tailwindcss/vite` plugin (not `@astrojs/tailwind`). Import with `@import "tailwindcss"` in global CSS. No `tailwind.config.js` needed — config lives in CSS.

**Key files:**
- `src/layouts/Layout.astro` — base HTML shell, fonts, global CSS import
- `src/pages/index.astro` — single page, composes all section components
- `src/components/` — one `.astro` file per section (Navbar, Hero, TrustBar, etc.)
- `src/styles/global.css` — design tokens as CSS custom properties

**Form handling:** Formspree (no backend). Configure `FORMSPREE_ID` in the Contact component action URL.

**Interactive components** (accordion FAQ, mobile hamburger): vanilla JS inside `<script>` tags in the relevant `.astro` component. No framework needed.

---

# Memory — StrokeCare Pendamping

## Proyek Ini
Website **landing page + form kontak** untuk usaha jasa pendampingan pasien stroke.
Klien = pemilik usaha (bukan enterprise). Budget kecil. Fokus: **tampil profesional & dapat kepercayaan, bukan sistem kompleks.**

---

## Konteks Bisnis

| Hal | Detail |
|-----|--------|
| **Nama usaha** | Belum final (placeholder: "StrokeCare") |
| **Layanan inti** | Pendampingan pasien stroke di RS & bedrest di rumah |
| **Target pasar** | Keluarga pasien stroke, usia 30–55 thn, kota besar Indonesia |
| **Model bisnis** | Klien hubungi via WA → negosiasi → bayar manual |
| **Kota operasional** | Belum ditentukan (tanya klien) |
| **Status** | Pra-launch — belum ada website, belum ada pendamping terdaftar online |

---

## Scope MVP (yang sedang dibangun)

**Yang ADA di MVP:**
- Landing page 1 halaman, responsif mobile-first
- Seksi: Hero, Layanan, Cara Kerja, Paket Harga, Pendamping Unggulan, Testimoni, FAQ, Kontak
- CTA utama = tombol WhatsApp (bukan sistem booking online)
- Form kontak sederhana (nama, nomor HP, pesan) → email/WA notif ke pemilik
- Halaman statis tidak ada login, tidak ada database

**Yang TIDAK ADA di MVP (untuk nanti):**
- Sistem booking / pemesanan online
- Login / registrasi user
- Dashboard pendamping atau keluarga pasien
- Payment gateway / escrow
- Laporan shift digital
- Rating & ulasan sistem
- Live chat
- Aplikasi mobile

**Filosofi MVP:** Website = brosur digital interaktif yang membangun kepercayaan dan mengkonversi pengunjung jadi WhatsApp/telepon.

---

## Stack Teknologi MVP

| Layer | Pilihan |
|-------|---------|
| **Framework** | Astro.js (static site, zero JS default) |
| **Styling** | Tailwind CSS v4 (utility-first, responsive) |
| **Icons** | Lucide icons (SVG inline) |
| **Font** | Poppins + Inter via Google Fonts |
| **Form kontak** | Formspree (gratis 50 submit/bulan, no backend) |
| **WA CTA** | Link wa.me langsung |
| **Hosting** | Vercel / Netlify (gratis) |
| **Domain** | Beli sendiri (.com atau .id) |
| **Analitik** | Google Analytics 4 (gratis) |
| **Package manager** | pnpm |

---

## Struktur Halaman Landing Page

```
[NAVBAR]  Logo · Layanan · Harga · Kontak · Tombol WA

[HERO]
  Headline kuat + subheadline emosional
  CTA: "Hubungi Kami via WhatsApp" (hijau WA)
  Foto: pendamping sedang merawat pasien (hangat, bukan klinik)

[TRUST BAR]
  Angka: X Pasien dilayani · X Pendamping · X Tahun pengalaman

[LAYANAN]
  2 kartu: Pendampingan di RS | Perawatan di Rumah (bedrest)
  Deskripsi singkat apa yang dilakukan pendamping

[CARA KERJA]
  3 langkah: Hubungi → Konsultasi gratis → Pendamping Hadir

[PAKET & HARGA]
  Tabel/kartu: Per Shift (8jam) | Per Hari (24jam) | Per Minggu
  Catatan: "Harga bisa disesuaikan, hubungi untuk konsultasi"

[PENDAMPING KAMI]
  3–4 kartu foto pendamping, nama, pengalaman, sertifikasi
  Badge: "Terverifikasi" | "Berpengalaman X tahun"

[KENAPA KAMI]
  4 poin: Terlatih & Tersertifikasi · Siap 24 Jam · Laporan Berkala · Terpercaya

[TESTIMONI]
  3–4 kutipan dari keluarga pasien (bisa placeholder dulu)

[FAQ]
  6–8 pertanyaan umum, accordion style

[FORM KONTAK / CTA AKHIR]
  Form sederhana: Nama, No HP, Kebutuhan (RS/Rumah)
  + Tombol WA besar

[FOOTER]
  Logo · Alamat · No WA · Email · Sosmed (jika ada) · Copyright
```

---

## Desain & Tone

| Elemen | Keputusan |
|--------|-----------|
| **Tone** | Hangat, empatik, menenangkan — bukan klinik dingin |
| **Primary color** | Biru tenang `#2C7BE5` |
| **Secondary** | Hijau mint `#34C9A0` |
| **CTA color** | Hijau WA `#25D366` |
| **Font** | Poppins (heading) + Inter (body) — Google Fonts gratis |
| **Foto** | Pendamping dengan pasien, suasana hangat & profesional |
| **Prinsip** | Mobile first, font besar, kontras tinggi (ramah semua usia) |

---

## Terms Proyek

| Term | Arti |
|------|------|
| **MVP** | Minimum Viable Product = landing page saja dulu |
| **Pendamping** | Tenaga pendamping pasien (bukan perawat medis resmi) |
| **Keluarga** | Keluarga pasien = target pembeli layanan |
| **Shift** | Satu periode jaga: Pagi (07–15) / Sore (15–23) / Malam (23–07) |
| **Bedrest** | Pasien dirawat di rumah, bukan di RS |
| **PRD** | Product Requirements Document — file: `PRD_StrokeCarePendamping_MVP.md` |
| **CTA** | Call-to-Action = tombol/ajakan bertindak |
| **WA** | WhatsApp — channel utama komunikasi bisnis |

---

## File Terkait

| File | Isi |
|------|-----|
| `PRD_StrokeCarePendamping_MVP.md` | PRD lengkap versi MVP, sudah disesuaikan budget |
| `memory/projects/strokecare-mvp.md` | Detail teknis, keputusan desain, progress |

---

## Pertanyaan yang Masih Perlu Dijawab Klien

1. Nama usaha final (untuk domain dan branding)
2. Kota operasional utama
3. Nomor WhatsApp bisnis yang dipakai
4. Harga paket yang boleh ditampilkan publik?
5. Ada foto pendamping asli / logo sudah ada?
6. Siapa yang akan kelola/update website setelah jadi?

---

## Cara Kerja Sesi Ini

Setiap kali mulai sesi baru tentang proyek ini:
1. Baca CLAUDE.md ini dulu untuk konteks
2. Fokus pada **landing page MVP** — jangan langsung ke sistem kompleks
3. Semua fitur di luar scope MVP → catat di PRD sebagai "Fase berikutnya"
4. Output utama = kode HTML/CSS yang bisa langsung dipakai klien