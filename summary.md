# Z4 Platform — Rangkuman Lengkap untuk Tim IT

**Sumber:** Master Blueprint V1 + Notion IT Team
**Tanggal:** 29 Maret 2026
**Dibuat oleh:** Reonaldi Saputro

---

## 1. Z4 Itu Apa?

Z4 adalah platform digital di atas blockchain Solana yang memungkinkan siapa saja **berpartisipasi dalam lahan pertanian nyata** melalui mekanisme token dan NFT.

```
Bukan → marketplace NFT kolektibel
Bukan → proyek crypto spekulatif
Bukan → platform jual beli tanah
Bukan → produk DeFi / yield farming

Adalah → platform alokasi partisipasi pada lahan pertanian nyata
Adalah → sistem pencatatan digital berbasis blockchain
Adalah → lapisan akses digital atas aset riil yang terstruktur
```

**Lokasi aset pertama:** Rantau Harapan, Banyuasin, Sumatera Selatan — 200 hektar, dibagi menjadi Block A sampai F.

---

## 2. Dua Token Utama

| Token        | Nama                                     | Fungsi                                                                     |
| ------------ | ---------------------------------------- | -------------------------------------------------------------------------- |
| **$TANI**    | Allocation Token / Access Token          | Alat tukar untuk masuk ke sistem. Diperoleh dengan USDT.                   |
| **Plot NFT** | Allocation Record / Participation Record | Bukti digital partisipasi user pada plot tertentu. Bukan sertifikat tanah. |

---

## 3. Alur User — dari Awal sampai Akhir

```
User punya USDT
      ↓
[FLOW 1] Beli $TANI
      ↓
User punya $TANI
      ↓
[FLOW 2] Convert $TANI → Plot NFT
      ↓
User punya Plot NFT di wallet
(bukti alokasi pada plot tertentu)
```

### Flow 1 — Token Sale Flow (Beli $TANI)

```
User input jumlah USDT di halaman "Get $TANI"
          ↓
Validasi: saldo USDT cukup? stok $TANI cukup?
          ↓
USDT user ────────────────→ USDT Treasury Wallet
          ↓
$TANI ←────────────────── Sale Inventory Wallet
          ↓
$TANI masuk ke wallet user ✅
```

**Penting:** $TANI tidak dibuat baru — diambil dari stok yang sudah disiapkan (pre-minted).

---

### Flow 2 — Allocation Flow (Convert $TANI → Plot NFT)

```
User pilih plot di Plot Explorer (contoh: Plot C7)
          ↓
Validasi: plot tersedia? saldo $TANI cukup? tidak double allocation?
          ↓
Plot di-lock sementara (anti race condition)
          ↓
$TANI user dipecah:
  ├── 70% ──→ TANI Allocation Treasury Wallet
  └── 30% ──→ DIBAKAR (supply $TANI berkurang permanen)
          ↓
Plot NFT di-mint via Metaplex → masuk wallet user ✅
          ↓
Plot Registry diupdate: remaining_capacity berkurang
```

**Penting:** Burn = supply $TANI berkurang permanen. Bukan transfer ke dead wallet.

---

## 4. Struktur Wallet (Wajib Dipisah)

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  USDT Treasury Wallet                                        │
│  → Menerima USDT dari user saat beli $TANI                   │
│  → "Kas utama" platform                                      │
│                                                              │
│  Sale Inventory Wallet                                       │
│  → Gudang stok $TANI pre-minted                              │
│  → Berkurang setiap ada user beli $TANI                      │
│                                                              │
│  TANI Allocation Treasury Wallet                             │
│  → Menerima 70% $TANI dari setiap Allocation Flow            │
│  → BUKAN sale inventory — wajib dipisah                      │
│                                                              │
│  Burn Execution                                              │
│  → Menghancurkan 30% $TANI secara valid via SPL Token        │
│  → Supply $TANI berkurang on-chain                           │
│                                                              │
│  Mint Authority Wallet                                       │
│  → Kontrol supply awal $TANI                                 │
│  → Wajib multisig, pensiunkan setelah setup                  │
│                                                              │
│  LP Wallet                                                   │
│  → Liquidity TANI/USDT                                       │
│                                                              │
│  Team Wallet                                                 │
│  → Alokasi internal tim, dikunci sesuai vesting              │
│                                                              │
│  Reserve Wallet                                              │
│  → Cadangan ekspansi dan development                         │
│                                                              │
│  User Wallet (Phantom/Backpack milik user)                   │
│  → Tempat user menerima $TANI dan Plot NFT                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Aturan utama:** Satu wallet = satu fungsi. Tidak boleh dicampur.

---

## 5. Struktur Aset

```
TOTAL LAND SYSTEM (200 hektar)
└── BLOCK (A, B, C, D, E, F)
    └── PLOT (A1, A2, A3 ... C7 ... E6 ...)
        └── ALLOCATION UNIT / NFT RECORD
```

