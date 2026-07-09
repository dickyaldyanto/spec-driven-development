# ADR-XXX: [Judul Keputusan]

<!--
ADR = Architecture Decision Record.
Dokumentasi keputusan teknis penting: kenapa milih X, bukan Y.
Ini bukti tertulis untuk diri lu 6 bulan lagi (atau tim baru) — supaya tidak lupa kenapa milih ini.
-->

## Metadata

- **Author:** [Nama]
- **Date:** [YYYY-MM-DD]
- **Status:** Proposed <!-- Proposed | Accepted | Deprecated | Superseded -->
- **Supersedes:** [Link ke ADR yang di-replace, kalau ada]

---

## 🧭 Context

<!-- Situasi yang bikin keputusan ini perlu diambil. Konteks bisnis + teknis. -->

[Contoh:
"Kita perlu framework untuk state management di aplikasi warung cart yang scale.
Saat ini state di-manage manual dengan variable global (`let cart = []`).
Ada 3 fitur baru yang akan dibangun (favorit, riwayat, wishlist) yang butuh
state sharing antar komponen. Kalau tetap pakai variable global, akan cepat
jadi spaghetti."]

---

## 🎯 Decision

<!-- Keputusan yang diambil. Jelas dan spesifik. -->

[Contoh: "Kita akan pakai Zustand untuk state management, bukan Redux atau Context API."]

---

## 💭 Rationale

<!-- Kenapa keputusan ini. Faktor-faktor yang mempengaruhi. -->

[Contoh:
"1. **Learning curve rendah** — API Zustand mirip vanilla JS. Tim bisa belajar dalam 1-2 jam.
2. **Bundle size kecil** — Zustand ~1KB vs Redux ~10KB.
3. **Boilerplate minim** — tidak perlu actions/reducers/dispatch.
4. **DevTools support** — bisa integrasi Redux DevTools.
5. **Battle-tested** — dipakai Vercel, Netflix, dll."]

---

## 🔀 Alternatives Considered

<!-- Opsi lain yang dipertimbangkan + kenapa tidak dipilih. -->

**1. Redux + Redux Toolkit**
- ✅ Ecosystem paling matang
- ❌ Boilerplate banyak, overkill untuk scope kita
- ❌ Learning curve lebih tinggi untuk tim yang belum familiar

**2. Context API (built-in React)**
- ✅ Tidak perlu install library
- ❌ Performance issue kalau state banyak (re-render tree)
- ❌ Butuh custom hook pattern untuk clean

**3. Jotai / Recoil**
- ✅ Atomic state, powerful
- ❌ Mental model beda, lebih susah untuk newbie
- ❌ Ecosystem lebih kecil dari Zustand

---

## ✅ Consequences

<!-- Konsekuensi dari keputusan — positif DAN negatif. -->

### Positif
- [Konsekuensi baik #1]
- [Konsekuensi baik #2]

### Negatif
- [Konsekuensi buruk / trade-off]
- [Hal yang jadi lebih sulit]

### Netral
- [Yang berubah tapi tidak better/worse]

**Contoh:**

*Positif:*
- *State management jadi lebih maintainable*
- *Bisa share state antar komponen tanpa prop drilling*
- *Test lebih mudah — bisa mock store*

*Negatif:*
- *Ada 1 dependency baru (~1KB bundle)*
- *Tim perlu belajar Zustand pattern (~2 jam)*

*Netral:*
- *Existing code perlu di-refactor migrate dari variable global*

---

## 📅 Implementation Plan

<!-- Tahapan migrasi / implementasi. -->

1. [Step 1]
2. [Step 2]
3. [Step 3]

**Contoh:**
1. *Install Zustand & setup DevTools integration*
2. *Migrate cart state dari variable global ke Zustand store*
3. *Refactor komponen yang akses cart untuk pakai `useCartStore`*
4. *Deprecate variable global `let cart = []`*
5. *Update tim dengan short doc / lunch-and-learn*

---

## 🔗 References

- [Link ke dokumentasi Zustand]
- [Link ke benchmark/comparison]
- [Link ke discussion thread]
