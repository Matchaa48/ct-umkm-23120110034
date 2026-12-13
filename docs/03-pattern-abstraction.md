# 03 · Pattern & Abstraction: Pola, Model Data, dan yang Diabaikan

**Minggu:** PTS−2 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (bagian 5.1, bersama `01`) dan *Abstraction* (bagian 5.2 dan 5.3), masing-masing 15 poin

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition dan Abstraction.** Pattern Recognition: menemukan apa yang berulang di data dan membuktikannya dengan hitungan. Abstraction: memutuskan data apa yang disimpan aplikasi, dan berani membuang sisanya dengan alasan.

## 1. Yang harus ada

### 5.1 Pola

| Kode | Pola | Hitungan ("x dari y") | Bukti | Akibat untuk desain |
|---|---|---|---|---|
| P1 | `Bayar dan jam mulai ditentukan dari ingatan kasir, bukan dari aturan atau catatan: tarif sore tidak dipakai, kelebihan paket tidak ditagih, dan jam mulai hanya diperkirakan.` | `4 dari 20 sesi: tarif sore tidak dipakai pada 2 dari 2 sesi per jam yang mulai 14:00 sampai 17:00, kelebihan paket tidak ditagih pada 1 dari 2 sesi paket 3 jam yang lewat batas, dan 1 dari 20 sesi jam mulainya tidak tercatat` | `T03, T04 (tarif sore); T12 (kelebihan paket); T10 (jam mulai)` | `Timer menyimpan waktuMulai otomatis saat sesi dibuka (FW1). Tarif dihitung otomatis dari ATURAN_TARIF dan kelebihan paket (FW2)` |
| P2 | `Lama main jarang pas jam penuh, dan pembulatan bayarnya tidak konsisten: 98 menit ditagih per blok 15 menit, sedangkan 100 menit ditagih sesuai menit` | `10 dari 16 sesi per jam lamanya bukan kelipatan 60 menit` | `Tidak pas jam penuh: T02, T07, T08, T09, T10, T11, T13, T15, T17, T18. Pembulatan beda: T09 (98 menit, Rp 10.500) dan T07 (100 menit, Rp 10.000)` | `Aturan pembulatan per blok BLOK_MENIT = 15 menit dengan minimal 1 blok (FW2)` |
| P3 | `Sesi malam ditagih dengan dua cara berbeda dan pelanggan mencari paket malam` | `5 dari 20 sesi mulai antara 22:00 dan 04:00: 2 memakai paket malam dan 3 ditagih per jam biasa` | `T16, T19 (paket malam); T17, T18, T20 (per jam, di T20 pelanggan bertanya paket malam)` | `Paket malam tersedia di layar kasir dan hanya bisa dipilih di jam tertentu (FW3, jamMulaiBoleh, jamAkhirBoleh)` |

### 5.2 Model data

```mermaid
erDiagram
    UNIT ||--o{ SESI : "dipakai di"
    PAKET ||--o{ SESI : "dipilih di"
    UNIT {
        string kodeUnit PK "PS-01"
        string namaUnit "PS5 Meja 1"
        string status "kosong atau dipakai"
    }
    PAKET {
        string kodePaket PK "REG"
        string namaPaket "Per jam"
        int durasiMenit "0 untuk per jam"
        int harga "6000"
        string jamMulaiBoleh "22:00 atau kosong"
        string jamAkhirBoleh "04:00 atau kosong"
    }
    SESI {
        string noSesi PK "S-0012"
        string kodeUnit "PS-01"
        string kodePaket "REG"
        datetime waktuMulai "2026-12-11 19:00"
        datetime waktuSelesai "kosong saat berjalan"
        int totalBayar "10500"
        string status "berjalan atau selesai"
    }
    ATURAN_TARIF {
        string kodeAturan PK "HH"
        string jamMulai "14:00"
        string jamSelesai "17:00"
        int tarifPerJam "4000"
    }
```

Hubungan antarentitas (satu kalimat): Satu unit bisa dipakai di banyak sesi (satu per satu), satu paket bisa dipilih di banyak sesi, dan `ATURAN_TARIF` berdiri sendiri karena hanya dibaca saat menghitung tarif setiap blok waktu (bonus).

| Entitas | Atribut | Tipe | Contoh nilai | Dipakai oleh |
|---|---|---|---|---|
| UNIT | `kodeUnit` (PK) | teks | `PS-01` | FW1 |
| UNIT | `namaUnit` | teks | `PS5 Meja 1` | FW1 |
| UNIT | `status` | teks | `kosong` (pilihan: `kosong`, `dipakai`) | FW1, FW2 |
| PAKET | `kodePaket` (PK) | teks | `REG` | FW2, FW3 |
| PAKET | `namaPaket` | teks | `Per jam` | FW3 |
| PAKET | `durasiMenit` | angka | `0` (0 artinya per jam), `180` untuk paket 3 jam | FW2, FW3 |
| PAKET | `harga` | angka | `6000` (tarif per jam untuk `REG`), `15000` untuk paket 3 jam | FW2 |
| PAKET | `jamMulaiBoleh` | teks | `22:00` (kosong artinya kapan saja) | FW3, Bonus paket malam |
| PAKET | `jamAkhirBoleh` | teks | `04:00` (kosong artinya kapan saja) | FW3, Bonus paket malam |
| SESI | `noSesi` (PK) | teks | `S-0012` | FW1, FW2 |
| SESI | `kodeUnit` | teks | `PS-01` | FW1, FW2 |
| SESI | `kodePaket` | teks | `REG` | FW2, FW3 |
| SESI | `waktuMulai` | tanggal-jam | `2026-12-11 19:00` | FW1, FW2 |
| SESI | `waktuSelesai` | tanggal-jam | `2026-12-11 20:38` (kosong saat berjalan) | FW2 |
| SESI | `totalBayar` | angka | `10500` | FW2 |
| SESI | `status` | teks | `berjalan` (pilihan: `berjalan`, `selesai`) | FW1, FW2 |
| ATURAN_TARIF | `kodeAturan` (PK) | teks | `HH` | Bonus happy hour |
| ATURAN_TARIF | `jamMulai` | teks | `14:00` | Bonus happy hour |
| ATURAN_TARIF | `jamSelesai` | teks | `17:00` | Bonus happy hour |
| ATURAN_TARIF | `tarifPerJam` | angka | `4000` | Bonus happy hour |


### 5.3 Yang sengaja diabaikan

| Hal | Alasan (tunjuk data, pola, atau FW) |
|---|---|
| `Nama dan nomor HP pelanggan` | `Tidak dibaca FW1 sampai FW3. Repo public dan aturan data pribadi di 01` |
| `Judul game yang dimainkan` | `Tarif ditentukan unit dan paket (FW2), bukan game. Di T01 sampai T20 tidak ada baris yang bayarnya berbeda karena game, dan data lapangan juga tidak mencatat game` |
| `Penjualan makanan dan minuman` | `Masalah utama adalah billing waktu main. Tidak dibaca FW1 sampai FW3` |
| `Stok dan kondisi stik atau konsol` | `Tidak mengubah timer maupun tarif. Dicatat pemilik di luar aplikasi` |
