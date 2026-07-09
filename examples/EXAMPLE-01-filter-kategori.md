# Feature Spec: Filter Produk by Kategori

## Metadata

- **Author:** Aldy
- **Date:** 2026-07-08
- **Status:** In Progress
- **Related:** [Bug #3 voucher, hands-on training Sesi 2]

---

## 🎯 Goal

User bisa filter produk berdasarkan kategori (Minuman, Makanan, Kerajinan, Fashion) supaya nemuin produk yang mereka cari lebih cepat.

---

## 🌏 Context / Why

Saat ini Warung Cart punya 8 produk yang tampil semua di grid. Katalog akan berkembang menjadi 50+ produk dalam 3 bulan ke depan (target UMKM). Tanpa filter, user harus scroll seluruh katalog untuk nemuin produk kategori spesifik — friction yang bikin conversion turun.

Feedback dari 5 user testing:
- "Susah nyari kalau produknya banyak"
- "Pengennya bisa lihat khusus makanan aja"

---

## 👤 User Story

**As a** shopper di Warung Cart
**I want** filter produk berdasarkan kategori
**So that** saya bisa fokus lihat produk yang saya cari tanpa scrolling seluruh katalog

---

## ✅ Functional Requirements

1. Dropdown filter muncul di atas product grid dengan label "Kategori:"
2. Options dropdown: `Semua`, `Minuman`, `Makanan`, `Kerajinan`, `Fashion`
3. Default value: `Semua` (tampilkan semua produk)
4. Perubahan dropdown langsung filter produk secara real-time (tanpa tombol submit)
5. Filter hanya mempengaruhi tampilan grid produk — cart tidak terpengaruh (item existing tetap)
6. Kalau kategori dipilih dan tidak ada produk match, tampilkan empty state message: "Tidak ada produk untuk kategori ini"
7. Filter state persist selama session browser (kalau scroll → back ke atas, filter masih sama)

---

## 🎨 Non-Functional Requirements

- **Performance:** Filter response < 100ms untuk 100+ produk (client-side filter, no API call)
- **UX:** Filter tetap terlihat saat scroll (sticky di atas grid untuk mobile: TIDAK, cukup di posisi statis untuk versi pertama)
- **Accessibility:**
  - Dropdown navigable dengan keyboard
  - Ada `<label>` yang terhubung ke `<select>`
  - Screen reader announce perubahan selection
- **Compatibility:** Chrome, Firefox, Safari, Edge (versi terbaru)

---

## 🚫 Out of Scope

- **Multi-select filter** — hanya single category di versi pertama
- **Search by keyword** — akan jadi fitur terpisah (SPEC-003)
- **Save filter preference ke backend** — belum ada user account
- **Sort by price/name** — fitur terpisah
- **Filter berdasarkan harga range** — future consideration

---

## 🧪 Acceptance Criteria

- **GIVEN** halaman awal Warung Cart, **WHEN** halaman selesai render, **THEN** dropdown tampil dengan value `Semua` dan semua 8 produk tampil di grid.

- **GIVEN** dropdown di-set ke `Minuman`, **WHEN** user pilih, **THEN** hanya produk kategori Minuman yang tampil (Kopi Robusta, Teh Herbal, Madu Hutan) — total 3 produk.

- **GIVEN** cart berisi 2 item (Kopi Robusta + Kripik Singkong), **WHEN** user ganti filter dari `Semua` ke `Fashion`, **THEN** grid hanya tampil produk Fashion (Kaos Custom), tapi cart tetap berisi 2 item asli.

- **GIVEN** filter di-set ke kategori yang tidak punya produk (skenario hipotetis), **WHEN** grid di-render, **THEN** muncul pesan "Tidak ada produk untuk kategori ini".

- **GIVEN** user pakai keyboard only, **WHEN** Tab ke dropdown lalu tekan panah bawah lalu Enter, **THEN** kategori terpilih dan grid ter-update.

---

## 🔗 Dependencies

- **Depends on:** Data produk existing (`data.js`) yang sudah punya field `category`
- **Affects:** Function `renderProducts` di `app.js`, HTML struktur di `index.html`
- **Blocks:** Tidak ada

---

## ⚠️ Risks & Open Questions

- **Risk:** Kalau list kategori bertambah banyak (10+), dropdown jadi panjang → **Mitigation:** Versi pertama masih 4 kategori, akan revisit kalau tumbuh.
- **Open question:** Apakah perlu icon di setiap option? → **Decision:** Tidak untuk versi pertama, keep simple.

---

## 🧪 Testing Plan

**Manual test cases:**
1. Load halaman, verify default `Semua` + semua produk tampil
2. Pilih tiap kategori satu-satu, verify hanya produk sesuai tampil
3. Add produk ke cart, ganti filter, verify cart tidak berubah
4. Test keyboard nav (Tab, Arrow, Enter)
5. Test di mobile viewport (< 768px)

**Edge cases:**
- Filter ke kategori kosong → empty state message
- Refresh page → filter reset ke `Semua` (versi pertama tidak persist ke localStorage)

**Automated tests (kalau ada waktu):**
- Unit test untuk filter function
- Integration test untuk state + render flow

---

## 📸 Mockups / References

- Rough layout: dropdown di atas produk grid, sebelah kiri
- Referensi UX: Tokopedia category filter pattern
- Padding & spacing: konsisten dengan design tokens existing di `style.css`

---

## 📝 Notes

- Advanced peserta training bisa tambahkan enhancement: multi-select, persist ke localStorage, atau animation transition antar kategori.
- Kalau feature ini sukses, next iteration mungkin: search + sort.
