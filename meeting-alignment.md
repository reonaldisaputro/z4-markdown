# Z4 Platform — Meeting Alignment

**Tanggal:** 29 Maret 2026
**Tujuan:** Alignment teknis sebelum mulai development

---

## Agenda Meeting

```
00:00 – 00:10  Pembukaan & tujuan meeting (Katon)
00:10 – 00:25  Recap blueprint — apa yang harus dibangun (Reo)
00:25 – 00:40  Gap analysis — apa yang sudah ada vs yang dibutuhkan (Reo)
00:40 – 00:55  Diskusi: timeline, pembagian task, prioritas (Semua)
00:55 – 01:10  Keputusan & action items (Katon)
01:10 – 01:20  Closing & next steps
```

---

## Bagian 1 — Recap Blueprint (10 menit)

### Apa yang Z4 Bangun?

Platform digital di Solana yang memungkinkan user berpartisipasi
pada lahan pertanian nyata melalui 2 flow utama.

### Flow 1 — Token Sale (Beli $TANI)

```
User punya USDT
      ↓
User beli $TANI di platform
      ↓
USDT  ──────────────→  USDT Treasury Wallet
$TANI ←──────────────  Sale Inventory Wallet
      ↓
$TANI masuk ke wallet user ✅
```

### Flow 2 — Allocation (Convert $TANI → Plot NFT)

```
User pilih plot (contoh: Plot C7, Block C)
      ↓
$TANI user dipecah:
  70% ──→ TANI Allocation Treasury
  30% ──→ DIBAKAR permanen (supply berkurang)
      ↓
Plot NFT di-mint → masuk wallet user ✅
Plot Registry diupdate
```

### Struktur Lahan

```
200 hektar — Rantau Harapan, Banyuasin, Sumatera Selatan

BLOCK A  BLOCK B  BLOCK C  BLOCK D  BLOCK E  BLOCK F
  ↓         ↓        ↓        ↓        ↓        ↓
 A1,A2   B1,B2    C1,C7    D1,D2    E1,E6    F1,F2
 A3,...   B3,...   C2,...   D3,...   E2,...   F3,...
```

---

## Bagian 2 — Gap Analysis (15 menit)

### Yang Sudah Ada

| Komponen                  | Status | Catatan                              |
| ------------------------- | ------ | ------------------------------------ |
| Rust/Axum API dasar       | ✅ Ada | Auth, orders, portfolio sudah jalan  |
| Supabase PostgreSQL       | ✅ Ada | Schema lama, perlu redesign          |
| Solana program dasar      | ✅ Ada | Perlu ditulis ulang sesuai blueprint |
| Environment Solana devnet | ✅ Ada | Wallet + 3.4 SOL                     |

### Yang Belum Ada — Wajib Sebelum Coding

| Komponen                              | Status   | Prioritas                    |
| ------------------------------------- | -------- | ---------------------------- |
| $TANI SPL Token                       | ❌ Belum | 🔴 P0 — semua bergantung ini |
| USDT Treasury Wallet                  | ❌ Belum | 🔴 P0                        |
| Sale Inventory Wallet                 | ❌ Belum | 🔴 P0                        |
| TANI Allocation Treasury              | ❌ Belum | 🔴 P0                        |
| Burn Execution setup                  | ❌ Belum | 🔴 P0                        |
| Database schema baru                  | ❌ Belum | 🔴 P0                        |
| Solana program baru (burn + Metaplex) | ❌ Belum | 🔴 P0                        |
| Plot Registry (data 200 ha)           | ❌ Belum | 🔴 P0                        |

### Yang Perlu Dibuang / Diredesign

| Komponen             | Masalah                               | Solusi                     |
| -------------------- | ------------------------------------- | -------------------------- |
| Database schema lama | Tidak sesuai blueprint                | Redesign dari awal         |
| Solana program lama  | Tidak ada burn, tidak ada Metaplex    | Tulis ulang                |
| Logika "batch" lama  | Blueprint pakai "plot", bukan "batch" | Ganti ke plot system       |
| Midtrans integration | Blueprint tidak pakai fiat payment    | Hapus, ganti on-chain USDT |

