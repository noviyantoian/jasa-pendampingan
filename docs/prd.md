# PRD: Website MVP — Jasa Pendampingan Pasien Stroke
**Dokumen:** Product Requirements Document
**Versi:** 2.0 — MVP (Budget Kecil, Landing Page First)
**Tanggal:** Juni 2026
**Status:** Active
**Sebelumnya:** v1.0 (sistem penuh) → dipersempit ke MVP realistis sesuai budget klien

---

## 🎯 Satu Kalimat

> Buat website landing page yang membuat keluarga pasien stroke **langsung percaya dan menghubungi kami via WhatsApp dalam 60 detik setelah membuka website.**

---

## 1. Konteks & Keputusan MVP

### Mengapa Bukan Sistem Penuh?

| Sistem Penuh (v1.0) | MVP Landing Page (v2.0) |
|---------------------|------------------------|
| Login & registrasi | ❌ Tidak ada |
| Sistem booking online | ❌ Tidak ada → WA manual |
| Payment gateway / escrow | ❌ Tidak ada → bayar manual |
| Dashboard pendamping | ❌ Tidak ada |
| Laporan shift digital | ❌ Tidak ada |
| Rating & ulasan sistem | ❌ Tidak ada → testimoni statis |
| Backend & database | ❌ Tidak ada |
| **Total estimasi biaya** | **Rp 30–80 juta** | **Rp 3–8 juta** |
| **Waktu develop** | **3–6 bulan** | **2–4 minggu** |

### Filosofi MVP

Website bukan pengganti bisnis — website adalah **brosur digital interaktif** yang:
1. Membangun kepercayaan dalam 10 detik pertama
2. Menjelaskan layanan dengan jelas
3. Mengkonversi pengunjung jadi nomor WA yang menghubungi

Sistem kompleks dibangun **setelah ada revenue dan validasi pasar**, bukan sebelumnya.

---

## 2. Problem Statement

Keluarga pasien stroke membutuhkan pendamping profesional dan terpercaya, tetapi sulit menemukan layanan yang:
- Terlihat profesional dan meyakinkan (bukan sekadar grup FB atau poster)
- Transparan soal harga dan kompetensi pendamping
- Mudah dihubungi dan direspons cepat

Website MVP ini menjawab kebutuhan tersebut **tanpa perlu sistem teknis yang mahal**.

---

## 3. Target Pengguna (MVP)

**Satu persona utama: Keluarga Pasien**
- Anak atau pasangan pasien stroke, usia 30–55 tahun
- Mengakses via smartphone (prioritas)
- Mencari layanan darurat atau planned — butuh respons cepat
- Pertanyaan utama di kepala mereka:
  - "Apakah ini bisa dipercaya?"
  - "Berapa harganya?"
  - "Bagaimana cara memesannya?"
  - "Siapa orangnya yang akan menjaga orang tua saya?"

---

## 4. Tujuan MVP

| Tujuan | Ukuran Keberhasilan |
|--------|---------------------|
| Website terlihat profesional | Klien puas, tidak malu share ke calon pelanggan |
| Pengunjung paham layanan dalam 30 detik | Bounce rate < 60% di bulan pertama |
| Konversi ke WA / telepon | ≥ 5% pengunjung klik tombol WA |
| Website mobile-friendly | PageSpeed mobile score ≥ 70 |
| Bisa dikelola klien sendiri | Klien bisa update nomor WA / harga tanpa developer |

---

## 5. Scope MVP — Yang Dibangun

### Satu Halaman Landing Page dengan Seksi Berikut:

#### SEKSI 1 — Navbar
- Logo (text/gambar)
- Menu: Layanan | Harga | Pendamping | Kontak
- Tombol CTA: "Hubungi WA" (sticky di mobile)

**Acceptance criteria:**
- [ ] Sticky navbar saat scroll di desktop
- [ ] Hamburger menu di mobile
- [ ] Klik menu → smooth scroll ke seksi