### Status Plot

| Status      | Arti                                         |
| ----------- | -------------------------------------------- |
| `available` | Bisa menerima alokasi baru                   |
| `limited`   | Hampir penuh (threshold dikonfigurasi admin) |
| `filled`    | Penuh — tidak menerima transaksi baru        |
| `paused`    | Dijeda oleh admin                            |
| `locked`    | Dikunci untuk keperluan operasional/legal    |
| `hidden`    | Tidak tampil ke publik (draft/pre-launch)    |

---

## 6. Data Model (Off-Chain — Database)

### Tabel `users`

```
user_id          → ID unik internal
wallet_address   → Alamat wallet Solana user
created_at
updated_at
```

### Tabel `plots` (Plot Registry)

```
plot_id                    → ID unik plot (A1, C7, dst)
block_id                   → Blok (A-F)
location_name              → Nama lokasi
asset_type                 → Jenis aset pertanian
total_area                 → Luas total (hektar)
total_allocation_capacity  → Total unit alokasi tersedia
allocated_capacity         → Yang sudah terpakai
remaining_capacity         → Sisa (= total - allocated)
price_in_tani              → Harga per unit dalam $TANI
price_in_usdt_reference    → Estimasi USDT (bukan harga tetap)
status                     → available/limited/filled/paused/locked/hidden
legal_reference_id         → Referensi dokumen legal
metadata_uri               → URI metadata plot
```

### Tabel `token_purchases`

```
purchase_id    → ID unik transaksi
wallet_address → Wallet pembeli
usdt_amount    → USDT yang dibayar
tani_amount    → $TANI yang diterima
tx_hash        → Hash transaksi Solana
status         → success / failed / pending
created_at
```

### Tabel `allocations`

```
allocation_id  → ID unik alokasi
wallet_address → Wallet user
plot_id        → Plot yang dialokasikan
tani_spent     → Total $TANI dikonversi
treasury_amount→ 70% yang ke treasury
burn_amount    → 30% yang dibakar
nft_id         → ID Plot NFT yang di-mint
tx_hash        → Hash transaksi Solana
status         → success / failed / pending
created_at
```

### Tabel `nft_records`

```
nft_id            → ID unik NFT
wallet_address    → Wallet pemilik
plot_id           → Plot yang direferensikan
metadata_uri      → URI metadata NFT
legal_reference_id→ Referensi dokumen legal
mint_tx_hash      → Hash transaksi mint
status            → active / transferred / burned
```

---

## 7. Metadata Plot NFT

Setiap Plot NFT yang di-mint wajib menyertakan metadata ini:

```json
{
  "nft_id": "Z4-PLOT-C7-000123",
  "block_id": "C",
  "plot_id": "C7",
  "location": "Rantau Harapan, Banyuasin, Sumatera Selatan",
  "asset_type": "Rice Field Allocation",
  "area_reference": "referensi area plot dalam ha",
  "batch_reference": "Batch-01",
  "allocation_units": 1,
  "status": "allocated",
  "minted_at": "<ISO_TIMESTAMP>",
  "wallet_owner": "<USER_WALLET_ADDRESS>",
  "legal_reference_id": "LEGAL-REF-001",
  "platform": "Z4"
}
```

---

## 8. Halaman Frontend yang Wajib Ada

| Halaman              | Fungsi                                             | CTA Utama                 |
| -------------------- | -------------------------------------------------- | ------------------------- |
| **Home**             | Penjelasan Z4, visualisasi USDT→$TANI→Plot NFT     | Get $TANI / Explore Plots |
| **Get $TANI**        | Input USDT, estimasi $TANI, rate preview, beli     | Buy $TANI                 |
| **Plot Explorer**    | Peta blok A-F, daftar plot + status                | View Plot Detail          |
| **Plot Detail**      | Info lengkap plot, kapasitas, harga, catatan legal | Allocate Plot             |
| **Allocation Panel** | Preview routing 70/30, konfirmasi konversi         | Authorize Transaction     |
| **Portfolio**        | Daftar Plot NFT, riwayat transaksi                 | —                         |
| **FAQ**              | Penjelasan umum, disclaimer                        | —                         |

---

## 9. Sprint 1 — Task List (28 Mar – 11 Apr)

### P0 — Wajib MVP

| Task                                                 | Tag            |
| ---------------------------------------------------- | -------------- |
| Setup Solana wallet connection (Phantom/Backpack)    | Backend        |
| Token Sale Flow — USDT → USDT Treasury on-chain      | Smart Contract |
| Token Sale Flow — $TANI kirim dari Sale Inventory    | Smart Contract |
| Allocation Flow — atomic: burn 30% + mint NFT        | Smart Contract |
| Rollback strategy jika mint NFT gagal                | Smart Contract |
| Anti double-allocation + race condition handling     | Backend        |
| Plot Registry off-chain — tabel plots + status logic | Backend        |
| Halaman Get $TANI — UI + input USDT + rate preview   | Frontend       |
| Wallet separation audit                              | Security       |

