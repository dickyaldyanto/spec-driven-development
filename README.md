# 📋 Spec-Driven Coding — Template Pack

Kumpulan template untuk memulai spec-driven development. Drop folder ini ke project mana pun — atau ke folder `docs/` di project lu.

---

## 🤔 Kenapa Spec-Driven?

**Prompt = ngobrol. Spec = kontrak.**

Ngobrol dengan AI cocok untuk task cepat ("bikin button biru"). Tapi untuk kerjaan serius, ngobrol punya masalah:

- 😵 **Konteks hilang** setelah beberapa iterasi
- 🤷 **Ambigu** — AI (dan tim) bisa interpret beda
- ❌ **Sulit di-review** — tidak jelas kapan "done"
- 🔁 **Sulit di-iterate** — kerjaan ulang kalau ada perubahan

Spec menyelesaikan semua itu:

- ✅ **Konteks terdokumentasi** — bisa dibaca ulang, dipakai ulang
- ✅ **Explicit** — tidak ada interpretasi ganda
- ✅ **Reviewable** — acceptance criteria jelas
- ✅ **Iteratable** — update spec, re-generate implementation

---

## 🔄 Workflow Spec-Driven

```
   ┌─────────┐   ┌─────────────┐   ┌──────────┐   ┌─────────┐   ┌──────┐
   │ Ide     │ → │ Tulis Spec  │ → │ AI       │ → │ Review  │ → │ Ship │
   └─────────┘   └─────────────┘   │ Implement│   └────┬────┘   └──────┘
                       ↑           └──────────┘        │
                       │                               │
                       └───────── Iterate ─────────────┘
```

**5 langkah:**

1. **Ide** — kamu punya sesuatu yang mau dibangun/fix
2. **Tulis Spec** — pakai template di bawah, jelaskan dengan jelas
3. **AI Implement** — kasih spec ke Claude/Copilot/Cursor, minta implement
4. **Review** — cek output cocok spec? Ada edge case yang ke-miss?
5. **Iterate** atau **Ship** — kalau ok, deploy. Kalau ada gap, refine spec dan ulang

---

## 📚 5 Template Utama

| Template | Kapan Pakai | Ukuran |
|----------|-------------|--------|
| **FEATURE-SPEC.md** | Fitur baru dengan scope lumayan (1-3 hari kerja) | Comprehensive |
| **USER-STORY.md** | Perubahan kecil, single-purpose | Compact |
| **BUG-REPORT.md** | Reporting & diagnosis bug | Compact |
| **COMPONENT-SPEC.md** | Bikin komponen UI baru | Medium |
| **ADR.md** | Decision teknis besar (pilih library, ubah arsitektur) | Compact |

**Kapan pakai yang mana?**

- **Bikin fitur baru:** `FEATURE-SPEC` (kalau besar) atau `USER-STORY` (kalau kecil)
- **Fix bug:** `BUG-REPORT` — trigger workflow reproduce → diagnose → fix → verify
- **Bikin komponen UI:** `COMPONENT-SPEC` — fokus di props, state, edge cases
- **Bikin keputusan arsitektur:** `ADR` — dokumentasikan konteks & rasional

---

## 💡 Tips Prompt AI dengan Spec

### Pattern dasar
```
Ini spec untuk fitur yang mau saya bangun. Tolong implementasikan
sesuai spec, jangan tambahkan feature lain di luar scope:

[tempel spec di sini]

Kalau ada requirement yang ambigu atau kontradiksi, tanya dulu
sebelum implement.
```

### Untuk debugging pakai bug report
```
Saya nemu bug berikut. Tolong:
1. Explain code yang relevan
2. Kasih hipotesis root cause (max 2)
3. Sarankan fix minimal
4. Test scenarios untuk verify

[tempel bug report + code yang relevan]
```

### Untuk review implementation
```
Ini spec:
[tempel spec]

Ini implementation yang saya (atau AI) tulis:
[tempel code]

Tolong review: apakah implementation cocok spec? Ada acceptance
criteria yang belum ke-cover? Ada edge case yang ke-miss?
```

---

## 📁 Struktur yang Disarankan

Di project lu, taruh spec di folder `docs/specs/`:

```
your-project/
├── docs/
│   └── specs/
│       ├── SPEC-001-filter-produk.md
│       ├── SPEC-002-voucher-support.md
│       ├── BUG-001-nan-quantity.md
│       └── ADR-001-choose-react-vs-vue.md
├── src/
└── ...
```

Naming convention:
- `SPEC-XXX-nama-singkat.md` — fitur
- `BUG-XXX-nama-singkat.md` — bug
- `ADR-XXX-nama-singkat.md` — decision
- Angka `XXX` = urutan, bukan tanggal

---

## 📖 Cek Contoh

Folder `examples/` berisi spec yang sudah diisi lengkap:

- **`EXAMPLE-01-filter-kategori.md`** — spec fitur filter untuk Warung Cart (pakai FEATURE-SPEC)
- **`EXAMPLE-02-tunjangan-tetap.md`** — spec tambah tunjangan untuk THR Calculator (pakai USER-STORY)

Baca contoh dulu sebelum mulai bikin sendiri — biar dapet feel-nya.

---

## 🎓 Level Up

Kalau udah nyaman dengan template dasar:
1. **Kolaborasi** — pakai spec sebagai communication tool dengan tim
2. **Version control** — spec juga di-git commit, di-review lewat PR
3. **Living docs** — update spec seiring project berkembang
4. **Automation** — pakai spec sebagai input untuk generate test cases, docs, dll

Spec-driven bukan cuma untuk AI — ini practice yang bagus buat kerja tim dan project besar.
