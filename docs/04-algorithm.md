# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Timer per unit

**Input:** `kodeUnit` (teks), `kodePaket` (teks), `waktuSekarang` (tanggal-jam), tabel `UNIT`, tabel `PAKET`, tabel `SESI`.
**Output:** sesi baru (`noSesi`, `waktuMulai`, `status` = `berjalan`), atau pesan galat. Lama main yang tampil di layar selalu dihitung dari `waktuMulai`, bukan dari hitungan yang jalan sendiri.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca kodeUnit, kodePaket, waktuSekarang"]
    I --> D1{"kodeUnit ada di UNIT?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Unit tidak dikenal"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"status unit = dipakai?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Unit sedang dipakai"]
    E2 --> X
    D2 -- "Tidak" --> P["paket ← PILIH_PAKET(kodePaket, waktuSekarang, PAKET)"]
    P --> D3{"paket berupa galat?"}
    D3 -- "Ya" --> E3["Tampilkan galat dari PILIH_PAKET"]
    E3 --> X
    D3 -- "Tidak" --> B["Buat sesi: noSesi ← nomor terbesar + 1, waktuMulai ← waktuSekarang, status ← berjalan"]
    B --> U["status unit ← dipakai"]
    U --> O["Tampilkan timer unit: lama main ← waktuSekarang - waktuMulai"]
    O --> X
```

**Pseudocode**

```text
MULAI_TIMER(kodeUnit, kodePaket, waktuSekarang, UNIT, PAKET, SESI)
  JIKA kodeUnit tidak ada di UNIT MAKA
    KEMBALIKAN galat "Unit tidak dikenal"
  JIKA UNIT[kodeUnit].status = "dipakai" MAKA
    KEMBALIKAN galat "Unit sedang dipakai"
  paket ← PILIH_PAKET(kodePaket, waktuSekarang, PAKET)
  JIKA paket adalah galat MAKA
    KEMBALIKAN paket
  sesi.noSesi ← "S-" + (NOMOR_TERBESAR(SESI) + 1) ditulis 4 digit
  sesi.kodeUnit ← kodeUnit
  sesi.kodePaket ← kodePaket
  sesi.waktuMulai ← waktuSekarang
  sesi.waktuSelesai ← kosong
  sesi.totalBayar ← kosong
  sesi.status ← "berjalan"
  tambahkan sesi ke SESI
  UNIT[kodeUnit].status ← "dipakai"
  KEMBALIKAN sesi

LAMA_MAIN(sesi, waktuSekarang)
  KEMBALIKAN SELISIH_MENIT(sesi.waktuMulai, waktuSekarang)
