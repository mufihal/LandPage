# Panduan mengganti isi website KD Consultant Academic

Semua isi website ada di satu file, yaitu `index.html`. Untuk mengganti isinya, buka file itu, cari penanda `GANTI`, ubah tulisannya, simpan, lalu unggah ulang.

## Tampilan halaman

### Bagian: Beranda

Judul utama, tombol WhatsApp, menu, dan kode yang melayang di latar. Untuk mengubahnya, cari `GANTI: JUDUL UTAMA`.

![Tampilan bagian Beranda](gambar/01-beranda.jpg)

### Bagian: Cara kerja

Tiga kartu langkah konsultasi. Kartu ikut miring saat didekati kursor. Untuk mengubahnya, cari `GANTI: CARA KERJA`.

![Tampilan bagian Cara kerja](gambar/02-cara-kerja.jpg)

### Bagian: Layanan

Lima pilihan layanan. Penjelasannya berganti saat salah satu diklik. Untuk mengubahnya, cari `GANTI: LAYANAN`.

![Tampilan bagian Layanan](gambar/03-layanan.jpg)

### Bagian: Tentang, visi, dan misi

Penjelasan perusahaan di kiri, visi dan misi di kanan. Untuk mengubahnya, cari `GANTI: TENTANG`.

![Tampilan bagian Tentang, visi, dan misi](gambar/04-tentang.jpg)

### Bagian: Testimoni

Tiga testimoni. Foto, nama, dan ulasannya masih contoh. Untuk mengubahnya, cari `GANTI: TESTIMONI`.

![Tampilan bagian Testimoni](gambar/05-testimoni.jpg)

### Bagian: Kontak

Tombol WhatsApp, tombol Instagram, dan QR WhatsApp. Untuk mengubahnya, cari `GANTI: KONTAK`.

![Tampilan bagian Kontak](gambar/06-kontak.jpg)

### Tampilan di HP

Di HP, menu dibuka lewat tombol dua garis di kanan atas.

| Beranda | Menu terbuka |
| --- | --- |
| ![Beranda di HP](gambar/07-hp-beranda.jpg) | ![Menu di HP](gambar/08-hp-menu.jpg) |

## Persiapan