---

#### SEKSI 2 — Hero (Above the Fold)
- Headline: emosional, menyentuh kekhawatiran keluarga
- Subheadline: menjelaskan solusi dalam 1–2 kalimat
- CTA primer: tombol hijau WhatsApp "Konsultasi Gratis via WA"
- CTA sekunder: "Lihat Layanan Kami" (scroll down)
- Background: foto/ilustrasi pendamping dengan pasien (hangat, bukan steril)

**Contoh copy headline:**
> "Orang Tua Anda Layak Didampingi dengan Penuh Kasih"
> *Tenaga pendamping terlatih, siap 24 jam menemani pemulihan pasien stroke di RS maupun di rumah.*

**Acceptance criteria:**
- [ ] Headline + CTA terlihat tanpa scroll di layar 375px (iPhone SE)
- [ ] Tombol WA berwarna hijau (#25D366), ada ikon WA
- [ ] Foto/ilustrasi tidak membuat teks susah dibaca

---

#### SEKSI 3 — Trust Bar (Angka Kepercayaan)
- 3–4 angka: "X+ Pasien Dilayani" | "X Pendamping Terverifikasi" | "X Kota" | "X Tahun Pengalaman"
- Background biru atau hijau subtle

**Acceptance criteria:**
- [ ] Tampil 1 baris di desktop, 2x2 grid di mobile
- [ ] Angka menonjol, label kecil di bawahnya

---

#### SEKSI 4 — Layanan Kami
- 2 kartu layanan:
  - 🏥 **Pendampingan di Rumah Sakit** — deskripsi 3–5 poin apa yang dilakukan
  - 🏠 **Perawatan Bedrest di Rumah** — deskripsi 3–5 poin
- Masing-masing ada tombol "Tanya via WA"

**Acceptance criteria:**
- [ ] 2 kolom di desktop, 1 kolom (stack) di mobile
- [ ] Daftar poin menggunakan ikon centang atau bintang

---

#### SEKSI 5 — Cara Kerja (3 Langkah)
- Langkah 1: 📞 Hubungi Kami — konsultasi gratis via WA
- Langkah 2: 🤝 Kami Carikan Pendamping — sesuai kebutuhan & jadwal
- Langkah 3: ✅ Pendamping Hadir — tepat waktu, siap bertugas

**Acceptance criteria:**
- [ ] Tampil horizontal (1–2–3) di desktop, vertikal di mobile
- [ ] Ikon/ilustrasi sederhana per langkah

---

#### SEKSI 6 — Paket & Harga
- 3 kartu harga:
  - **Per Shift (8 jam)** — Rp [harga] — cocok untuk: ...
  - **Per Hari (24 jam)** — Rp [harga] — cocok untuk: ...
  - **Per Minggu** — Rp [harga] — cocok untuk: ...
- Catatan: "Harga dapat disesuaikan. Konsultasikan kebutuhan Anda."
- Tombol WA di setiap kartu

**Acceptance criteria:**
- [ ] Kartu "Per Hari" bisa diberi label "Paling Populer"
- [ ] Harga bisa dikosongkan / diganti "Hubungi Kami" jika klien tidak mau tampilkan
- [ ] 3 kolom di desktop, 1 kolom di mobile

---

#### SEKSI 7 — Pendamping Kami
- 3–4 kartu pendamping
- Isi per kartu: Foto (bulat), Nama, Pengalaman X tahun, Sertifikasi, Badge "Terverifikasi"
- Catatan di bawah: "Daftar lengkap pendamping tersedia saat konsultasi"

**Acceptance criteria:**
- [ ] Grid 3–4 kolom di desktop, 2 kolom di mobile, 1 kolom di layar kecil
- [ ] Foto placeholder tersedia jika foto asli belum ada

---

#### SEKSI 8 — Kenapa Memilih Kami
- 4 poin dengan ikon:
  - 🎓 Terlatih & Tersertifikasi
  - ⏰ Siap 24 Jam, 7 Hari
  - 📋 Laporan Kondisi Berkala ke Keluarga
  - 💬 Komunikasi Terbuka & Transparan
- Layout: 2x2 grid

---

#### SEKSI 9 — Testimoni
- 3–4 kartu testimoni
- Isi: Kutipan (2–3 kalimat), Nama pemberi testimoni, Keterangan ("Keluarga pasien RS Gatot Subroto")
- Bisa pakai inisial nama jika privasi

**Acceptance criteria:**
- [ ] Desain kartu berbeda dari kartu layanan (visual kaya kutipan)
- [ ] Bisa dikosongkan / diisi placeholder dulu

---

#### SEKSI 10 — FAQ (Accordion)
Minimal 6 pertanyaan umum:
1. Apa saja yang dilakukan pendamping?
2. Apakah pendamping punya sertifikasi medis?
3. Berapa lama minimal pemesanan?
4. Bagaimana jika pendamping tidak cocok?
5. Apakah layanan tersedia 24 jam?
6. Bagaimana cara pembayaran?

**Acceptance criteria:**
- [ ] Accordion — klik pertanyaan → jawaban muncul/tutup
- [ ] Satu FAQ bisa terbuka sekaligus (atau semua tutup)

---

#### SEKSI 11 — Form Kontak & CTA Akhir
- Judul: "Siap Mendampingi. Hubungi Kami Sekarang."
- Form sederhana: Nama | Nomor HP | Jenis Layanan (dropdown: RS / Rumah) | Pesan
- Tombol submit → kirim ke email pemilik via Formspree
- Di samping/bawah form: Tombol WA besar + nomor WA + jam operasional

**Acceptance criteria:**
- [ ] Form tidak butuh backend — pakai Formspree (gratis 50 submit/bulan)
- [ ] Setelah submit: pesan sukses "Terima kasih, kami akan menghubungi dalam 1x24 jam"
- [ ] Validasi: nomor HP wajib diisi

---

#### SEKSI 12 — Footer
- Logo + tagline
- Alamat & kota operasional
- Nomor WA (klik langsung buka WA)
- Email
- Link sosmed (Instagram, dll — jika ada)
- Copyright

---

## 6. Desain Visual

### Palet Warna
| Elemen | Kode | Penggunaan |
|--------|------|-----------|
| Primary | `#2C7BE5` | Heading, link, navbar |
| Secondary | `#34C9A0` | Aksen positif, badge |
| CTA WA | `#25D366` | Semua tombol WhatsApp |
| CTA Utama | `#F5873A` | Tombol non-WA |
| Background | `#F7F8FA` | Background section selang-seling |
| Text | `#1A1A2E` | Teks utama |
| Text Muted | `#6B7280` | Teks sekunder |

### Tipografi
- **Heading:** Poppins (Google Fonts) — berat 600–700
- **Body:** Inter (Google Fonts) — berat 400–500
- **Ukuran minimum:** 16px body (ramah semua usia)

### Prinsip UI
- Mobile-first (375px ke atas)
- Kontras tinggi (WCAG AA minimum)
- Tombol WA selalu ada dan visible
- Seksi alternating background (putih → abu terang → putih)
- Foto: hangat, nyata, bukan stock photo steril

---

## 7. Stack Teknis (Rekomendasi)

### Opsi A — Developer Build (Rekomendasi Kualitas Terbaik)
```
HTML5 + CSS3 + Vanilla JS
├── Tidak ada framework berat
├── Form: Formspree.io (gratis)
├── Font: Google Fonts
├── Ikon: Lucide / Heroicons (SVG, gratis)
├── Hosting: Vercel / Netlify (gratis)
└── Domain: Niagahoster / Rumahweb (Rp 150–300rb/tahun)
```

### Opsi B — WordPress (Klien Mau Kelola Sendiri)
```
WordPress + Elementor Free
├── Theme: Astra / GeneratePress (gratis)
├── Form: WPForms Lite / Contact Form 7
├── Hosting: Niagahoster Hosting Starter (Rp 500rb/tahun)
└── Domain: inklusif dengan hosting
```

**Rekomendasi:** Opsi A untuk kualitas dan kecepatan, Opsi B jika klien ingin update konten sendiri.

---

## 8. Yang BELUM Dibangun di MVP (Simpan untuk Fase 2+)

Semua fitur ini valid dan penting — dibangun setelah MVP live dan ada revenue:

| Fitur | Estimasi Fase |
|-------|---------------|
| Sistem registrasi & login | Fase 2 |
| Booking online dengan kalender | Fase 2 |
| Dashboard keluarga pasien | Fase 2 |
| Dashboard pendamping | Fase 2 |
| Payment gateway (Midtrans/Xendit) | Fase 2 |
| Laporan shift digital | Fase 2 |
| Sistem rating & ulasan | Fase 2 |
| Notifikasi WA otomatis (Wati/Fonnte) | Fase 2 |
| Live chat | Fase 3 |
| Tracking lokasi pendamping | Fase 3 |
| Paket berlangganan | Fase 3 |
| Tombol SOS darurat | Fase 3 |
| Aplikasi mobile (iOS/Android) | Fase 4 |

---

## 9. Konten yang Perlu Disiapkan Klien

Sebelum pengembangan dimulai, klien perlu menyiapkan:

- [ ] Nama usaha final
- [ ] Nomor WhatsApp bisnis
- [ ] Alamat / kota operasional
- [ ] Harga layanan (atau keputusan: tampil / tidak di website)
- [ ] Foto 3–4 pendamping (opsional, bisa pakai placeholder)
- [ ] 3–4 testimoni dari pelanggan lama (opsional)
- [ ] Logo (opsional — bisa dibuat oleh developer)
- [ ] Foto hero (pendamping dengan pasien, atmosfer hangat)

---

## 10. Timeline Pengembangan MVP

| Minggu | Kegiatan |
|--------|----------|
| **Minggu 1** | Kumpulkan konten dari klien, finalisasi copy/teks |
| **Minggu 2** | Develop HTML/CSS semua seksi |
| **Minggu 3** | Review klien, revisi, setup form & WA link |
| **Minggu 4** | Testing mobile/desktop, deploy, domain connect |

**Total waktu:** 2–4 minggu tergantung kecepatan feedback klien

---

## 11. Metrik Keberhasilan MVP

| Metrik | Target 1 Bulan Pertama |
|--------|----------------------|
| Website live & bisa diakses | ✅ Wajib |
| Mobile-friendly (Google Test) | ✅ Lulus |
| PageSpeed score mobile | ≥ 70 |
| Klik tombol WA dari website | ≥ 10 klik/minggu |
| Form kontak terkirim | ≥ 3 inquiry/minggu |
| Klien puas dengan tampilan | ✅ Wajib |

---

## 12. Pertanyaan Terbuka

| # | Pertanyaan | Perlu dijawab sebelum |
|---|-----------|----------------------|
| 1 | Nama usaha final untuk domain & branding | Sebelum develop |
| 2 | Harga boleh ditampilkan atau "hubungi kami"? | Sebelum develop |
| 3 | Ada foto pendamping asli? | Minggu 1 |
| 4 | Nomor WA bisnis yang dipakai? | Minggu 1 |
| 5 | Klien ingin kelola website sendiri setelah jadi? | Tentukan stack (WP vs HTML) |
| 6 | Ada logo atau perlu dibuatkan? | Minggu 1 |

---

*MVP adalah langkah pertama. Website ini tidak harus sempurna — harus ada dan bekerja dulu. Iterasi dilakukan berdasarkan feedback nyata dari pelanggan.*