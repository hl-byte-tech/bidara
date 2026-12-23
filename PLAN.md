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

- **Sumber**: gambar pelan lantai pemilik rumah (disemak 23 Disember 2026)
- **Dimensi luaran**: `12,497 mm` (`41'`) lebar × `12,192 mm` (`40'`) panjang
  - **Lebar, kiri ke kanan**: `3658 [12']` + `1524 [5']` + `3048 [10']` + `1219 [4']` + `3048 [10']`
    - Pecahan kiri: `1219 [4']` + `914 [3']` + `1524 [5']`; Terrace 2: `2438 [8']`, dengan `914 [3']` ke dinding Kitchen
  - **Panjang, belakang ke depan**: `1219 [4']` + `3353 [11']` + `3048 [10']` + `3658 [12']` + `914 [3']`

> **Nota Koordinat (Pelan -> 3D)**:
> **Rumah sebenar ialah cermin kepada pelan**, disahkan dengan gambar rumah. Ukuran dan bukaan ikut pelan, kemudian diflip kiri-kanan.
> Berdiri di luar pintu utama menghadap ke dalam: **kanan** = `-X` (Living, Terrace 1, Master), **kiri** = `+X` (Kitchen, Bedroom 3 & 4), **belakang rumah** = `+Z`, **depan** = `-Z`.

---

## 3. Spesifikasi Ruang & Dimensi (Fasa 1: 100% Pelan Lantai)

Kiri/kanan dalam jadual ini ikut lukisan pelan; dalam model dan rumah sebenar ia terbalik. Ukuran bertanda * dikira daripada rantaian ukuran. Saiz pintu dan tingkap dianggarkan daripada lukisan.

| # | Ruang / Zon | Lebar × Panjang (mm) | Kaki | Kedudukan | Bukaan |
|---|---|---|---|---|---|
| 1 | **LIVING** | `3962* × 3658` | `13' × 12'` | Depan-kiri | Pintu berkembar berjeriji ke **TERRACE 1** (kiri), tingkap 3 panel (depan), terbuka ke **DINING** |
| 2 | **TERRACE 1** | `1219* × 2438` | `4' × 8'` | Luar kiri **LIVING** (`2'` dari kedua-dua hujung) | 2 tiang + tangga |
| 3 | **DINING** | `4267* × 3658` | `14' × 12'` | Depan-tengah | Pintu utama berkembar di tengah, tingkap kecil di kedua-dua belah |
| 4 | **TERRACE 2** | `2438 × 914` | `8' × 3'` | Luar depan **DINING** (`3'` dari kedua-dua hujung) | 2 tiang + tangga |
| 5 | **KITCHEN** | `3048 × 3658` | `10' × 12'` | Depan-kanan | Tingkap 2 panel (depan), laluan ke **DINING**; tingkap, pintu dan tangga tepi **ikut rumah sebenar, tiada dalam pelan** |
| 6 | **COURTYARD** | `3048 × 3048` | `10' × 10'` | Tengah-kiri | Terbuka ke langit, parapet kiri, pintu ke **FAMILY AREA**, 2 anak tangga turun |
| 7 | **FAMILY AREA** | `4267* × 3048` + laluan `1219` | `14' × 10'` + `4'` | Tengah | Terbuka ke **DINING**; pintu ke semua ruang belakang |
| 8 | **BEDROOM 4** | `3048 × 3048` | `10' × 10'` | Tengah-kanan | Pintu dari **FAMILY AREA**, tingkap 2 panel (kanan) |
| 9 | **MASTER BEDROOM** | `3658 × 3353` + ruang masuk `1524 × 1219` | `12' × 11'` | Belakang-kiri | Pintu dari laluan, tingkap 3 panel (kiri), tingkap 2 panel (depan) |
| 10 | **BATH 1** | `1524 × 2134` | `5' × 7'` | Belakang, sebelah Master | Pintu lipat, 1 tingkap kecil |
| 11 | **BEDROOM 2** | `3048 × 3353*` | `10' × 11'` | Belakang-tengah (menonjol `1219` / `4'`) | Pintu dari laluan, tingkap 2 panel (belakang) |
| 12 | **BATH 2** | `1219 × 2134` | `4' × 7'` | Belakang, antara Bedroom 2 & 3 | Pintu lipat, 1 tingkap kecil |
| 13 | **BEDROOM 3** | `3048 × 3353` | `10' × 11'` | Belakang-kanan | Pintu dari laluan, tingkap 2 panel (kanan) |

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
  - Watak **auditor bertudung** (ikut gambar rujukan pemilik) + kamera orbit orang ketiga daripada `hl-byte-tech/adaf-x` (lalai); tekan `V` untuk tukar ke First-Person.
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
- [x] Selaraskan arah, ukuran, label dan bukaan dengan pelan lantai (23 Disember 2026).
- [ ] Ukur kedalaman lantai courtyard. Model guna `300 mm` sebagai anggaran.
- [x] Flip model ikut rumah sebenar; pintu Terrace 1 ikut gambar (berkembar berjeriji).
- [ ] Isi jadual Bahagian 5 (siling, paras lantai, pintu, tingkap).

