# 🌸 Blooming Flowers Animation

Project ini adalah animasi web estetis yang menampilkan bunga-bunga yang mekar secara prosedural di malam hari. Project ini dibangun menggunakan **HTML**, **CSS**, dan sedikit **JavaScript** untuk manajemen *loading state*.

## 📂 Struktur File

Kode telah dipisahkan ke dalam tiga file utama untuk menjaga kebersihan dan struktur kode (Separation of Concerns):

- **`index.html`**: Struktur utama halaman (DOM).
- **`style.css`**: Berisi semua *styling*, variabel warna CSS (`:root`), dan *keyframes* animasi yang kompleks.
- **`script.js`**: Mengatur penghapusan class `not-loaded` pada `body` setelah halaman siap, untuk memicu animasi.

## 🚀 Cara Menjalankan

Kamu tidak perlu menginstall *dependencies* apapun (seperti Node.js atau Python). Project ini murni *static web*.

1. **Clone repository ini** (atau download zip):
   ```bash
   git clone [https://github.com/SanjayaPutra23/Flowers_animations.git]
   ```

   ```bash
   cd Flowers_animation
   ```
2. **Buka folder project**: Masuk ke direktori tempat kamu menyimpan file.
3. **Jalankan**: Cukup klik dua kali file index.html untuk membukanya di browser favorit kamu (Chrome, Firefox, Edge, dll).

## 🛠️ Kustomisasi

Jika kamu ingin mengubah warna latar belakang atau nuansa malam, kamu bisa mengedit variabel CSS di file `style.css` pada bagian `:root`:

```css
:root {
  --dark-color: #000; /* Ubah warna hex ini untuk mengganti warna langit malam */
}
```

## 📝 Catatan Teknis

- **Animation Performance**: Animasi ini menggunakan properti CSS transform dan opacity yang dioptimalkan agar ringan (GPU accelerated).

- **Responsive**: Animasi menggunakan unit vmin sehingga ukurannya akan menyesuaikan secara proporsional dengan ukuran jendela browser.