1. Ekstrak `website-kd.zip`. Folder `website-kd` berisi `index.html`, `README.md`, dan folder `gambar`.
2. Buat salinan bernama `index-cadangan.html`. Kalau ada yang rusak, Anda tinggal kembali ke salinan ini.
3. Pasang [Visual Studio Code](https://code.visualstudio.com/) (gratis). Notepad juga bisa, tetapi VS Code memberi warna pada kode sehingga kesalahan lebih mudah terlihat.
4. Buka `index.html` di VS Code. Klik dua kali file yang sama supaya terbuka juga di browser.

## Cara mengedit

1. Tekan **Ctrl+F**, lalu ketik nama penanda, misalnya `GANTI: JUDUL UTAMA`.
2. Ubah tulisannya saja. Tulisan yang boleh diubah berada di antara tanda `>` dan `<`.
3. Tekan **Ctrl+S**.
4. Kembali ke browser dan tekan **F5** untuk melihat hasilnya.

Contohnya, pada baris ini hanya kata `Visi` yang diubah:

```html
<h3>Visi</h3>
```

Aturan supaya halaman tidak rusak:

- Jangan menghapus tanda `<`, `>`, `"`, atau `/`.
- Setiap tag pembuka seperti `<p>` harus tetap punya penutup `</p>`.
- Untuk menampilkan tanda `<` sebagai tulisan, ketik `&lt;`. Untuk tanda `&`, ketik `&amp;`.
- Ubah satu bagian, simpan, lalu cek di browser sebelum lanjut ke bagian berikutnya.

## Daftar penanda

| Yang ingin diganti | Cari dengan Ctrl+F |
| --- | --- |
| Judul tab dan deskripsi di Google | `GANTI: JUDUL TAB` |
| Warna | `GANTI: WARNA` |
| Logo dan menu | `GANTI: LOGO DAN MENU` |
| Judul besar dan kalimat pembuka | `GANTI: JUDUL UTAMA` |
| Tiga kartu langkah | `GANTI: CARA KERJA` |
| Pilihan layanan | `GANTI: LAYANAN` |
| Tentang, visi, dan misi | `GANTI: TENTANG` |
| Testimoni | `GANTI: TESTIMONI` |
| WhatsApp, Instagram, dan QR | `GANTI: KONTAK` |
| Logo bawah dan tulisan hak cipta | `GANTI: BAGIAN BAWAH` |
| Kode yang melayang | `GANTI: KODE MELAYANG` |
| Jumlah kode melayang | `GANTI: JUMLAH KODE` |
| Kecepatan kode melayang | `GANTI: KECEPATAN KODE` |

## Mengganti isi tiap bagian

### Judul tab dan deskripsi Google

Cari `GANTI: JUDUL TAB`. Teks di dalam `<title>` tampil di tab browser. Teks `content` pada baris `name="description"` bisa dipakai Google sebagai ringkasan di hasil pencarian.

```html
<title>KD Consultant Academic</title>
<meta name="description" content="Tulis ringkasan layanan di sini." />
```

### Logo

1. Siapkan logo berformat PNG dengan latar transparan. Beri nama `logo.png` dan simpan satu folder dengan `index.html`.
2. Cari `GANTI: LOGO DAN MENU`. Di bawahnya ada `src="data:image/png;base64,..."` yang sangat panjang.
3. Ganti seluruh isi di antara tanda kutip `src` itu, sehingga menjadi seperti contoh di bawah.
4. Lakukan hal yang sama di `GANTI: BAGIAN BAWAH`, karena logo tampil di dua tempat.

```html
<img src="logo.png" alt="KD Academic Consultant" />
```

### Menu

Ubah tulisan di antara `>` dan `</a>`. Bagian `href="#tentang"` adalah tujuan menu, jadi jangan diubah.

```html
<a href="#tentang">Tentang</a>
```

### Judul utama

Cari `GANTI: JUDUL UTAMA`. Tag `<br />` memindahkan tulisan ke baris baru. Kata di dalam `class="pill"` adalah kata yang disorot biru.

```html
<h1>
  Buntu di skripsi IT?
  <br />
  Kita bahas sampai
  <span class="pill">paham</span>
</h1>
<p>Kalimat pembuka di bawah judul.</p>
```

Pakai kata sorotan yang pendek supaya judul tetap rapi di HP.

### Tiga kartu langkah

Cari `GANTI: CARA KERJA`. Tiap kartu ditandai `Langkah 1`, `Langkah 2`, dan `Langkah 3`.

| Kode | Isinya |
| --- | --- |
| `class="m"` | Gelembung chat putih di kiri |
| `class="m r"` | Gelembung chat biru di kanan |
| `class="code"` | Baris kode; `class="h"` adalah baris yang disorot |
| `class="note"` | Catatan biru di bawah kode |
| `class="ck"` | Baris dengan centang |
| `<p><b>...</b> ...</p>` | Keterangan kartu; bagian dalam `<b>` tampil tebal |

### Layanan

Cari `GANTI: LAYANAN`. Satu layanan adalah satu baris `<button>`. Isi `data-t` adalah penjelasan yang muncul saat layanan diklik.

```html
<button aria-pressed="false" data-t="Penjelasan layanan.">Nama layanan</button>
```

- **Menambah layanan:** salin satu baris `<button>` yang bernilai `aria-pressed="false"`, tempel di bawahnya, lalu ubah isinya.
- **Menghapus layanan:** hapus satu baris `<button>` sampai `</button>`.
- **Mengubah penjelasan layanan pertama:** ubah di dua tempat, yaitu `data-t` pada tombol pertama dan tulisan di dalam `<p aria-live="polite">`.

### Tentang, visi, dan misi

Cari `GANTI: TENTANG`. Judul ada di `<h2>`, penjelasan di `<p>`, dan visi di `<p>` setelah `<h3>Visi</h3>`. Satu poin misi adalah satu blok `<li>`. Untuk menambah poin, salin satu blok utuh:

```html
<li>
  <svg aria-hidden="true"><use href="#ikon-centang" /></svg>
  Tulis poin misi di sini.
</li>
```

### Testimoni

Foto, nama, dan ulasan yang ada sekarang adalah contoh. Biarkan label “Contoh” sampai semuanya diganti dengan testimoni asli yang sudah diizinkan pemiliknya.

1. Simpan foto di folder yang sama dengan `index.html`, misalnya `foto-1.jpg`. Pakai nama tanpa spasi. Foto otomatis dipotong agar pas, jadi letakkan wajah di tengah.
2. Cari `GANTI: TESTIMONI`, lalu temukan `Testimoni 1`.
3. Hapus gambar ilustrasinya, dari `<svg` sampai `</svg>`, dan hapus juga baris `<span class="ex">Contoh</span>`.
4. Isi hingga menjadi seperti ini:

```html
<figure class="t">
  <div class="ph">
    <img src="foto-1.jpg" alt="Foto Nama Mahasiswa" />
  </div>
  <blockquote>Tulis ulasan di sini.</blockquote>
  <figcaption>
    <b>Nama Mahasiswa</b>
    <span>Jurusan</span>
  </figcaption>
</figure>
```

5. Ulangi untuk testimoni 2 dan 3.
6. Setelah semuanya asli, hapus baris `<p>Foto, nama, dan ulasan di bawah ini masih contoh.</p>`.

Untuk menambah testimoni, salin satu blok `<figure>` sampai `</figure>`. Di layar desktop, tiap baris memuat tiga testimoni.

### WhatsApp

Link WhatsApp sekarang adalah `https://wa.link/9pty9y`, diambil dari QR di Instagram KD Consultant Academic. Link ini dipakai di dua tombol, jadi ganti sekaligus:

1. Tekan **Ctrl+H**.
2. Isi kolom atas dengan `https://wa.link/9pty9y` dan kolom bawah dengan link baru.
3. Klik **Replace All**.

Link juga bisa langsung memakai nomor, dengan awalan 62 sebagai pengganti angka 0 di depan:

```html
https://wa.me/6281234567890
```

Kalau link WhatsApp berubah, QR juga harus diganti. Buat QR baru dari link tersebut, simpan sebagai `qr.png`, lalu di `GANTI: KONTAK` ubah isi `src` pada gambar QR menjadi `src="qr.png"`. Uji dengan memindainya dari HP. QR hanya tampil di layar lebar, karena pengunjung HP cukup menekan tombolnya.

### Instagram

Cari `GANTI: KONTAK`. Ubah link di `href` dan nama akun di bawah ikonnya.

### Tulisan hak cipta

Cari `GANTI: BAGIAN BAWAH`, lalu ubah tahun atau nama pada baris yang diawali tanda ©.

## Mengganti tampilan dan efek

### Warna

Cari `GANTI: WARNA`. Ubah kode warna setelah tanda titik dua, dan biarkan nama serta titik komanya. Di VS Code, arahkan kursor ke kode warna untuk membuka pemilih warna.

| Nama | Dipakai untuk |
| --- | --- |
| `--blue` | Kata sorotan, gelembung chat, centang, dan kode melayang |
| `--sky`, `--mid` | Biru muda pada baris kode dan garis layanan |
| `--ink` | Tulisan utama dan tombol hitam |
| `--mute` | Tulisan abu |
| `--bg` | Latar halaman |
| `--line` | Garis tipis antarbagian |
| `--pill1`, `--pill2` | Latar kata yang disorot |
| `--box1`, `--box2` | Latar kotak kontak |

Kalau mengganti biru ke warna lain, ubah `--blue`, `--sky`, `--mid`, `--pill1`, `--pill2`, `--box1`, dan `--box2` bersama-sama supaya serasi. Bayangan dan cahaya di sekitar kursor tetap kebiruan.

### Kode yang melayang

Cari `GANTI: KODE MELAYANG`. Tiap baris adalah satu potongan kode:

```js
"*if* error:\n    debug()",
```

- Teks di antara dua tanda `*` berwarna biru.
- `\n` berarti pindah baris.
- Setiap baris diapit tanda kutip dan diakhiri koma.
- Kalau kodenya memuat tanda `"`, apit baris itu dengan `'`.
- Sisakan sedikitnya 5 potongan supaya pergantiannya tetap acak.

### Jumlah dan kecepatan kode

| Penanda | Nilai sekarang | Cara mengubah |
| --- | --- | --- |
| `GANTI: JUMLAH KODE` | `MAX = 3` | Isi 1, 2, atau 3. Angka di atas 3 membuat efeknya berhenti bekerja. |
| `GANTI: KECEPATAN KODE` | `rand(15, 22)` | Lama melintas dalam detik. Angka lebih besar berarti lebih pelan. |

### Menyembunyikan satu bagian

Tambahkan kata `hidden` pada bagian itu, lalu hapus baris menunya di `GANTI: LOGO DAN MENU`. Contoh untuk testimoni:

```html
<section id="testimoni" hidden>
```

Hapus kata `hidden` dan kembalikan baris menunya untuk menampilkannya lagi.

## Mengunggah website

Mengubah `index.html` di komputer tidak otomatis mengubah website yang sudah online. File itu harus diunggah ulang setiap kali ada perubahan.

### Hosting dengan cPanel

1. Masuk ke cPanel, buka **File Manager**, lalu folder `public_html`.
2. Unggah `index.html` beserta semua gambar yang dipakai, misalnya `logo.png` dan `foto-1.jpg`. `README.md`, `index-cadangan.html`, dan folder `gambar` hanya untuk panduan, jadi tidak perlu diunggah.
3. Kalau file lama sudah ada, pilih timpa atau *overwrite*.

### Netlify

Netlify bisa dipakai kalau Anda belum punya hosting ([panduan resminya](https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/)).

1. Buat akun atau masuk di [app.netlify.com](https://app.netlify.com/login).
2. Buat folder berisi `index.html` dan gambar yang dipakai saja. Buka [app.netlify.com/drop](https://app.netlify.com/drop), lalu tarik folder itu ke sana. Ukuran folder sebaiknya di bawah 50 MB.
3. Buka alamat berakhiran `netlify.app` yang diberikan.
4. Coba alamat itu dari HP tanpa masuk ke akun. Kalau diminta kata sandi atau tidak terbuka, ubah proyeknya menjadi publik di pengaturan Netlify.

Untuk memperbarui, buka dasbor proyek, cari **Production deploys**, lalu tarik folder terbaru ke sana.

### Website di Claude

[Halaman di Claude](https://claude.ai/artifact/PtJCqoEUJNwjRrmwheTGTy) terpisah dari file di komputer Anda. Untuk mengubahnya, kirim perubahan yang diinginkan di chat proyek.

## Cek sebelum disebarkan

- [ ] Tombol WhatsApp membuka nomor yang benar
- [ ] QR WhatsApp berhasil dipindai dari HP
- [ ] Tombol Instagram membuka akun yang benar
- [ ] Testimoni sudah asli, atau bagiannya disembunyikan
- [ ] Logo sudah memakai file asli
- [ ] Halaman sudah dibuka di HP dan komputer

## Mengatasi masalah

| Masalah | Penyebab yang mungkin | Solusi |
| --- | --- | --- |
| Perubahan tidak muncul | File belum disimpan, atau browser memakai versi lama | Tekan Ctrl+S, lalu Ctrl+F5 di browser |
| Gambar tidak tampil | Nama file berbeda atau gambar tidak ikut diunggah | Samakan nama, termasuk huruf besar dan kecil, dan simpan satu folder dengan `index.html` |
| Susunan halaman berantakan | Ada tag penutup yang terhapus | Tekan Ctrl+Z sampai normal, atau kembali ke file cadangan |
| Animasi tidak bergerak | Efek animasi dimatikan di perangkat | Klik **Jalankan animasi** di bagian bawah halaman |
| Semua animasi hilang setelah kode melayang diubah | Ada tanda kutip atau koma yang hilang di daftar kode melayang | Periksa daftar itu, atau kembali ke file cadangan |