```

`NOMOR_TERBESAR(SESI)` adalah angka terbesar pada `noSesi` di `SESI`, atau 0 kalau `SESI` kosong. Nomor tidak diambil dari jumlah sesi, supaya tidak ada dua sesi bernomor sama.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | Buka sesi di unit yang statusnya `dipakai` | Galat "Unit sedang dipakai"; sesi tidak dibuat | FW1: satu unit satu timer |
| K2 | `kodeUnit` tidak ada di `UNIT` | Galat "Unit tidak dikenal" | FW1 |
| K3 | Halaman dimuat ulang atau browser ditutup saat timer berjalan | Timer lanjut dengan lama main yang benar, karena dihitung dari `waktuMulai` yang tersimpan | FW1 |

### FW2 · Hitung tarif otomatis

**Input:** `noSesi` (teks), `waktuSelesai` (tanggal-jam), tabel `SESI`, tabel `UNIT`, tabel `PAKET` (`durasiMenit`, `harga`), tabel `ATURAN_TARIF` (`jamMulai`, `jamSelesai`, `tarifPerJam`).
**Output:** `totalBayar` (angka, rupiah) dan sesi berstatus `selesai`, atau pesan galat. Per jam: dihitung per blok 15 menit dibulatkan ke atas, minimal 1 blok. Paket tetap: harga paket, ditambah blok kelebihan jika lama main melewati `durasiMenit`. Tarif setiap blok ditentukan dari jam mulai blok itu: blok yang mulai di dalam jendela `ATURAN_TARIF` (happy hour) memakai `tarifPerJam` aturan itu.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca noSesi dan waktuSelesai"]
    I --> D0{"Sesi ada dan statusnya berjalan?"}
    D0 -- "Tidak" --> E0["Tampilkan galat: Sesi tidak ditemukan atau sudah selesai"]
    E0 --> X(["Selesai"])
    D0 -- "Ya" --> D1{"waktuSelesai sebelum waktuMulai?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Waktu selesai sebelum waktu mulai"]
    E1 --> X
    D1 -- "Tidak" --> D1b{"kodePaket ada di PAKET?"}
    D1b -- "Tidak" --> E1b["Tampilkan galat: Paket tidak dikenal"]
    E1b --> X
    D1b -- "Ya" --> H["lama ← SELISIH_MENIT(waktuMulai, waktuSelesai)"]
    H --> D2{"paket per jam (durasiMenit = 0)?"}
    D2 -- "Ya" --> T1["totalBayar ← 0; awal ← 0; jumlahBlok ← MAKS(1, PEMBULATAN_ATAS(lama / 15))"]
    D2 -- "Tidak" --> T2["totalBayar ← harga paket; awal ← durasiMenit"]
    T2 --> D3{"lama ≤ durasiMenit?"}
    D3 -- "Ya" --> T3["jumlahBlok ← 0"]
    D3 -- "Tidak" --> T4["jumlahBlok ← PEMBULATAN_ATAS((lama - durasiMenit) / 15)"]
    T1 --> L0["i ← 0"]
    T3 --> L0
    T4 --> L0
    L0 --> D4{"i kurang dari jumlahBlok?"}
    D4 -- "Ya" --> L1["waktuBlok ← waktuMulai + (awal + i × 15) menit; totalBayar ← totalBayar + TARIF_BLOK(waktuBlok); i ← i + 1"]
    L1 --> D4
    D4 -- "Tidak" --> O["Simpan waktuSelesai, totalBayar, status sesi ← selesai; status unit ← kosong"]
    O --> P["Tampilkan totalBayar"]
    P --> X
```

Flowchart `TARIF_BLOK` (bonus happy hour):

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca waktuBlok; tarifPerJam ← harga paket REG"]
    I --> D1{"Ada aturan yang jendela jamnya memuat waktuBlok?"}
    D1 -- "Ya" --> A1["tarifPerJam ← tarifPerJam dari aturan pertama yang cocok"]
    D1 -- "Tidak" --> A2["tarifPerJam tetap"]
    A1 --> O["Kembalikan tarifPerJam × 15 / 60"]
    A2 --> O
    O --> X(["Selesai"])
```

**Pseudocode**

```text
HITUNG_TARIF(sesi, waktuSelesai, PAKET, ATURAN_TARIF)
  JIKA waktuSelesai < sesi.waktuMulai MAKA
    KEMBALIKAN galat "Waktu selesai sebelum waktu mulai"
  JIKA sesi.kodePaket tidak ada di PAKET MAKA
    KEMBALIKAN galat "Paket tidak dikenal: " + sesi.kodePaket
  paket ← PAKET[sesi.kodePaket]
  lama ← SELISIH_MENIT(sesi.waktuMulai, waktuSelesai)
  JIKA paket.durasiMenit = 0 MAKA
    totalBayar ← 0
    awal ← 0
    jumlahBlok ← MAKS(1, PEMBULATAN_ATAS(lama / BLOK_MENIT))
  SELAIN ITU
    totalBayar ← paket.harga
    awal ← paket.durasiMenit
    JIKA lama <= paket.durasiMenit MAKA
      jumlahBlok ← 0
    SELAIN ITU
      jumlahBlok ← PEMBULATAN_ATAS((lama - paket.durasiMenit) / BLOK_MENIT)
  UNTUK i DARI 0 SAMPAI jumlahBlok - 1
    waktuBlok ← sesi.waktuMulai + (awal + i * BLOK_MENIT) menit
    totalBayar ← totalBayar + TARIF_BLOK(waktuBlok, PAKET, ATURAN_TARIF)
  sesi.waktuSelesai ← waktuSelesai
  sesi.totalBayar ← totalBayar
  sesi.status ← "selesai"
  KEMBALIKAN totalBayar

