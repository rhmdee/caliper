# Caliper UI/UX Design Standards (Figma & FigCraft)

## 1. Struktur Frame Overlay & Popup UI (Modal, Dialog, Drawer, Sheet)

Setiap kali membuat UI yang membutuhkan *background overlay* atau komponen popup (**Modal, Dialog, AlertDialog, Drawer, Sheet, Popover penuh**), ikuti struktur hierarki berikut:

1. **Pertahankan Auto Layout pada Frame Layar Utama (Root Screen):**
   - Dilarang mengubah `layout` frame layar utama menjadi `null` / None hanya untuk menaruh overlay.
   - Halaman utama di belakang overlay tetap berada di alur auto-layout normal.
2. **Gunakan Satu Frame `*Overlay` dengan `absolute: true`:**
   - Buat frame overlay (`AlertDialogOverlay`, `DialogOverlay`, `DrawerOverlay`, `SheetOverlay`) di level atas layar (`x: 0, y: 0`, ukuran penuh layar, `cornerRadius` mengikuti layar, `clip: true`).
   - Aktifkan **`absolute: true`** (ignore auto layout) dengan `constraints: {horizontal: "left", vertical: "top"}` agar mengambang penuh di atas halaman tanpa merusak auto-layout layar utama.
3. **Transparansi Scrim Wajib pada Paint (`fills`), Bukan Properti `opacity` Layer:**
   - Set properti layer **`opacity: 1`** pada frame `*Overlay`.
   - Atur transparansi scrim **hanya pada paint fill**, contoh: `fills: [{"type": "solid", "color": "#09090B", "opacity": 0.25}]`. Ini menjaga konten popup di dalamnya tetap solid 100%.
4. **Komponen Popup (`*Content`) Wajib Menjadi Child Langsung di Dalam Frame `*Overlay`:**
   - Dilarang menaruh komponen popup sejajar (*sibling*) dengan overlay.
   - Atur posisi komponen melalui **Auto Layout milik frame `*Overlay`**:
     - **Modal / Dialog / AlertDialog (Terpusat):** `layout: "horizontal"` (atau `"vertical"`), `mainAlign: "center"`, `crossAlign: "center"`, `padding: 24`. Child `*Content` (`width` tetap, `sizingV: "hug"`).
     - **Right Drawer / Sheet (Desktop):** `layout: "horizontal"`, `mainAlign: "max"`, `crossAlign: "center"`, `padding: 12` (atau `[0,0,0,0]` jika flush). Child `*Content` (`width` tetap mis. `472`, `sizingV: "fill"`, tanpa drag handle mobile pada desktop view).
     - **Left Drawer / Sheet:** `layout: "horizontal"`, `mainAlign: "min"`, `crossAlign: "center"`, `padding: 12`.
     - **Bottom Drawer / Sheet (Mobile):** `layout: "vertical"`, `mainAlign: "max"`, `crossAlign: "center"`.

## 2. Copywriting UI Mockup (Bebas Catatan Dokumen & Meeting)

1. **Dilarang Memasukkan Catatan Dokumen atau Hasil Meeting ke Layar UI:**
   - Jangan tampilkan kode dokumen/requirement internal (`BR-xx`, `RULE-xx`, `SCR-Wxx`, `US-xx`), catatan rapat/FGD (`Catatan FGD...`, `Hasil Rapat...`), maupun penanda contoh (`(contoh)`) di judul halaman, kartu, tombol, label tabel, atau footer layar aplikasi.
   - Gunakan angka & data dummy yang realistis tanpa label `(contoh)`.
2. **Hanya Tampilkan Teks End-User:**
   - Teks penjelasan di layar hanya boleh ada jika memang dibutuhkan pengguna akhir (peringatan sebelum submit permanen, label bantuan input, empty state, pesan error), ditulis dalam bahasa produk yang natural.
3. **Judul Halaman Konsisten Tanpa Label Mode / Skenario:**
   - Dilarang menempelkan nama state, role, atau skenario test pada judul halaman di dalam layar aplikasi (mis. `Hadiah & Pencairan — Mode Read-Only`).
   - Letakkan label skenario (`EC-1`, `Mode Read-Only`, `Error 504`) hanya di **Step Label di luar/atas frame layar**.

## 3. Penamaan Judul Board & Dokumen UI/UX (Anti-Slop)

1. **Pisahkan Judul & Subjudul, Hindari Em Dash (`—`):**
   - Gunakan hierarki **Judul** (nama produk/proyek) + **Subjudul** (tujuan/isi konkret board), atau titik dua (`:`) untuk label singkat.
2. **Jangan Bocorkan Nama Skill atau Jargon Metodologi ke Judul Stakeholder:**
   - Hindari istilah meta-proses (*Pre-Design*, *Product Thinking*, *Macro User Flow*) di judul utama stakeholder. Tuliskan isi nyatanya dalam bahasa yang lugas.
3. **Konsistensi Bahasa & Ringkas:**
   - Samakan bahasa subjudul dan label section dengan bahasa utama konten board.

## 4. Notifikasi Toast Pasca-Submit

