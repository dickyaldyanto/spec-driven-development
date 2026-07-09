# Bug Report: [Ringkasan Bug]

<!--
Template untuk report + diagnose bug.
Gunakan pattern: Reproduce → Diagnose → Fix → Verify.
-->

## Metadata

- **Reporter:** [Nama]
- **Date:** [YYYY-MM-DD]
- **Severity:** Medium <!-- Critical | High | Medium | Low -->
- **Status:** New <!-- New | Confirmed | In Progress | Fixed | Won't Fix -->

---

## 📋 Summary

<!-- Satu kalimat: apa yang salah. -->

[Contoh: "Total keranjang berubah jadi 'Rp NaN' saat user mengosongkan quantity input."]

---

## 🖥️ Environment

- **App version / branch:** [Version atau nama branch]
- **Browser / OS:** [Contoh: Chrome 120 / macOS 14]
- **Device:** [Contoh: Desktop / iPhone 14 / etc]
- **URL / route:** [Halaman tempat bug muncul]

---

## 🔄 Steps to Reproduce

<!-- Langkah persis untuk reproduce bug. Semakin detail semakin bagus. -->

1. [Langkah 1]
2. [Langkah 2]
3. [Langkah 3]
4. [Amati: apa yang terjadi]

**Contoh:**
1. *Buka halaman utama Warung Cart*
2. *Klik "+ Add to Cart" pada Kopi Robusta*
3. *Klik input Quantity di panel keranjang*
4. *Tekan Ctrl+A → Delete untuk kosongkan input*
5. *Klik area kosong (blur event trigger)*
6. *Amati: Subtotal & Total berubah jadi "Rp NaN"*

---

## ✅ Expected Behavior

<!-- Apa yang seharusnya terjadi. -->

[Contoh: "Quantity harusnya tidak boleh kosong. Kalau user hapus semua, default ke 1."]

---

## ❌ Actual Behavior

<!-- Apa yang benar-benar terjadi. -->

[Contoh: "Quantity jadi empty string, perhitungan `price * ''` menghasilkan NaN, dan UI tampil 'Rp NaN' di semua total."]

---

## 📸 Screenshots / Logs

<!-- Attach screenshot atau paste console log. -->

[Deskripsi screenshot atau paste log]

---

## 💥 Impact / Severity

- **Users affected:** [Semua | Sebagian | Edge case]
- **Frequency:** [Selalu | Sering | Kadang | Jarang]
- **Workaround:** [Ada, yaitu... | Tidak ada]
- **Business impact:** [Deskripsi dampak ke user/bisnis]

---

## 🔬 Hypothesis / Root Cause

<!-- Optional: dugaan root cause kalau sudah investigate. -->

**Hipotesis 1:** [Deskripsi hipotesis]
- Bukti pendukung: [...]
- Cara verify: [...]

**Hipotesis 2:** [Alternatif]

---

## 🔧 Proposed Fix

<!-- Optional: kalau sudah tau fix-nya. -->

**Fix:** [Deskripsi perubahan]

```javascript
// Before:
[kode yang salah]

// After:
[kode yang benar]
```

**Files affected:** [List file yang berubah]

---

## ✔️ Verification Steps

<!-- Cara verify fix bekerja. -->

- [ ] Reproduce steps di atas — sudah TIDAK muncul lagi
- [ ] Fitur lain yang terkait masih jalan normal (no regression)
- [ ] Edge case: [test scenario tambahan]

---

## 🔗 Related

- **Related issues:** [Link ke bug lain, PR, discussion]
- **Similar bugs:** [Bug lain yang mirip pattern-nya]