TARIF_BLOK(waktuBlok, PAKET, ATURAN_TARIF)
  tarifPerJam ← PAKET["REG"].harga
  UNTUK SETIAP aturan DALAM ATURAN_TARIF
    JIKA DALAM_JENDELA(JAM_MENIT(waktuBlok), aturan.jamMulai, aturan.jamSelesai) MAKA
      tarifPerJam ← aturan.tarifPerJam
      BERHENTI
  KEMBALIKAN tarifPerJam * BLOK_MENIT / 60

TUTUP_SESI(noSesi, waktuSelesai, SESI, UNIT, PAKET, ATURAN_TARIF)
  JIKA noSesi tidak ada di SESI ATAU SESI[noSesi].status bukan "berjalan" MAKA
    KEMBALIKAN galat "Sesi tidak ditemukan atau sudah selesai"
  hasil ← HITUNG_TARIF(SESI[noSesi], waktuSelesai, PAKET, ATURAN_TARIF)
  JIKA hasil adalah galat MAKA
    KEMBALIKAN hasil
  UNIT[SESI[noSesi].kodeUnit].status ← "kosong"
  KEMBALIKAN hasil
```
Cek ke data 01: dengan aturan ini, 14 dari 20 sesi contoh bayarnya sama dengan hitungan aplikasi. Enam sesi berbeda: T02 (+1.500), T03 (+2.000), T04 (+3.000), T07 (−500), T12 (−3.000), dan T17 (−500), dengan tanda plus artinya kasir menagih lebih besar daripada aplikasi.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | `waktuSelesai` lebih awal dari `waktuMulai` | Galat "Waktu selesai sebelum waktu mulai"; sesi tetap `berjalan` dan unit tetap `dipakai` | `FW2 (belum ada contohnya di T01 sampai T20)` |
| K5 | Per jam, lama tepat 15 menit, lalu 16 menit (harga REG 6.000) | 15 menit = 1.500; 16 menit = 3.000 | FW2: pembulatan ke atas per blok; T09 (98 menit menjadi 7 blok) dan T07 (100 menit) |
| K6 | Sesi ditutup di menit ke-0 (salah pencet) | Tetap 1 blok = 1.500. Pemilik menyatakan tidak ada toleransi untuk sesi yang langsung ditutup | FW2: minimal 1 blok |
| K7 | Paket 180 menit (15.000), main tepat 180 menit lalu 181 menit | 180 menit = 15.000; 181 menit = 15.000 + 1.500 = 16.500 | FW2: batas paket; T12 (200 menit pada paket 180 menit) |
| K8 | Happy hour 14:00 sampai 17:00 (4.000 per jam), per jam, main 16:30 sampai 17:30 | Blok 16:30 dan 16:45 masing-masing 1.000, blok 17:00 dan 17:15 masing-masing 1.500, total 5.000 | Bonus happy hour; T03 dan T04 (sesi sore) |
| K9 | Paket malam (480 menit, 30.000), main 23:30 sampai 01:00 hari berikutnya | Total tetap 30.000. Main sampai 08:00 (510 menit) menjadi 30.000 + 2 × 1.500 = 33.000 | Bonus paket malam; T16 dan T19 (melewati tengah malam) |

### FW3 · Pilihan paket

**Input:** `kodePaket` (teks), `waktuSekarang` (tanggal-jam), tabel `PAKET` (`jamMulaiBoleh`, `jamAkhirBoleh`).
**Output:** satu baris paket (`kodePaket`, `namaPaket`, `durasiMenit`, `harga`) atau pesan galat. Paket yang punya `jamMulaiBoleh` hanya boleh dipilih kalau `waktuSekarang` ada di dalam jendela `jamMulaiBoleh` sampai `jamAkhirBoleh` (bonus paket malam).

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca kodePaket dan waktuSekarang"]
    I --> D1{"kodePaket kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih paket"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"kodePaket ada di PAKET?"}
    D2 -- "Tidak" --> E2["Tampilkan galat: Paket tidak dikenal"]
    E2 --> X
    D2 -- "Ya" --> D3{"Paket punya jamMulaiBoleh dan waktuSekarang di luar jendelanya?"}
    D3 -- "Ya" --> E3["Tampilkan galat: Paket hanya berlaku pukul jamMulaiBoleh sampai jamAkhirBoleh"]
    E3 --> X
    D3 -- "Tidak" --> O["Kembalikan baris paket"]
    O --> X
```