1. **Tanpa Wrapper Viewport:** Jangan membungkus Toast dengan frame `ToastViewport` seukuran layar penuh. Letakkan Toast langsung di bawah frame layar utama dengan **`absolute: true`**, `constraints: {horizontal: "right", vertical: "bottom"}`, posisi pojok kanan bawah (`margin 24px`).
2. **Success / Info / Warning Toast:** Tanpa tombol tutup (`×`), hilang otomatis setelah **5 detik**.
3. **Error Toast:** Wajib memiliki tombol tutup (`×`) dan tetap tampil sampai pengguna menutupnya.

## 5. Transparansi Frame Layout Wrapper & Anti-Slop Card Borders

Setiap frame yang berfungsi murni sebagai pembungkus struktur/Auto Layout (`Main Content Wrapper`, `*Row`, `*Col`, `*Stack`, `*Group`, `DrawerHeader`, `DrawerBody`, `Filter Group`, dsb.) **wajib transparan tanpa background fill (`fills: []`)**:
1. Segera hapus fill default `#FFFFFF` pada semua frame non-kartu, non-pill, dan non-overlay.
2. Background fill hanya boleh ada pada root screen, kartu konten, tabel header, pill/badge/tombol, drawer/dialog `*Content`, toast, dan `*Overlay` scrim.
3. Jangan sekadar menyembunyikan fill (`visible: false`); hapus fill-nya agar bersih untuk token binding dan Light/Dark Mode.
4. **Anti Thick Colored Left-Border Cards:** Dilarang memberi aksen garis tepi kiri berwarna yang lebih tebal (`border-l-2`/`border-l-4` berwarna) pada komponen kartu (`Card`, `DealCard`, `KpiCard`, list card) sebagai penanda prioritas atau status. Gunakan `Badge` semantik, hierarki tipografi, atau varian surface kartu ter-token.

## 6. Standar Information Architecture Navigasi (Menu vs Action vs Sub-View)

Setiap kali merancang sidebar, top nav, atau bottom nav aplikasi dari dokumen BA/PRD:
1. **Menu = Kata Benda/Objek, Bukan Kata Kerja/Aksi:** Dilarang menaruh aksi pembuat data (`Buat`, `Ajukan`, `Tambah`) atau aksi sesi (`Keluar`/`Logout`) sebagai item navigasi utama sejajar dengan halaman koleksi. Letakkan CTA utama di header/halaman koleksi, dan letakkan `Keluar` di dropdown menu akun (`UserFooter`).
2. **Dilarang Menu Hantu & Channel Eksternal:** Jangan menambahkan item navigasi untuk mekanisme yang tidak punya layar di PRD (mis. `Notifikasi` jika notifikasi hanya via email/push eksternal) semata-mata untuk memenuhi jumlah slot template.
3. **Child Route Butuh ID ≠ Menu Utama:** Layar detail (`:id`), wizard lanjutan, dan konfirmasi transaksional (OTP, revisi, tolak) wajib dipetakan sebagai sub-halaman (via breadcrumb) atau overlay (`Dialog`/`Sheet`/`Drawer`), bukan menu sidebar.
4. **Pisahkan Modul Khusus Role dengan Group Header:** Modul administratif khusus peran tertentu (mis. `Log Aktivitas` Admin) dipisah dalam grup navigasi tersendiri (mis. `ADMINISTRASI`) dan disembunyikan dari peran non-terkait.

## 7. Standar Arsitektur Komponen Design System (Figma)

Setiap kali membuat atau merefaktor komponen master Design System di Figma:
1. **Pola Icon Placement Mutually-Exclusive:** Untuk komponen yang mendukung icon opsional (`Button`, `Badge`, `Input`, `TabItem`, `MenuItem`), gunakan **satu property enum `icon`** (`none | leading | trailing | only` atau `none | dot | leading | trailing`) + **satu `iconName` (`INSTANCE_SWAP`)** dengan seluruh `Icon/*` di `preferredValues`. Dilarang memakai dua boolean (`showLeftIcon` + `showRightIcon`) agar state ilegal double-icon tidak mungkin terjadi.
2. **Optical Asymmetric Padding & Tipografi Seragam:** Pada `Button` dan `Badge` dengan icon, kurangi padding di sisi icon sebesar `2px` (setengah step token `space/*`, di-mirror untuk `trailing`) agar seimbang secara optik. Semua size `Button` (`xs | sm | default | lg`) wajib seragam di bobot **`Medium (500)`** ter-bind ke Text Style.
3. **Semantik Varian Tombol & Badge:** Gunakan `neutral` (token netral tinggi kontras, bukan `secondary` berwarna brand/hijau) untuk aksi sekunder non-brand, dan gunakan `destructive` **non-solid** (tinted surface + semantic border/text) agar tidak bertabrakan dengan CTA primer.
4. **Hygiene Property & Slot Wajib:** Setiap teks langsung di dalam komponen wajib ter-bind ke property `TEXT`; setiap icon langsung wajib `INSTANCE_SWAP`; setiap child instance non-slot wajib `isExposedInstance = true`; container fleksibel (`FloatingLeftRail`, `TopHeaderBar`, `Drawer`, `Dialog`, `Card`, `EmptyState`) wajib memakai native `SLOT` dengan nama unik per slot.
