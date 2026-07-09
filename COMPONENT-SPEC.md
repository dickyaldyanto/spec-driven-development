# Component Spec: [ComponentName]

<!--
Template untuk komponen UI (React/Vue/vanilla).
Fokus di kontrak: props, state, behavior, edge case.
-->

## Metadata

- **Author:** [Nama]
- **Date:** [YYYY-MM-DD]
- **Status:** Draft

---

## 🎯 Purpose

<!-- Satu kalimat: apa yang komponen ini lakukan. -->

[Contoh: "Dropdown untuk memilih kategori produk yang akan di-filter di grid."]

---

## 📥 Props / Inputs

<!-- Kontrak input dari parent. -->

| Prop | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `categories` | `string[]` | ✓ | — | List kategori yang bisa dipilih |
| `selected` | `string` | ✓ | — | Kategori yang sedang aktif |
| `onChange` | `(value: string) => void` | ✓ | — | Callback saat kategori berubah |
| `placeholder` | `string` | ✗ | `"Pilih kategori"` | Text placeholder |
| `disabled` | `boolean` | ✗ | `false` | Disable dropdown |

---

## 🧠 State

<!-- State internal yang komponen ini kelola. -->

| State | Type | Initial | Description |
|-------|------|---------|-------------|
| `isOpen` | `boolean` | `false` | Apakah dropdown sedang terbuka |

<!-- Kosongkan bagian ini kalau komponen stateless. -->

---

## 🎬 Behavior

<!-- Bagaimana komponen bereaksi terhadap events. -->

- **On mount:** [Deskripsi apa yang terjadi saat pertama render]
- **On click trigger:** [Toggle isOpen]
- **On option select:** [Call onChange(selectedValue), close dropdown]
- **On outside click:** [Close dropdown tanpa perubahan]
- **On Escape key:** [Close dropdown]

---

## 🎨 Visual States

<!-- List semua state visual yang mungkin. -->

- **Default (closed):** [Deskripsi tampilan]
- **Open:** [Deskripsi]
- **Selected value:** [Bagaimana selected value ditampilkan]
- **Disabled:** [Deskripsi]
- **Loading:** [Kalau applicable]
- **Error:** [Kalau applicable]

Referensi desain: [Link Figma / screenshot / description]

---

## 🧩 Edge Cases

<!-- Cases yang harus di-handle dengan benar. -->

- **Empty categories array:** [Perilaku yang diharapkan]
- **selected value tidak ada di categories:** [Perilaku]
- **Very long category name:** [Truncate? Wrap?]
- **Many categories (100+):** [Scroll? Search?]
- **Loading state:** [Show skeleton? Disable?]

---

## ♿ Accessibility

<!-- Kebutuhan a11y yang harus dipenuhi. -->

- **Keyboard navigation:**
  - Tab: focus dropdown
  - Enter/Space: toggle open
  - Arrow up/down: navigate options
  - Enter: select highlighted option
  - Escape: close dropdown
- **ARIA attributes:**
  - `aria-haspopup="listbox"`
  - `aria-expanded={isOpen}`
  - `aria-labelledby="[label-id]"`
- **Focus management:** Return focus to trigger after close
- **Screen reader:** Announce selected value on change

---

## 📱 Responsive

<!-- Bagaimana komponen adapt di viewport berbeda. -->

- **Desktop:** [Deskripsi]
- **Tablet:** [Deskripsi]
- **Mobile:** [Deskripsi — mungkin jadi fullscreen sheet?]

---

## 🔗 Dependencies

- **External libraries:** [Contoh: floating-ui untuk positioning]
- **Design tokens:** [Warna, spacing dari design system]
- **Shared components:** [Contoh: pakai Button, Icon dari shared]

---

## 🧪 Testing Checklist

- [ ] Render dengan props default
- [ ] Render dengan semua props required
- [ ] Toggle open/close behavior
- [ ] onChange dipanggil dengan value yang benar
- [ ] Keyboard navigation berfungsi
- [ ] Screen reader announcement benar
- [ ] Edge cases ke-handle (empty, long text, disabled)
- [ ] Responsive breakpoints ke-test
- [ ] No console errors/warnings

---

## 📝 Usage Example

<!-- Contoh cara pakai komponen ini. -->

```jsx
<CategoryDropdown
  categories={["Semua", "Minuman", "Makanan", "Kerajinan", "Fashion"]}
  selected={selectedCategory}
  onChange={setSelectedCategory}
  placeholder="Pilih kategori"
/>
```