### Rujukan gambar rumah sebenar (23 Disember 2026)
- **Bumbung**: satu limas besar bersambung dengan limas kecil di Living, Master dan Bedroom 2; genting kelabu gelap, papan tepi putih. **Siap dibina** (kecerunan ~27°, cucur atap 600 mm; kedua-duanya anggaran daripada gambar).
- **Dinding**: putih; alur mendatar di Living, tepi Terrace 1 dan Master; bahagian lain licin. Jalur kemasan mendatar pada paras tapak.
- **Tiang**: beralur, kepala Ionic, gerbang melengkung, kornis bertingkat, lampu tanglung hitam.
- **Pintu & tingkap**: bingkai hitam, kaca gelap, bingkai luar putih; pintu keselamatan hitam dengan jeriji corak putih.
- **Lantai luar**: jubin kelabu gelap di teres dan tangga depan; jubin krim di tangga tepi.
- **Sekeliling**: batu kelikir gelap, apron simen ikut bentuk rumah, tebing tanah merah, kelapa sawit dan pokok getah.

**Perbezaan yang diabaikan buat masa ini (keputusan pemilik: ikut pelan yang diflip)**
- Bahagian dalam telah diubah: ada stor, dan Bedroom 4 dikecilkan.
- Pintu tepi berjeriji kira-kira 4.2 m dari bucu depan; dalam model ia kekal di Kitchen.
- Portico kira-kira 0.6–0.7 m lebih dekat ke Living; satu tingkap kecil sahaja di Dining; dinding depan Kitchen kosong.
- Tingkap tepi Bedroom 4 tirus; ada tingkap tirus tambahan di belakang sekitar Bath 1; bukaan Courtyard ke Family Area nampak lebih lebar.

### Peringkat 1 — Cahaya & warna (kesan terbesar, tanpa fail tambahan)
- [x] Betulkan pengurusan warna (sRGB → linear) dan guna *tone mapping* ACES supaya putih tidak terbakar.
- [x] Langit bergradien sebagai sumber cahaya persekitaran dan pantulan kaca/lantai.
- [x] Imbangkan matahari, bayang lembut, dan lampu siling hangat di setiap bilik.
- [x] Bayang sentuhan di sudut dinding-lantai, kaki rumah dan bawah cucur atap (bawah perabot menyusul di Peringkat 4).
- **Siap bila**: bucu dinding jelas di luar dan dalam; tiada kawasan putih kosong yang besar.

### Peringkat 2 — Bahan & kemasan
- [x] Lantai marmar putih segi empat sama di semua ruang dalam (termasuk bilik tidur dan dapur). Saiz muktamad **800 × 800 mm**, kira-kira 196 keping (125 m²), belum termasuk simpanan untuk pecah.
- [x] Bilik air *full tile*: lantai corak hitam putih 200 mm, dinding putih timbul 600 × 300 mm hingga siling.
- [x] Mozek corak kelabu 200 mm pada semua tangga, termasuk anak tangga courtyard.
- [x] Lantai courtyard guna mozek sama dengan tangga (bukan rumput).
- [x] Chandelier Dining, diameter 600 mm, di sebelah Kitchen; kipas Dining dianjak ke arah Living.
- [x] Lantai teres: marmar kelabu arang berkilat 600 × 600 mm (saiz anggaran daripada gambar portico, belum disahkan).
- [x] Bumbung limas bersambung, genting, perabung, papan tepi, sofit dan kornis portico.
- [x] Dinding dalam bersih; garis hiasan hanya pada dinding luar Living, sekitar teres dan Master (ikut gambar).
- [x] Mozek dinding dapur, warna cerah.
- [x] Kaca gelap, bingkai hitam nipis dengan panel atas tetap, daun tingkap terbuka, dan pintu keselamatan hitam berjeriji putih dengan pemegang (ikut gambar rumah).
- **Siap bila**: warna dan saiz jubin sepadan dengan gambar rumah sebenar.

