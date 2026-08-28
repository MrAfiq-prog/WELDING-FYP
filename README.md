# Arkib Kimpalan — Hub Digital Projek Akhir

Arkib digital untuk menyimpan, memapar dan mengurus **slide pembentangan** serta **laporan projek akhir** setiap kumpulan pelajar Jabatan Kimpalan, batch demi batch.

Pelatih boleh **melihat dan membaca sahaja** (tiada salinan, muat turun atau cetakan). Admin jabatan mempunyai **CRUD penuh** dan memuat naik semua dokumen.

![Paparan utama](docs/screenshot-utama.png)

---

## Ciri-ciri

### Paparan utama
- Carousel mendatar dengan **motion scrolling automatik kiri ke kanan**
- Kad hanya memaparkan **gambar projek + nama projek** (pill batch & kumpulan)
- Navigasi: anak panah, drag/swipe, kekunci `←` `→`, tatal roda mendatar, dot indicator
- Tab batch (Semua Batch / setiap sesi) dan carian projek, kumpulan atau nama pelatih

### Butiran projek
- Gambar hero, sinopsis, proses kimpalan, bahan utama, gred dan markah
- Ahli kumpulan, penyelia, sesi penilaian, ID rekod
- Dua dokumen arkib: **Slide Pembentangan** dan **Laporan Projek Akhir**

### Mod pelatih (baca sahaja)
- Pembaca dokumen dalaman dengan tera air `ARKIB KIMPALAN · BACA SAHAJA`
- Klik kanan, salin/potong, seret gambar dan cetakan dilumpuhkan
- Pintasan `Ctrl/Cmd + C / X / S / P / U` dihalang
- Tiada butang muat turun

### Mod admin (CRUD penuh)
- Tambah, sunting dan hapus rekod projek
- Muat naik gambar projek, slide (PDF) dan laporan (PDF)
- PDF dipaparkan tanpa toolbar muat turun

---

## Cara guna

### Buka secara setempat
Klik dua kali `index.html`, atau jalankan pelayan setempat:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

### Log masuk admin (demo)

| Medan | Nilai |
| --- | --- |
| Nama pengguna | `admin` |
| Kata laluan | `kimpalan2026` |

Tukar nilai ini di dalam `index.html` pada objek `ADMIN`:

```js
const ADMIN = { user: "admin", pass: "kimpalan2026" };
```

---

## Hos di GitHub Pages

1. Muat naik repo ini ke GitHub.
2. Pergi ke **Settings → Pages**.
3. **Source**: `Deploy from a branch`, **Branch**: `main` / `root`.
4. Simpan. Laman akan terbit di `https://<username>.github.io/arkib-kimpalan/`.

---

## Struktur fail

```
arkib-kimpalan/
├── index.html      # keseluruhan aplikasi (HTML + CSS + JS, satu fail)
├── README.md
├── LICENSE
├── .gitignore
└── docs/           # tangkapan skrin untuk laporan FYP
```

---

## Teknologi

- HTML5, CSS3 (Flexbox, custom properties, animasi CSS)
- JavaScript vanilla (tiada framework, tiada dependency)
- `localStorage` sebagai storan data demo
- Gambar projek dan tekstur latar dibenamkan sebagai Base64 — tiada permintaan luaran

---

## Nota untuk pelaksanaan sebenar

Versi ini ialah **prototaip front-end** untuk tujuan pembentangan dan penilaian projek akhir. Untuk kegunaan rasmi jabatan, disyorkan penambahbaikan berikut:

1. **Backend + pangkalan data** (contoh PHP + MySQL, Node.js + PostgreSQL, atau Supabase) menggantikan `localStorage`.
2. **Pengesahan pengguna sebenar** dengan kata laluan yang dicincang (hashed) dan sesi di sebelah pelayan.
3. **Storan fail terlindung** — PDF dipapar melalui viewer sebelah pelayan supaya URL fail asal tidak boleh dicapai terus.
4. **Log capaian** untuk merekod siapa membuka dokumen dan bila.
5. Sandaran berkala arkib dokumen.

> Perlindungan baca sahaja di sebelah klien menghalang tindakan biasa pengguna, tetapi bukan pengganti kawalan akses di sebelah pelayan.

---

## Lesen

MIT — lihat fail [LICENSE](LICENSE).