**Pseudocode**

```text
PILIH_PAKET(kodePaket, waktuSekarang, PAKET)
  JIKA kodePaket kosong MAKA
    KEMBALIKAN galat "Pilih paket"
  JIKA kodePaket tidak ada di PAKET MAKA
    KEMBALIKAN galat "Paket tidak dikenal: " + kodePaket
  paket ← PAKET[kodePaket]
  JIKA paket.jamMulaiBoleh tidak kosong DAN NOT DALAM_JENDELA(JAM_MENIT(waktuSekarang), paket.jamMulaiBoleh, paket.jamAkhirBoleh) MAKA
    KEMBALIKAN galat "Paket hanya berlaku pukul " + paket.jamMulaiBoleh + " sampai " + paket.jamAkhirBoleh
  KEMBALIKAN paket
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K10 | Buka sesi tanpa memilih paket | Galat "Pilih paket"; sesi tidak dibuat dan unit tetap `kosong` | FW3; T20 (pelanggan bertanya paket malam), T16, T19 (paket malam), T17, T18 (malam tanpa paket) |
| K11 | `kodePaket` tidak ada di `PAKET` (misalnya paket dihapus) | Galat "Paket tidak dikenal"; sesi tidak dibuat | FW3 |
| K12 | Paket malam (22:00 sampai 04:00) dipilih pukul 21:59, lalu 22:00 | 21:59 ditolak dengan "Paket hanya berlaku pukul 22:00 sampai 04:00"; 22:00 diterima. Pukul 04:00 ditolak, 03:59 diterima | FW3; T20 (pelanggan bertanya paket malam), T16, T19 (paket malam), T17, T18 (malam tanpa paket) |

### Uji tangan: FW2

Input: T04, paket REG, waktuMulai 15:30, waktuSelesai 17:30, happy hour 14:00 sampai 17:00 (4.000 per jam)

| Langkah | `lama` | `jumlahBlok` | `totalBayar` |
|---|---|---|---|
| `SELISIH_MENIT(15:30, 17:30)` | 120 | | |
| per jam: totalBayar ← 0, awal ← 0, jumlahBlok ← MAKS(1, PEMBULATAN_ATAS(120 / 15)) = 8 | 120 | 8 | 0 |
| i = 0, `waktuBlok` 15:30 di jendela,1.000 | 120 | 8 | 1.000 |
| i = 1, 15:45 di jendela, 1.000 | 120 | 8 | 2.000 |
| i = 2, 16:00 di jendela, 1.000 | 120 | 8 | 3.000 |
| i = 3, 16:15 di jendela, 1.000 | 120 | 8 | 4.000 |
| i = 4, 16:30 di jendela, 1.000 | 120 | 8 | 5.000 |
| i = 5, 16:45 di jendela, 1.000 | 120 | 8 | 6.000 |
| i = 6, 17:00 di luar jendela, tarif REG 1.500 | 120 | 8 | 7.500 |
| i = 7, 17:15 di luar jendela, 1.500 | 120 | 8 | 9.000 |

Output: `totalBayar` = **Rp 9.000**. Di T04 kasir menagih Rp 12.000 karena tarif sore tidak dipakai, selisihnya Rp 3.000
