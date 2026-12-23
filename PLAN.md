# Pelan Pembangunan Bidara 3D Walkthrough (`PLAN.md`)

Dokumen ini menjadi rujukan utama untuk membina model 3D rumah yang boleh dilalui (**walkthrough**) dalam [index.html](file:///c:/Users/CBF-USER2/Desktop/CLAUDE/BIDARA/index.html).

---

## 1. Matlamat & Strategi 2 Fasa

1. **Fasa 1 — Versi *Plain* (100% Ikut Pelan Lantai)**
   - Membina struktur asas 3D secara *plain* (dinding kelabu/putih bersih, lantai neutral, bukaan pintu & tingkap yang tepat, tanpa perabot berat atau dekorasi berlebihan).
   - Fokus utama: **geometri, ukuran (mm / kaki), kedudukan ruang, bukaan pintu, tingkap, teres, dan *courtyard* mesti 100% sepadan dengan pelan lantai asal**.
   - Mod walkthrough (First-Person + Top-Down / Orbit) mesti berfungsi lancar untuk menyemak laluan dan skala setiap bilik.

2. **Fasa 2 — Penyesuaian Rumah Betul (100% Ikut Realiti)**
   - Selepas Fasa 1 disahkan 100% tepat mengikut pelan lantai, setiap perbezaan fizikal di rumah sebenar akan dilaraskan satu per satu (contoh: tinggi siling sebenar, ketebalan dinding, paras lantai/step, jenis pintu/tingkap, kabinet dapur, kelengkapan bilik air, kemasan lantai/cat, dan pencahayaan).

---

## 2. Rujukan Pelan Lantai Asal

- **Tajuk Pelan**: `PELAN LANTAI / FLOOR PLAN (VERTICALLY FLIPPED)`
- **Skala**: `1:100`
- **Keluasan Keseluruhan**: `~12.5m x 12.2m` (anggaran `1,640 SQ FT`)
- **Dimensi Luaran Utama**:
  - **Lebar keseluruhan (kiri ke kanan)**: `12,497 mm` (`41'-0"`)
    - Pecahan paksi bawah: `3658 [12'-0"]` + `1524 [5'-0"]` + `3048 [10'-0"]` + `1219 [4'-0"]` + `3048 [10'-0"]` = `12,497 mm`
  - **Panjang keseluruhan (atas ke bawah)**: `12,182 mm` (`40'-0"`)

> **Nota Koordinat (Top-Down 2D -> 3D)**:
> Anggap sudut **atas-kiri** pelan sebagai rujukan arah Utara/Atas (`-Z`), **bawah** sebagai Selatan/Bawah (`+Z`), **kiri** sebagai Barat (`-X`), dan **kanan** sebagai Timur (`+X`).

---

## 3. Spesifikasi Ruang & Dimensi (Fasa 1: 100% Pelan Lantai)

| # | Ruang / Zon | Dimensi (mm) | Dimensi (kaki) | Kedudukan Relatif | Bukaan / Pintu / Tingkap (mengikut pelan) |
|---|---|---|---|---|---|
| 1 | **LIVING** | `3658 x 3658` | `12'-0" x 12'-0"` | Atas-kiri (dalaman) | Buka terus ke **TERRACE 1** (kiri), 2 set tingkap (atas), terbuka ke **DINING** (kanan), dinding penuh ke **COURTYARD** (bawah) |
| 2 | **TERRACE 1** | `~1829 x 2438` | `6'-0" x 8'-0"` | Luar sebelah kiri **LIVING** (jarak `2'` atas & bawah) | Portico tiang persegi klasik + gerbang melengkung + tangga |
| 3 | **DINING** | `3658 x 3658` | `12'-0" x 12'-0"` | Atas-tengah | Pintu berkembar ke **TERRACE 2** + tingkap menegak 1-panel di kiri portico |
| 4 | **TERRACE 2** | `3659 x 914` | `12'-0" x 3'-0"` | Luar sebelah atas **DINING** | Portico tiang persegi klasik + gerbang melengkung + tangga |
| 5 | **KITCHEN** | `3048 x 2438` | `10'-0" x 8'-0"` | Atas-kanan | Tingkap di dinding atas (kawasan sinki), laluan pintu/bukaan di dinding kiri-bawah ke **DINING / FAMILY AREA** |
| 6 | **COURTYARD** | `3048 x 3048` *(label pelan: 1924 x 3048)* | `10'-0" x 10'-0"` | Tengah-kiri (bawah Living) | Terbuka ke langit, dinding rendah di kiri, dinding penuh ke **MASTER BEDROOM** (bawah), pintu di dinding kanan ke **FAMILY AREA** |
| 7 | **FAMILY AREA** | `3048 x 3048` | `10'-0" x 10'-0"` | Tengah rumah (hab laluan) | Terbuka ke **DINING** (atas); akses pintu ke **COURTYARD**, **MASTER BEDROOM**, **BATH 1** (melalui Master/laluan), **BEDROOM 2**, **BATH 2**, **BEDROOM 3**, dan **BEDROOM 4** |
| 8 | **BEDROOM 4** | `3048 x 3048` | `10'-0" x 10'-0"` | Tengah-kanan (bawah Kitchen) | Pintu di dinding kiri-atas dari **FAMILY AREA**, tingkap di dinding kanan |
| 9 | **MASTER BEDROOM** | `3658 x 3353` (+ ruang masuk `4' × 5'` hadapan Bath 1) | `12'-0" x 11'-0"` | Bawah-kiri | Pintu masuk di dinding kanan sejajar Courtyard & Bath 1 (`X = -1.0665`) menghadap **FAMILY AREA**; ruang hadapan Bath 1 terbuka di dalam Master Suite |
| 10 | **BATH 1** | `1524 x 2134` | `5'-0" x 7'-0"` | Bawah (antara Master & Bedroom 2) | Pintu lipat (*bi-fold*) di dinding hadapan sejajar Bedroom 2 & Bath 2, 1 tingkap kecil di dinding belakang |
| 11 | **BEDROOM 2** | `3048 x 3048` | `10'-0" x 10'-0"` | Bawah-tengah (menonjol `3'` / `914 mm` ke belakang) | Dinding hadapan sejajar dengan Bath 1 & Bath 2 (`4'` dari garisan Courtyard), tingkap 3-panel di dinding belakang |
| 12 | **BATH 2** | `1219 x 2134` | `4'-0" x 7'-0"` | Bawah (antara Bedroom 2 & Bedroom 3) | Pintu lipat (*bi-fold*) di dinding hadapan sejajar Bedroom 2 & Bath 1, 1 tingkap kecil di dinding belakang |
| 13 | **BEDROOM 3** | `3048 x 3353` | `10'-0" x 11'-0"` | Bawah-kanan (bawah Bedroom 4) | Pintu di atas-kiri dari **FAMILY AREA**, tingkap 3-panel di dinding kanan |

---

## 4. Checklist Pelaksanaan Fasa 1 (*Plain Walkthrough*)

- [ ] **Grid & Skala 1:1**: Gunakan unit meter tepat dalam Three.js (`1 unit = 1 meter`, contoh: `3658 mm = 3.658 m`).
- [ ] **Garis Panduan Dinding (*Plain*)**:
  - Warna dinding neutral/putih-kelabu matte, tanpa tekstur berat.
  - Ketebalan dinding piawai sementara: `150 mm` (`0.15 m`) dinding luar, `115 mm` (`0.115 m`) dinding dalaman.
  - Tinggi siling/dinding sementara: `3000 mm` (`3.0 m`), siling terbuka atau lutsinar dari atas untuk mod *Orbit/Plan*.
- [ ] **Lantai & Garisan Sempadan**:
  - Tapak lantai mengikut bentuk sebenar bangunan termasuk unjuran **BEDROOM 2**, **TERRACE 1**, **TERRACE 2**, dan apron sekeliling.
  - Label teks ringkas di lantai bagi setiap bilik (padan dengan pelan lantai) untuk semakan visual pantas.
- [ ] **Bukaan Pintu & Tingkap**:
  - Semua bukaan dinding (*cutout*) dan daun pintu diletakkan mengikut arah bukaan pada pelan lantai.
  - Tingkap sebagai bukaan bingkai ringkas (*plain frame* + kaca lutsinar).
- [ ] **Kawalan Walkthrough**:
  - Mod **First-Person (WASD / Arrow / Touch Joystick)** dengan ketinggian mata `1.6 m` dan *wall collision* supaya tidak tembus dinding.
  - Watak **auditor bertudung** + kamera orbit orang ketiga daripada `hl-byte-tech/adaf-x` (lalai); tekan `V` untuk tukar ke First-Person.
  - Mod **Top-Down / Orbit** untuk membandingkan susun atur 3D secara terus dengan imej pelan lantai.

---

## 5. Log Penyesuaian Fasa 2 (Ikut Rumah Betul)

Bahagian ini akan dikemas kini selepas Fasa 1 siap dan disemak berbanding keadaan rumah sebenar:

| Aspek | Nilai Pelan Lantai (Fasa 1) | Keadaan Rumah Betul (Fasa 2) | Status |
|---|---|---|---|
| Ketinggian siling ruang utama & bilik | `3.0 m` (andaian) | *Belum diisi* | Pending |
| Ketebalan dinding & tiang sebenar | `0.15 m` / `0.115 m` | *Belum diisi* | Pending |
| Perbezaan paras lantai (*drop* bilik air, teres, courtyard) | Rata | *Belum diisi* | Pending |
| Posisi & saiz sebenar pintu / tingkap / gril | Mengikut pelan `1:100` | *Belum diisi* | Pending |
| Courtyard (terbuka ke langit / berbumbung / berpagar) | Mengikut pelan | *Belum diisi* | Pending |
| Kemasan lantai, warna cat & kelengkapan kekal (kabinet, tandas) | *Plain* | *Belum diisi* | Pending |

---

## 6. Pelan Realistik (Cadangan, 23 Disember 2026)

**Matlamat**: rumah kelihatan seperti rumah sebenar semasa auditor berjalan di dalamnya, tanpa mengubah susun atur dan masih lancar pada telefon.

**Keadaan sekarang**: dinding putih terlebih cahaya sehingga bucu hilang; siling, lantai dan dinding satu warna rata; tiada lampu dalaman, perabot atau persekitaran luar.

### Peringkat 0 — Betulkan ukuran dahulu
Kemasan yang dibuat atas ukuran salah perlu dibuat semula. Percanggahan yang ditemui:

| Ruang | Label dalam model | Jadual Bahagian 3 | Geometri model sebenar |
|---|---|---|---|
| Dining (lebar) | 3658 | 3658 | 4267 |
| Family Area (lebar) | 3048 | 3048 | 4267 |
| Kitchen (panjang) | 3658 | 2438 | 3658 |
| Panjang keseluruhan | 12192 | 12182 | 11887 (Terrace 2 ke belakang Bedroom 2) |

- [ ] Sahkan ukuran sebenar, kemudian selaraskan geometri, label dan jadual.
- [ ] Isi jadual Bahagian 5 (siling, paras lantai, pintu, tingkap).

### Peringkat 1 — Cahaya & warna (kesan terbesar, tanpa fail tambahan)
- [ ] Betulkan pengurusan warna (sRGB → linear) dan guna *tone mapping* ACES supaya putih tidak terbakar.
- [ ] Langit bergradien sebagai sumber cahaya persekitaran dan pantulan kaca/lantai.
- [ ] Imbangkan matahari, bayang lembut, dan lampu siling hangat di setiap bilik.
- [ ] Bayang sentuhan di sudut dinding-lantai dan bawah perabot.
- **Siap bila**: bucu dinding jelas di luar dan dalam; tiada kawasan putih kosong yang besar.

### Peringkat 2 — Bahan & kemasan
- [ ] Lantai: jubin ruang utama, jubin anti-licin bilik air, kemasan bilik tidur, simen kaki lima, rumput courtyard.
- [ ] Dinding cat bertekstur halus; jubin dinding bilik air dan dapur.
- [ ] Bumbung genting, kaca, bingkai logam dan pintu keselamatan ikut gambar rumah.
- **Siap bila**: warna dan saiz jubin sepadan dengan gambar rumah sebenar.

### Peringkat 3 — Perincian binaan
- [ ] Siling sebenar, kornis dan skirting (siling disorok dalam pandangan auditor, seperti bumbung sekarang).
- [ ] Daun pintu bilik yang terbuka sendiri, tombol, ambang; gril tingkap.
- [ ] Suis, soket, lampu, kipas siling; longkang dan paip hujan.

### Peringkat 4 — Kelengkapan & perabot
- [ ] Tetap: kabinet dapur, sinki, dapur masak, tandas, singki, pancuran.
- [ ] Boleh alih: sofa, meja makan, katil, almari, langsir. Butang **Tunjuk / Sorok Perabot**.
- [ ] Perabot turut ada perlanggaran, dan laluan ke setiap bilik kekal terbuka.

### Peringkat 5 — Persekitaran luar
- [ ] Rumput, jalan masuk, pagar, pokok ringkas; tanaman di courtyard.
- [ ] Pilihan waktu siang / petang / malam.

### Peringkat 6 — Prestasi & semakan akhir
- [ ] Sasaran: 30 fps ke atas pada telefon sederhana; muat turun bawah 10 MB.
- [ ] Gabung objek statik, mampatkan tekstur, tahap kualiti rendah untuk telefon.
- [ ] Bandingkan setiap ruang sebelah-menyebelah dengan gambar sebenar.

### Kekangan teknikal
- Kekal dengan Three.js r128; bahan baharu mesti melalui `applyCutaway()` supaya dinding masih terbuka di hadapan kamera.
- Auditor kekal gaya *low-poly* asal adaf-x; hanya rumah yang dijadikan realistik.
- Peringkat 1 boleh kekal dalam satu fail. Tekstur gambar dan model perabot (Peringkat 2 dan 4) memerlukan folder `assets/`, dan ketika itu `index.html` perlu dibuka melalui laman web atau server, bukan klik dua kali.
- Guna aset berlesen CC0 sahaja; rekod sumbernya.

### Diperlukan daripada pemilik rumah
1. Ukuran sebenar bagi empat baris dalam jadual Peringkat 0, dan tinggi siling.
2. Gambar setiap bilik dari dua sudut bertentangan, waktu siang.
3. Gambar luar empat sisi, dan gambar dekat lantai, pintu, tingkap serta gril.
4. Pilihan perabot: ikut perabot sebenar, atau contoh umum.

**Urutan cadangan**: Peringkat 1 boleh dimulakan segera kerana tidak bergantung pada ukuran atau gambar. Peringkat 0 berjalan serentak sebaik ukuran diterima, dan mesti siap sebelum Peringkat 2.