### P1 — High Priority

| Task                                                     | Tag      |
| -------------------------------------------------------- | -------- |
| Plot Explorer — grid blok A-F + status pills             | Frontend |
| Plot Detail — kapasitas, harga $TANI, catatan legal      | Frontend |
| Allocation Panel — preview routing 70/30 sebelum confirm | Frontend |
| Portfolio page — list NFT + riwayat transaksi            | Frontend |
| Legal wording audit di semua UI copy                     | Frontend |

### P2 — Nice to Have

| Task                              | Tag     |
| --------------------------------- | ------- |
| Admin: create / edit / pause plot | Backend |

---

## 10. Aturan Utama — Tidak Boleh Dilanggar

| #   | Aturan                                                              |
| --- | ------------------------------------------------------------------- |
| 01  | $TANI harus dari Sale Inventory Wallet — bukan mint baru            |
| 02  | USDT harus masuk ke USDT Treasury Wallet yang terdedikasi           |
| 03  | Setiap Plot NFT wajib terikat ke plot nyata di Plot Registry        |
| 04  | Plot Registry adalah satu-satunya source of truth                   |
| 05  | Allocation Flow tidak boleh berhasil jika plot filled/paused/locked |
| 06  | Burn harus valid via SPL Token program — bukan dead wallet          |
| 07  | Wallet wajib dipisah berdasarkan fungsinya                          |
| 08  | Failure handling dan rollback wajib ada di semua flow               |
| 09  | Wording UI harus konsisten dengan batasan legal                     |
| 10  | Platform tidak boleh drift jadi NFT marketplace atau DeFi           |

---

## 11. Terminologi Standar

### Gunakan

```
Connect Wallet          → tombol koneksi wallet
Get $TANI               → halaman dan CTA pembelian token
Convert to Plot NFT     → proses alokasi
Allocation Record       → deskripsi Plot NFT (konteks legal)
Mapped Plot             → plot yang telah dipetakan
Authorize Transaction   → konfirmasi transaksi
Plot Explorer           → halaman eksplorasi plot
Portfolio               → halaman kepemilikan NFT
```

### Jangan Gunakan

```
Approve Token           → framing EVM, tidak relevan di Solana
Buy Land Title          → Plot NFT bukan land title
Own Farmland Deed       → Plot NFT bukan deed
NFT Collectible         → Z4 bukan platform kolektibel
Mint Random NFT         → NFT selalu terikat ke plot nyata
Farming APY             → Z4 bukan DeFi yield farming
Land Certificate        → Plot NFT bukan sertifikat tanah
Stake to Earn           → tidak relevan di V1
```

---

## 12. Scope MVP vs Bukan MVP

### Masuk V1

- Connect wallet Solana
- Baca saldo: SOL, USDT, $TANI, Plot NFT
- Token Sale Flow (USDT → $TANI)
- Plot Explorer + Plot Detail
- Allocation Flow ($TANI → Plot NFT, routing 70%/30%)
- Portfolio dasar
- Catatan legal dasar
- Admin plot management dasar

### Tidak Masuk V1

- Governance token
- Staking mechanism
- Mining sebagai jalur onboarding
- Yield automation
- Secondary market Plot NFT
- Advanced analytics
- Institutional reporting

---

## 13. Perbedaan dengan Desain Awal yang Kita Bangun

| Aspek            | Desain Lama (yang sudah kita build) | Desain Blueprint (yang benar) |
| ---------------- | ----------------------------------- | ----------------------------- |
| Payment          | Midtrans (IDR/fiat)                 | USDT (crypto langsung)        |
| Token            | Tidak ada token sendiri             | Ada $TANI (SPL Token)         |
| NFT flow         | Langsung mint setelah bayar         | Harus lewat $TANI dulu        |
| Split            | Tidak ada                           | 70% treasury + 30% burn       |
| Blockchain       | Polygon (website lama)              | Solana                        |
| NFT Standard     | Custom                              | Metaplex                      |
| Endpoint payment | Midtrans webhook                    | On-chain SPL transfer         |

> ⚠️ **Kesimpulan:** Kode yang sudah kita build (Axum API + Solana program sebelumnya) perlu diredesign mengikuti blueprint ini. Struktur database berubah, flow berubah, dan smart contract perlu ditulis ulang sesuai mekanisme $TANI + burn + Metaplex NFT.

---

_Rangkuman ini dibuat berdasarkan Z4 Platform Master Blueprint V1 dan Z4 Notion IT Team V1.0._
_Tanggal: 27 Maret 2026_
