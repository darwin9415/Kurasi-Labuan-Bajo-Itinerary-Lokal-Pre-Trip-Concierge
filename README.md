# Kurasi Labuan Bajo | Itinerary Lokal & Pre-Trip Concierge

Landing page statis berbahasa Indonesia untuk layanan kurasi pre-trip dan local concierge independen di Labuan Bajo. Dibuat dengan satu halaman HTML, Tailwind CSS melalui CDN, CSS khusus, JavaScript ringan, foto lokal, dan contoh itinerary PDF.

## Isi repository

```text
.
├── index.html                              # Halaman utama
├── README.md                               # Petunjuk penggunaan dan publikasi
├── ASSETS.md                               # Sumber foto dan keterangan aset
├── .nojekyll                               # Agar GitHub Pages menyajikan aset apa adanya
└── assets/
    ├── favicon.svg
    ├── labuan-bajo-harbor.webp
    ├── padar-island.webp
    └── contoh-itinerary-labuan-bajo.pdf
```

## Sudah diatur

- **Judul situs:** “Kurasi Labuan Bajo | Itinerary Lokal & Pre-Trip Concierge”.
- **Nomor WhatsApp tujuan:** +62 853-3759-1753. Di kode nomor ditulis sebagai `6285337591753` tanpa spasi atau tanda `+` agar sesuai format `wa.me`.
- **Contoh itinerary PDF:** sudah dibuat dan ditautkan secara lokal di folder `assets/`. PDF ditandai sebagai ilustrasi; tidak menjanjikan jadwal, vendor, kondisi cuaca, atau ketersediaan aktivitas.
- **Tarif jasa:** Rp150.000 untuk “Review & Rapikan Itinerary” dan Rp250.000 untuk “Pre-Trip Kurasi + Concierge WA”. Halaman menyatakan tarif ini sama untuk pelanggan domestik dari seluruh Indonesia dan tidak dibedakan menurut kota asal. Ini adalah tarif layanan Anda, bukan klaim tentang harga standar industri.

## Yang perlu Anda periksa sebelum diluncurkan

1. **Uji nomor WhatsApp** dari ponsel dan desktop, pastikan akun penerima benar, pesan terisi rapi, dan bisnis siap menerima pertanyaan.
2. **Pastikan harga dan aturan pembayaran** (DP 50%, pelunasan setelah draf awal) benar-benar sesuai dengan operasional Anda.
3. **Pastikan batas kapasitas dan cakupan layanan** (maksimal 3 grup/minggu, durasi Concierge WA, waktu respons, revisi yang termasuk) memang dapat Anda penuhi. Tambahkan batas waktu layanan yang jelas bila perlu.
4. **Periksa PDF contoh** agar sesuai dengan kondisi dan cara kerja Anda. Ganti dengan versi final atau hapus tautannya jika ilustrasi ini belum cocok untuk dipublikasikan.
5. **Informasi tambahan (opsional):** tambahkan domain, email/Instagram bisnis, profil tim lokal, serta ulasan asli hanya jika sudah tersedia dan dapat diverifikasi serta digunakan dengan izin. Jangan menambahkan testimoni atau klaim peringkat yang belum nyata.
6. **SEO berbasis domain (opsional):** setelah memiliki domain, tambahkan `og:url`, `og:image` absolut, dan canonical URL di `<head>` agar tautan yang dibagikan tampil lebih lengkap.

Sumber dan kredit foto tercatat di [`ASSETS.md`](ASSETS.md). Tailwind CSS dan font DM Sans/DM Serif dimuat dari CDN, sehingga koneksi internet diperlukan untuk tampilan desain penuh; foto dan PDF contoh sudah dibundel secara lokal.

## Jalankan untuk pratinjau

Cara paling sederhana adalah membuka `index.html` langsung di browser. Atau jalankan server lokal dari folder repository:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Unggah ke GitHub dan aktifkan GitHub Pages

1. Unduh dan ekstrak ZIP repository ini di komputer Anda.
2. Buat repository baru di GitHub. Jika ingin memakai URL `https://USERNAME.github.io`, namai repository `USERNAME.github.io`; jika tidak, Anda dapat memakai nama repository biasa.
3. Unggah **isi folder** hasil ekstrak ke root repository—pastikan `index.html` berada di root, bukan tersimpan satu tingkat lebih dalam. Alternatifnya, gunakan GitHub Desktop atau Git.
4. Di GitHub, buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/(root)`, lalu tekan **Save**.
5. Tunggu publikasi selesai dan buka URL Pages yang ditampilkan GitHub.

Halaman ini tidak memiliki backend, tidak menyimpan data form, tidak menerima pembayaran, dan tidak mengirim pesan otomatis. Data form dirangkai menjadi draf WhatsApp pada perangkat pengunjung; pengunjung tetap memeriksa dan mengirim pesannya sendiri.

## Batas peran layanan yang harus dipertahankan

Konten halaman menjelaskan bahwa layanan ini **bukan biro perjalanan atau operator tur**. Layanan hanya membantu kurasi itinerary dan koordinasi informasi/kontak vendor darat. Tiket, kapal, pemesanan, pembayaran, keselamatan aktivitas, ketersediaan vendor, perubahan cuaca, dan kebijakan refund berada pada pihak terkait. Contoh itinerary adalah ilustrasi, bukan jadwal atau janji operasional.