### Peringkat 3 — Perincian binaan
- [x] Siling rata (kelihatan apabila mendongak; disorok apabila kamera di atas paras siling).
- [x] Plaster siling Living (lampu tersembunyi) dan Dining, 200 mm lebih rendah; ruang lain siling rata dengan lampu empat segi.
- [x] Skirting putih 100 mm di semua ruang dalam kecuali bilik air.
- [x] Pintu bilik kayu, pintu lipat bilik air, pintu gelangsar di Terrace 2 dan courtyard (2438 mm, sama dengan Terrace 1); semua terbuka sendiri.
- [x] Dinding luar courtyard 2438 mm (8 kaki) dari lantai courtyard, dengan enam baris batu angin 200 mm. Rumah sebenar: dinding rendah tanpa batu angin.
- [x] Gril tingkap hitam di bahagian dalam (corak cadangan; tiada gril dalam gambar rumah).
- [x] Lampu, 8 kipas siling berpusing, dan 10 set suis (cadangan, 1200 mm dari lantai).
- [x] Apron simen dan longkang ikut bentuk rumah (apron 700 mm, longkang 220 mm; anggaran daripada gambar).
- [x] 16 soket berkembar 13A dan lima paip hujan (kedudukan cadangan; tiada paip hujan dalam gambar rumah).
- [x] Aircond *back to back* (cadangan): Living 2.0 HP ke courtyard; Master 1.5 HP, Bedroom 2 dan Bedroom 3 1.0 HP ke belakang; Bedroom 4 1.0 HP ke tepi. Kuasa kuda ialah anggaran, perlu disahkan pemasang.

### Peringkat 4 — Kelengkapan & perabot
- [x] Meja dapur bentuk L dengan sinki; tandas duduk, shower, water heater, singki dan cermin di dua bilik air, susunan sama (kedudukan cadangan). Tandas Bath 2 jenis pendek, 570 mm.
- [x] Cermin bilik air memantulkan bilik dan auditor secara langsung.
- [x] Dapur: dapur gas, hud, kabinet atas dan bawah, peti sejuk, oven dan pantri. Meja dapur kini bentuk U.
- [x] Kabinet gaya IKEA di setiap ruang, putih dan oak cerah: kabinet TV, kabinet kasut, kabinet rendah dan rak buku Family, almari dan laci setiap bilik tidur, meja kerja Bedroom 3, kabinet bawah singki. Kedudukan cadangan yang dipersetujui pemilik; semak saiz dan stok sebelum membeli.
- [x] Sofa 2280 mm, meja makan 1400 × 800 mm dengan empat kerusi, katil King (Master), Queen (Bedroom 2 dan 3) dan Super Single (Bedroom 4).
- [x] Butang **Tunjuk / Sorok Perabot** (kabinet dan perabot sekali gus).
- [x] 10 langsir siling ke lantai di Living, Dining, pintu utama, Family dan semua bilik tidur; auditor boleh buka/tutup (kekunci F atau butang pada skrin).
- [x] Perabot turut ada perlanggaran, dan laluan ke setiap bilik kekal terbuka.

### Peringkat 5 — Persekitaran luar
- [ ] Rumput, jalan masuk, pagar, pokok ringkas; tanaman di courtyard.
- [ ] Pilihan waktu siang / petang / malam.

### Peringkat 6 — Prestasi & semakan akhir
- [ ] Sasaran: 30 fps ke atas pada telefon sederhana; muat turun bawah 10 MB.
- [ ] Gabung objek statik, mampatkan tekstur, tahap kualiti rendah untuk telefon.
- [ ] Bandingkan setiap ruang sebelah-menyebelah dengan gambar sebenar.

### Kekangan teknikal
- Kekal dengan Three.js r128; bahan baharu mesti melalui `applyCutaway()` supaya dinding masih terbuka di hadapan kamera.
- Auditor dibina daripada gambar rujukan pemilik (tanpa tanda nama, poket dan pen), tinggi 1.55 m; bahagian belakang dan sisi ialah tafsiran kerana gambar hanya menunjukkan depan.
- Peringkat 1 boleh kekal dalam satu fail. Tekstur gambar dan model perabot (Peringkat 2 dan 4) memerlukan folder `assets/`, dan ketika itu `index.html` perlu dibuka melalui laman web atau server, bukan klik dua kali.
- Guna aset berlesen CC0 sahaja; rekod sumbernya.

### Diperlukan daripada pemilik rumah
1. Tinggi siling, dan kedalaman lantai courtyard.
2. Gambar setiap bilik dari dua sudut bertentangan, waktu siang.
3. Gambar dekat lantai, pintu, tingkap serta gril (gambar luar empat sisi sudah diterima).
4. Pilihan perabot: ikut perabot sebenar, atau contoh umum.

**Urutan cadangan**: Peringkat 1 boleh dimulakan segera kerana tidak bergantung pada ukuran atau gambar. Peringkat 0 berjalan serentak sebaik ukuran diterima, dan mesti siap sebelum Peringkat 2.