---

## Bagian 3 — 3 Pertanyaan Kritis untuk Katon (15 menit)

> Jawaban dari pertanyaan ini menentukan timeline dan cara kerja tim.

### ❓ Pertanyaan 1: $TANI Token

**"$TANI SPL Token sudah dibuat belum?"**

$TANI adalah fondasi dari semua flow. Tanpa token ini, tidak ada yang bisa ditest — baik Flow 1 maupun Flow 2.

Kalau belum ada:

- Siapa yang buat? (Reo / Alam / orang lain?)
- Berapa total supply yang disiapkan?
- Berapa yang masuk Sale Inventory untuk dijual ke user?

---

### ❓ Pertanyaan 2: Wallet Setup

**"Wallet-wallet yang dibutuhkan sudah disiapkan belum?"**

Minimal yang harus ada sebelum dev bisa mulai:

```
□ USDT Treasury Wallet
□ Sale Inventory Wallet (isi $TANI pre-minted)
□ TANI Allocation Treasury Wallet
□ Burn Execution (via SPL Token program)
```

Kalau belum ada:

- Siapa yang setup? (ini tanggung jawab ops/business, bukan hanya IT)
- Kapan bisa siap?

---

### ❓ Pertanyaan 3: Data Plot

**"Data 200 hektar sudah ada dalam format digital belum?"**

Plot Registry butuh data nyata untuk diinput:

- Berapa plot per block?
- Berapa kapasitas alokasi per plot?
- Berapa harga per unit dalam $TANI?
- Dokumen legal (legal_reference_id) sudah ada?

Kalau belum ada → Plot Explorer tidak bisa dibangun karena tidak ada data untuk ditampilkan.

---

## Bagian 4 — Diskusi Timeline (15 menit)

### Kapasitas Tim per Minggu

```
Reo    → ~18 jam/minggu (sidejob)
Alam   → ~18 jam/minggu (sidejob)
Ameng  → ~48 jam/minggu (full time, frontend)

Total backend : ~36 jam/minggu
Total frontend: ~48 jam/minggu
```

### Estimasi Kasar Pekerjaan Tersisa

| Komponen                              | Estimasi   | Owner            |
| ------------------------------------- | ---------- | ---------------- |
| $TANI SPL Token setup                 | 1–2 hari   | Reo / Alam       |
| Wallet setup & konfigurasi            | 1 hari     | Reo / Alam       |
| Database schema baru                  | 1 hari     | Reo / Alam       |
| Solana program baru (burn + Metaplex) | 1–2 minggu | Reo / Alam       |
| Axum API redesign                     | 1 minggu   | Reo / Alam       |
| Plot Registry + data input            | 2–3 hari   | Reo / Alam + Ops |
| Frontend semua halaman                | 2–3 minggu | Ameng            |
| Integration testing                   | 1 minggu   | Semua            |
| Buffer + bug fix                      | 1 minggu   | Semua            |

**Total estimasi: 5–6 minggu efektif**

### Pertanyaan untuk Diskusi

```
1. Deadline 30 April masih realistis?
   Atau perlu digeser ke pertengahan Mei?

2. Apakah ada bagian yang bisa dikerjakan paralel
   untuk menghemat waktu?

3. Siapa yang handle $TANI token dan wallet setup?
   Ini bukan hanya tugas IT — butuh keputusan business
   soal tokenomics (total supply, harga, dll)
```

---

## Bagian 5 — Usulan Urutan Kerja (10 menit)

Ini urutan yang paling logis berdasarkan dependency antar komponen:

