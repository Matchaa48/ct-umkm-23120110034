# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 5 | J02,J03,J04 | Decomposition,Pattern Recognition,Algorithm Design,Evaluation |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · `Pohon masalah dari temuan awal`

**Tanggal:** `Tanggal sesi kerja`, minggu `PTS−3`

**Tujuan:** `Mendapatkan pohon masalah untuk 02-decomposition.md dari temuan awal TA1 sampai TA3`

**Prompt:**

> (tool AI: `Claude AI`) `Kasus rental PlayStation, masalahnya billing per jam masih manual. Temuan awalku: jam mulai tidak dicatat (T10), kelebihan paket tidak ditagih (T12), tarif sore tidak dipakai (T03, T04). Buatkan pohon masalah Mermaid dengan 3 cabang tingkat 1`

**Ringkasan jawaban AI:** `AI membuat akar masalah dan tiga cabang: pembukaan sesi, pemantauan waktu main, dan penutupan sesi serta pembayaran. Tiap cabang punya dua anak dan satu jalur sampai tingkat 3`

**Penilaian saya:** `Benar`

**Koreksi & alasan:** `Tidak ada yang dikoreksi. Saya memeriksa setiap cabang punya bukti di 01: cabang 1 dengan T10, cabang 2 dengan T12, cabang 3 dengan T03 dan T04. Diagramnya tampil di pratinjau VS Code. Dipakai di 02-decomposition.md.`

**Pilar CT:** `Decomposition`


#### J02 · `Menghitung pola P2 dari tabel transaksi`

**Tanggal:** `Tanggal sesi kerja`, minggu `PTS−2`

**Tujuan:** `Menghitung berapa sesi per jam yang lama mainnya bukan kelipatan 60 menit, untuk pola P2 di 03.`

**Prompt:**

> (tool AI: `Claude AI`) `Berikut 20 transaksi rental PlayStation: [tabel T01 sampai T20 ditempel, dipotong]. Hitung berapa sesi paket "Per jam" yang lama mainnya bukan kelipatan 60 menit, dan sebutkan kode-kodenya`

**Ringkasan jawaban AI:** `AI menjawab 11 dari 16 sesi, dengan daftar T02, T07, T08, T09, T10, T11, T13, T15, T17, T18, dan T20`

**Penilaian saya:** `Salah`

**Koreksi & alasan:** `T20 lama mainnya tepat 60 menit, jadi tidak boleh masuk. Jawaban yang benar 10 dari 16. Saya mencentang tabel 01: sesi per jam ada 16 (20 dikurangi 4 sesi paket), yang kelipatan 60 ada 6 (T01, T03, T04, T06, T14, T20), 6 + 10 = 16. Dicek juga dengan =COUNTIFS(F2:F21;"Per jam";I2:I21;">0") di spreadsheet, hasilnya 10. Dipakai di 03-pattern-abstraction.md bagian 5.1, pola P2`

**Pilar CT:** `Pattern Recognition`


#### J03 · `Total bayar T04 dengan happy hour`

**Tanggal:** `Tanggal sesi kerja`, minggu `PTS-1`

**Tujuan:** `Mendapatkan hasil hitungan total bayar T04 menurut aturan blok 15 menit dan happy hour, untuk uji tangan di 04`

**Prompt:**

> (tool AI: `Claude AI`) `Tarif Per jam Rp 6.000, dihitung per blok 15 menit dibulatkan ke atas. Happy hour 14:00 sampai 17:00 tarifnya Rp 4.000 per jam. Berapa total bayar sesi 15:30 sampai 17:30? Tunjukkan perhitungan per blok`

**Ringkasan jawaban AI:** `AI menghitung 8 blok dan menganggap semuanya dalam happy hour, jadi 8 × 1.000 = Rp 8.000`

**Penilaian saya:** `Salah`

**Koreksi & alasan:** `Blok 17:00 dan 17:15 sudah di luar jendela happy hour (batas akhir tidak termasuk). Yang benar 6 blok × 1.000 + 2 blok × 1.500 = Rp 9.000. Saya menelusuri blok satu per satu di tabel uji tangan, lalu mengeceknya di aplikasi dengan Mode uji (15:30 ke 17:30), hasilnya Rp 9.000. Dipakai di uji tangan 04-algorithm.md`

**Pilar CT:** `Algorithm Design`


#### J04 · `Fungsi pembulatan blok`

**Tanggal:** `Tanggal sesi kerja`, minggu `PTS-1`

**Tujuan:** `Mendapatkan fungsi JavaScript untuk jumlah blok 15 menit di FW2`

**Prompt:**

> (tool AI: `Claude AI`) `Buatkan fungsi JavaScript jumlahBlok(lama) yang membulatkan ke atas per 15 menit, minimal 1 blok`

**Ringkasan jawaban AI:** `AI memberi Math.floor(lama / 15) dan menyebut itu membulatkan per blok`

**Penilaian saya:** `Salah`

**Koreksi & alasan:** `Math.floor membulatkan ke bawah, bukan ke atas, dan tidak menjamin minimal 1 blok. Saya menjalankan node uji-blok.js: 16 menit menghasilkan 1 blok (harusnya 2) dan 0 menit menghasilkan 0 blok (harusnya 1). Koreksinya Math.max(1, Math.ceil(lama / 15)). Dipakai di js/tarif.js dan menjadi kasus uji K5 dan K6`

**Pilar CT:** `Evaluation`


#### J05 · `Menghitung pola sesi malam`

**Tanggal:** `Tanggal sesi kerja`, minggu `PTS-2`

**Tujuan:** `Menghitung sesi yang mulai antara 22:00 dan 04:00 untuk pola P3 di 03`

**Prompt:**

> (tool AI: `Claude AI`) `Dari 20 transaksi ini [tabel T01 sampai T20 ditempel, dipotong], berapa sesi yang jam mulainya antara 22:00 dan 04:00? Sebutkan kodenya dan berapa yang memakai paket malam`

**Ringkasan jawaban AI:** `AI menjawab 5 dari 20 sesi (T16, T17, T18, T19, T20), dan 2 di antaranya memakai paket malam (T16 dan T19)`

**Penilaian saya:** `Benar`

**Koreksi & alasan:** `Tidak ada yang dikoreksi. Saya mencentang sendiri: T15 yang mulai 21:50 benar tidak ikut, dan jam mulai T20 (01:20) benar masuk. Cocok dengan hitungan manual saya. Dipakai di 03-pattern-abstraction.md, pola P3`

**Pilar CT:** `Pattern Recognition`

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
