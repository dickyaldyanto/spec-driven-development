# User Story: Tunjangan Tetap dalam Perhitungan THR

## Metadata

- **Author:** Aldy
- **Date:** 2026-07-08
- **Priority:** P1
- **Estimate:** ~1 jam

---

## Story

**As a** HR/pengelola gaji yang pakai kalkulator THR
**I want** memasukkan tunjangan tetap karyawan sebagai basis THR
**So that** hasil perhitungan sesuai Permenaker No. 6/2016 yang menyatakan THR dihitung dari upah (gaji pokok + tunjangan tetap)

---

## Acceptance Criteria

- **GIVEN** form THR dengan field baru "Tunjangan Tetap", **WHEN** user isi gaji 5.000.000 + tunjangan 1.000.000 + masa kerja 12 bulan, **THEN** THR = 6.000.000 (basis 6jt × 1)

- **GIVEN** field Tunjangan Tetap dikosongkan, **WHEN** user submit, **THEN** perhitungan pakai gaji saja (tunjangan default 0), tidak error

- **GIVEN** masa kerja 6 bulan, gaji 4.000.000, tunjangan 500.000, **WHEN** hitung, **THEN** THR = (6/12) × (4jt + 500rb) = 2.250.000 (bukan (6/12) × 4jt = 2jt)

- **GIVEN** hasil sudah tampil, **WHEN** user lihat rincian, **THEN** ada baris "Tunjangan tetap" yang menampilkan nilai tunjangan yang diinput

---

## Notes

**Referensi bisnis:**
Permenaker No. 6/2016 tentang THR Keagamaan Pasal 3:
- Upah = gaji pokok + tunjangan tetap
- THR = 1 bulan upah (masa kerja ≥ 12 bulan) atau prorata (< 12 bulan)

**Perubahan yang perlu:**
1. Tambah `<input type="number">` di HTML setelah field Gaji
2. Baca input di `hitungTHR`: `const tunjangan = Number(document.getElementById("tunjangan").value) || 0;`
3. Ubah rumus: `const basis = gaji + tunjangan;` lalu pakai `basis` di perhitungan THR
4. Tambah baris di HTML rincian: `<dt>Tunjangan tetap</dt><dd id="r-tunjangan">Rp 0</dd>`
5. Update DOM: `document.getElementById("r-tunjangan").textContent = formatRupiah(tunjangan);`

**Edge case yang perlu dipikir:**
- Tunjangan negatif? → treat as 0 atau show error (versi pertama: pakai 0)
- Tunjangan sangat besar? → tidak ada limit, hitung sesuai input

---

## Definition of Done

- [ ] Field "Tunjangan Tetap" muncul di form
- [ ] Perhitungan pakai basis (gaji + tunjangan) untuk full & prorata
- [ ] Baris tunjangan tampil di rincian hasil
- [ ] Kalau tunjangan kosong, default 0 (tidak error)
- [ ] Tidak ada error di console
- [ ] Semua acceptance criteria lulus manual test
- [ ] Layout form masih rapi (tidak break di mobile)