```
MINGGU 1 — Fondasi (jangan skip)
  □ Buat $TANI SPL Token di devnet
  □ Setup semua wallet yang dibutuhkan
  □ Redesign database schema
  □ Input data plot awal (minimal 1 block untuk testing)

MINGGU 2-3 — Smart Contract
  □ Tulis Solana program baru:
    - Token Sale Flow (transfer USDT + kirim $TANI)
    - Allocation Flow (burn 30% + mint Metaplex NFT)
    - Anti double-allocation + race condition handling
  □ Test di devnet

MINGGU 3-4 — Backend API
  □ Redesign Axum API sesuai flow baru
  □ Endpoint: beli $TANI, pilih plot, convert ke NFT, portfolio
  □ Admin: CRUD plot, monitor stok, update status

MINGGU 4-5 — Frontend
  □ Ameng mulai dari halaman Get $TANI
  □ Plot Explorer + Plot Detail
  □ Allocation Panel
  □ Portfolio

MINGGU 5-6 — Testing & Launch
  □ Integration testing end-to-end
  □ UAT dengan client
  □ Deploy production
```

> ⚠️ **Catatan penting:** Frontend (Ameng) bisa mulai dari minggu 1 dengan data dummy/mock — tidak perlu nunggu backend selesai. Tapi integrasi baru bisa dilakukan setelah backend + smart contract siap.

---

## Bagian 6 — Keputusan yang Harus Diambil Hari Ini

Sebelum meeting selesai, tim harus sepakat pada poin-poin berikut:

### Keputusan Wajib

```
□ 1. Apakah deadline 30 April dipertahankan atau digeser?
      → Keputusan: _______________________________

□ 2. Siapa yang bertanggung jawab buat $TANI SPL Token?
      → Keputusan: _______________________________

□ 3. Siapa yang setup dan kelola wallet-wallet platform?
      → Keputusan: _______________________________

□ 4. Kapan data plot 200 hektar siap diinput?
      → Keputusan: _______________________________

□ 5. Pembagian task Reo vs Alam — siapa handle apa?
      → Keputusan: _______________________________
```

### Keputusan Teknis (Reo + Alam)

```
□ 6. Apakah kita tulis Solana program dari nol atau
      cari library/template Metaplex yang sudah ada?
      → Keputusan: _______________________________

□ 7. Tools komunikasi dan task tracker yang dipakai?
      → Keputusan: _______________________________

□ 8. Git repo — siapa yang setup dan atur branching?
      → Keputusan: _______________________________
```

---

## Action Items Setelah Meeting

| #   | Action                                                          | PIC         | Deadline |
| --- | --------------------------------------------------------------- | ----------- | -------- |
| 1   | Buat $TANI SPL Token di devnet                                  | TBD         | TBD      |
| 2   | Setup wallet USDT Treasury, Sale Inventory, TANI Alloc Treasury | TBD         | TBD      |
| 3   | Finalisasi data plot (block, plot ID, kapasitas, harga)         | Katon + Ops | TBD      |
| 4   | Redesign database schema sesuai blueprint                       | Reo / Alam  | TBD      |
| 5   | Setup GitHub repo baru + branching strategy                     | TBD         | TBD      |
| 6   | Ameng mulai setup Next.js + design system                       | Ameng       | TBD      |
| 7   | Jadwal daily standup (malam, 15 menit)                          | Katon       | TBD      |

---

## Referensi Dokumen

| Dokumen                         | Fungsi                                 |
| ------------------------------- | -------------------------------------- |
| Z4 Platform Master Blueprint V1 | Referensi lengkap sistem               |
| Z4 Notion IT Team V1            | Referensi harian tim IT + sprint board |
| Z4 Rangkuman Lengkap            | Ringkasan untuk onboarding             |
| Z4 Backend Timeline & Workflow  | Timeline dan task backend              |
| Z4 Documentation                | API reference                          |

---

_Dokumen ini disiapkan oleh Reonaldi Saputro untuk keperluan meeting alignment tim Z4._
_Semua keputusan dalam meeting ini wajib dicatat dan dishare ke seluruh tim setelah meeting selesai._
