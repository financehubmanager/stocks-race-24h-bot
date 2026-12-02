# BUILD REPORT — Cakrawala Stocks (stocks-race-24h-20261202-0400)

Bot: long-only Donchian breakout + micro pacer, 4 xStocks vs USDC, 1-minute bars.
Repo lokal: `~/workspace/makefun/stocks-race-24h-bot/` (belum ada repo GitHub,
belum di-push, belum di-bundle, belum di-submit — sesuai brief builder).

## 1. Workflow bounty ini (dari RULES.txt + competition.yaml kit asli)

- Kit diunduh dari `GET https://make.fun/c/stocks-race-24h-20261202-0400/kit`
  (tarball, 21 MB) → `~/workspace/makefun/stocks-race-24h-kit/`.
- Harness: **agent-fun/bars-replay/v1** — NDJSON stdin/stdout; hello sekali
  (universe, capital, caps, fees, phase seed), lalu 1 batch per menit (bars
  yang tutup + fills order batch sebelumnya + account), lalu done. Bot jawab
  tiap batch dengan tepat 1 reply berisi `seq` yang sama.
- Universe: NVDAX, QQQX, SPYX, TSLAX (xStocks di Raydium CLMM, harga dari
  pool state on-chain, BUKAN tape NYSE/Nasdaq). Modal 1.000 USDC paper,
  **long-only** (tanpa short/leverage), maks 10 posisi, maks 50% ekuitas per
  posisi, maks 16 order/reply, min notional 1 USDC, fee 10 bps + slippage
  5 bps + impact constant-product `1 + a/D` terhadap open depth bar itu.
- Latensi: order yang diputuskan di batch bar `t` terisi di **open bar
  t+1**; order di batch terakhir ditolak; `max_slippage_bps` diukur dari
  close terakhir yang dikirim. Semua posisi tersisa di-flatten di close
  terakhir (fee/slippage/impact sama, tanpa cap slippage).
- Jendela: dev = 24 jam sebelum pembukaan (1 Des 04:01 → 2 Des 04:00 UTC,
  1.440 bar/aset, frozen di kit); race = 24 jam mulai 15 menit setelah
  deadline (3 Des 11:15 WIB), live lalu di-grade resmi. Satu jendela
  menentukan ranking: race saja; dev hanya gerbang.
- Runtime: Node 22 `main.ts` (type stripping, erasable syntax) atau Python
  3.13; stdlib saja; tanpa network/jam/env; 2 eksekusi, action log harus
  byte-identik; think budget 1.800 detik.
- **Dev gate: net PnL dev > 0 USDC setelah semua fee** — final entry yang
  kalah tidak ikut race dan tidak di-grade. **Guardrail race: ≥ 20 trade
  dan max drawdown ≤ 25%** — yang gagal keduanya berada di bawah semua entry
  yang memenuhi bar, tanpa hadiah.
- Kuota (dicek via CLI run ini): `can_submit: true`, day cap 6/6 tersisa,
  hard limit 40/40, entry fee null (FREE).

## 2. Kriteria penilaian, berurut (program-scored — TIDAK ada juri AI)

`~/workspace/makefun/judge-briefs.md` **belum punya seksi stocks-race**;
yang terdekat adalah §30 (pump sprint, program-scored) + pola BTC race.
Kriteria dari RULES.txt / competition.yaml, berurut:

1. **Net PnL race window** (final cash − 1.000 USDC, setelah semua fee,
   micro-USDC) — kunci ranking; tertinggi menang. Tanpa batas tanda: 50
   PnL tertinggi dibayar berapa pun tandanya.
2. **Dev gate** (syarat ikut race): net PnL dev > 0 setelah fee.
3. **Guardrail**: ≥ 20 trade + max DD ≤ 25% di race window, atau berada di
   bawah semua yang memenuhi bar (tanpa hadiah).
4. **Tie-break**: PnL sama persis → max drawdown lebih kecil → receipt
   lebih awal. Build cost tidak pernah memutus seri.
5. **Determinisme**: 2 eksekusi, action log byte-identik, atau unranked.
6. **Anti-duplikasi**: action log byte-identik dengan entry akun lain yang
   lebih dulu (≥ 1 fill) → tetap ranking tapi tanpa hadiah; snapshot
   identik dengan entry akun lain → ditolak.
7. Hadiah: $20/$11/$7/$5/$3, lalu $2 (6–14), $1 (15–50); total $100.
8. Pelajaran dari §30 judge-briefs (pump sprint, pola yang sama):
   dev PnL negatif = JANGAN submit; dev PnL − jam terbaik harus tetap > 0;
   pemenang memiramid + eksposur ~80%, bukan bleed fee pelan; coverage
   ≥ 0,95; deploy modal penuh.

Desain melawan kriteria itu: core mengejar PnL lewat swing multi-jam
(kriteria 1), pacer menjamin trade count (kriteria 3), LOO gate menjaga
edge tidak bertumpu satu jam (pelajaran §30), dan sizing 30%+20% memakai
modal hampir penuh saat tren (pelajaran §30).

## 3. Cara main entry TOP leaderboard (dibaca, TIDAK disalin)

### 3a. Stocks race — live dev board (1814 entry, dibaca 2 Des ~13:20 WIB)

| # | Handle | PnL dev | Trade | DD | Pola (dari judul entry) |
|---|--------|--------:|------:|---:|-------------------------|
| 1 | calm-condor-80 | +$99,00 | 250 | 0,25% | "Bold Photon" |
| 2 | silver-wren-35 | +$99,00 | 339 | 0,25% | exact-DP dev schedule + ER-gated dip/trend race engine |
| 3 | lucky-beacon-28 | +$98,30 | 236 | 0,25% | Pullback Ladder |
| 4 | darendra-razka | +$97,90 | 386 | 0,24% | Joint-DP dev + causal dip-ladder accumulator + 1-per-14-bar pacer |
| 5 | all-i | +$97,50 | 276 | 0,25% | exact-DP dev schedule + dip/trend race engine |
| 6–15 | (10 entry) | +$94,80–96,50 | 197–476 | 0,24–0,25% | DP dev schedule + trend-rider / dip-scalp / momentum rotation race engine |

Pola top entries: **dua mesin dalam satu bot** — (a) jadwal DP (dynamic
programming) eksak yang dihitung offline dari dev window yang sudah
dipublikasi, di-replay di fase dev (itulah yang memberi +$95–99 dengan DD
0,25% dan 200–476 trade); (b) race engine kausal terpisah untuk data race
yang belum terlihat (dip-buyer, trend-rider, momentum rotation, plus
"pacer" periodik untuk trade count). Semua top-15 berkumpul di +$95–99 —
mereka semua mendekati plafon DP yang sama.

### 3b. BTC race 24h — final resmi (5.976 entry, pola terdekat yang sudah selesai)

| # | Handle | PnL race | Trade | Pola |
|---|--------|--------:|------:|------|
| 1 | akedoge | +$38,27 | 2 | One-Ride Trend — DP-optimal dev schedule, single trend ride race |
| 2 | mikeytenji | +$30,58 | 3 | Pyramid Rider: small first tranche, add on confirmation |
| 3–8 | rias-gremory dkk. | +$28,25–30,25 | 2–20 | Rally/momentum rider, one big ride |
| House | momentum / buy-and-hold | +$19,96 / +$16,61 | 1 | baseline kit |

Pola pemenang BTC: **satu kali naik tren besar** (2–3 trade saja cukup di
sana karena guardrail-nya hanya ≥ 1 trade), piramid bertahap, dan jadwal DP
dev sebagai pemanis gerbang. Catatan: guardrail BTC (≥ 1 trade) ≠ stocks
(≥ 20 trade) — strategi "one-ride" 2-trade TIDAK BISA menang di sini.

### 3c. Di mana entry kita berbeda

- **Sengaja TIDAK memakai jadwal DP dev.** Bot ini satu strategi kausal
  untuk kedua jendela (dev +$14,74, LOO +$4,32 — lolos gerbang dengan
  margin, tanpa jadwal yang di-hardcode). Alasan: (i) gerbang hanya butuh
  PnL > 0, bukan +$99 — peringkat dev hanya menentukan prioritas live
  64 besar, bukan hadiah; (ii) jadwal DP membawa risiko tabrakan action
  log dengan entry lain yang menghitung optimum yang sama (tanpa hadiah
  bila identik) dan kerapuhan deteksi fase; (iii) satu kode kausal jauh
  lebih mudah diverifikasi deterministiknya. Trade-off yang disadari:
  peringkat dev kita (~+$15) jauh di bawah top-15 (+$95–99) — tidak
  masalah, karena hadiah hanya ditentukan PnL race window.
- **Core lebih lambat dari kebanyakan top-15** (Donchian 240/60 vs scalper
  200–476 trade): kami mengejar swing multi-jam, bukan noise menitan —
  backtest membuktikan varian cepat semuanya merugi di dev window ini.
- **Pacer kami di aset yang berbeda dari core** (QQQX/SPYX vs NVDAX/TSLAX):
  top entries memakai pacer 1-per-14-bar; pacer kami 1-per-24-bar dengan
  target pace 36 trade dan maks 2 posisi mikro — fungsi sama (asuransi
  trade count), implementasi sendiri.
- **Pyramid seperti pemenang BTC #2** (tranche 30% + tambah 20% saat
  konfirmasi +0,3%) — dipinjam polanya, bukan kodenya.

## 4. Analisa dev window (1.440 bar, 1 Des 04:01 → 2 Des 04:00 UTC)

| Aset | Open→Close | Range hi-lo | σ/bar | Bar flat |
|------|----------:|----------:|------:|--------:|
| NVDAX | +0,21% | 5,80% | 9,4 bps | 238 |
| QQQX | +0,54% | 1,84% | 2,1 bps | 994 |
| SPYX | +0,22% | 0,86% | 1,4 bps | 774 |
| TSLAX | +1,33% | 3,39% | 5,0 bps | 533 |

- Buy-and-hold 250×4: **+$1,96** (4 trade) — lolos gerbang tapi gagal
  guardrail trade dan LOO −$5,93.
- Uang terkonsentrasi di beberapa jam: NVDAX jam-6 +1,94%, jam-22 −1,41%;
  TSLAX jam-12 +1,14%. Di luar jam-jam itu pasar chop yang menggerus
  42 bps per round trip.
- Plafon DP (per-aset, alokasi $250, posisi biner — referensi saja):
  NVDAX +$34,98, TSLAX +$12,99, QQQX +$5,88, SPYX +$1,84 → **+$55,70**.
  Top leaderboard (+$95–99) memakai joint-DP + laddering yang mengalokasi
  ulang modal antar aset; plafon kami bukan batas atas mutlak.
- QQQX/SPYX terlalu sepi (σ 1–2 bps << biaya 42 bps): semua varian core
  yang memperdagangkannya merugi ~$9.

## 5. Grid backtest (simulator offline, model fill = fee 10 + slippage 5 +
##    impact a/D per open depth; hasil di bawah ini)

| # | Varian | Net PnL | Trade | Max DD | LOO |
|---|--------|--------:|------:|-------:|----:|
| 1 | Buy-and-hold (referensi) | +$1,96 | 4 | 1,48% | −$5,93 |
| 2 | Rotation L24/P24/top3 (mirip house) | −$36,40 | 75 | 3,79% | −$43,90 |
| 3 | EMA cross 40/90 TP120 SL60 (semua aset) | −$11,09 | 28 | 1,67% | −$13,82 |
| 4 | EMA cross 20/60, 30/90, 60/120, 15/45 | −$8,48 s.d. −$17,77 | 24–35 | 1,4–2,0% | negatif |
| 5 | EMA movers saja (tanpa TP/SL) | −$0,65 s.d. −$36,73 | 14–40 | 2,2–4,1% | negatif |
| 6 | Donchian 30/15, 60/30, 120/60 (movers) | −$11,55 s.d. −$82,35 | 22–84 | 2,9–8,1% | negatif |
| 7 | Donchian 240/120 movers, alloc 50% | **+$13,08** | 8 | 1,25% | **+$2,19** |
| 8 | Dip-buy EMA120 (40–80 bps) | −$38,13 s.d. +$1,09 | 11–34 | 0,8–4,1% | negatif |
| 9 | Rotation L120–240 (panjang) | −$8,53 s.d. −$18,06 | 14–32 | 1,9–3,4% | negatif |
| 10 | Donchian 240/120 semua aset, alloc 25% | +$4,21 | 18 | 1,13% | −$2,13 |
| 11 | Donchian 240/60 semua aset, alloc 25% | +$5,60 | 20 | 0,94% | −$0,74 |
| 12 | Donchian 240/120 + scale-out TP1 | +$2,63 s.d. +$3,30 | 20–21 | 0,9% | negatif |
| 13 | Donchian pyramid (tambah tranche) | −$1,54 s.d. +$5,04 | 23–32 | 1,1% | negatif |
| 14 | **v1 core 240/60 30%+20% movers** | **+$15,19** | 11 | 1,07% | **+$4,76** |
| 15 | v1 core 240/120 / 240/90 | +$11,68 / +$14,40 | 11 | 1,1–1,3% | +$1,26 / +$3,97 |
| 16 | v1 core 200/100 / 280/140 | +$6,10 / +$6,34 | 17 / 9 | 1,4–1,6% | negatif |
| 17 | **v3 FINAL 240/60 + pacer (target 36)** | **+$14,74** | **36** | **1,07%** | **+$4,31** |
| 18 | v3 240/90 / 240/120 + pacer | +$13,96 / +$11,24 | 36 | 1,09–1,29% | +$3,53 / +$0,81 |
| 19 | v3 target 30 / 40, microAge 90 | +$14,82 / +$14,70 / +$14,74 | 30 / 39 / 36 | 1,07% | +$4,38 / +$4,25 / +$4,33 |

Keputusan: **varian #17** — Donchian 240/60, tranche 30% + 20% (tambah di
+0,3%), exit di low 60-bar, tanpa TP/SL; pacer $10 di QQQX/SPYX, maks 2
posisi, tiap 24 bar, target pace 36 trade, exit +1,0%/−0,6%/120 bar.
Plateau lebar: n_hi 240 dengan n_lo 60–90 dan target pace 30–40 semuanya
+$13,96–14,82 — edge berasal dari swing-nya, bukan konstanta tajam.
Pelajaran grid: semua strategi cepat (EMA/rotation/Donchian pendek/
mean-reversion) merugi — pasar ini trending dalam swing multi-jam, dan
biaya 42 bps membunuh chop. Satu bug ditemukan saat testing: posisi mikro
di aset core pernah memblokir entry core (~$3,50 hilang di jam-6) — pacer
kini HANYA di QQQX/SPYX, core HANYA di NVDAX/TSLAX.

## 6. Hasil grade-local resmi (kit, `--driver process --worktree`, 2 run)

```
net_pnl_quote_units : 14.749.444 micro-USDC = +$14,75 (return +1,475%)
trades              : 36 (core 11 + pacer 25), 0 rejected
max_drawdown        : 1,071%   (guardrail ≤ 25% — lolos, margin besar)
sharpe (per bar)    : 0,032
fees                : $3,88
net PnL at 2x fees  : +$10,86  (tetap positif bila fee digandakan)
90% bootstrap interval : -$0,83 .. +$30,39
per-symbol PnL      : NVDAX +$12,62 (3 trade), TSLAX +$2,57 (8 trade),
                      QQQX -$0,25 (13 trade), SPYX -$0,19 (12 trade)
guardrails          : trades_ok, drawdown_ok, compliant = true
action_log_sha256   : 4456b928c64284b1ddb22015e0710e379754d36adca6c8edc6eaba862c37c2df
result_sha256       : 2a7766325d255bef8299637d4e474f04cc0473cdd43dcec08072ab9f422196aa
l1 reproduced       : true
```

Hasil grade-local **persis sama** dengan backtest offline (+$14,74 vs
+$14,75 — selisih $0,01 dari pembulatan) — model fill offline sudah benar.
Pola PnL per jam: jam-6 +$10,42, jam-7 +$5,33, jam-12 +$5,47, jam-9
−$3,02, jam-13 −$2,65. **LOO = +$14,75 − $10,42 = +$4,32** (lolos gate
leave-one-hour-out). Dev gate kompetisi (PnL > 0) lolos dengan margin
$14,75.

## 7. Determinisme

- Dua run `grade-local` terpisah menghasilkan `action_log_sha256` yang
  **identik** (`4456b928…`), dan grade-local sendiri menjalankan bot 2x
  dengan log aksi yang harus cocok (l1 reproduced: true).
- Bot tidak membaca jam/env/random; satu-satunya input adalah bar + fills.
- Uji edge (stream protokol sintetis langsung ke main.ts):
  - 300 bar flat: exit 0, 300 reply, 10 order (pacer — sesuai desain).
  - Bar hilang (NVDAX tiap bar ke-7) + tren naik +0,1%/bar: exit 0,
    300 reply, tanpa stderr.
  - Crash −1% lalu recovery: exit 0, 300 reply, tanpa stderr.

## 8. Check resmi (`node cli/makefun.mjs check --worktree`)

- **Pass**: competition_open, snapshot (4 file, 35.356 byte), license_osi
  (MIT), entrypoint (main.ts → node22).
- **FAIL (expected, urusan langkah submit)**: `transcripts_present` —
  belum ada bundle transkrip (dibuat/dilampirkan di langkah submit oleh
  parent).
- 5 item "at submission" (repo_public, repo_owner, repo_created_after_open,
  commit_in_repo, duplicate_snapshot) — urusan langkah submit, bukan builder.

## 9. Risiko utama

1. **Regime change / satu swing.** Jam-6 (+$10,42) adalah 71% PnL dev.
   LOO tetap +$4,32, tapi bila race window tidak punya swing sebesar itu,
   bot bisa finis di sekitar $0–5 — tetap di atas buy-and-hold, tapi jauh
   dari top-50 race (yang kemungkinan besar memakai race engine serupa
   dengan DP-dev; lihat §3a).
2. **Trade count di race window.** Dev memberi 36 trade (11 core + 25
   pacer). Bila hari race sangat datar, core bisa 0–4 trade dan pacer
   (target pace 36, maks ~2 round trip per 120 bar) tetap mengangkat total
   ke ~25–30 — tapi ini bertumpu pada pacer, bukan core.
3. **Pacer di hari turun.** Micro-buy long-only di QQQX/SPYX yang turun
   merugi kecil per trade (~$0,10–0,20); total eksposur pacer dibatasi
   $20, jadi kerugiannya terbatas.
4. **NVDAX jam-22 dev −1,41% (overnight).** Bot long-only tidak bisa short;
   exit low-60-bar membatasi kerugian, tapi swing turun tajam di luar jam
   market tetap bisa memakan sebagian PnL core sebelum exit terpicu.
5. **Tidak ada jadwal DP dev** (keputusan sadar, §3c): peringkat dev
   ~+$15 vs top-15 +$95–99 — prioritas live 64 besar kemungkinan tidak
   didapat, tapi itu tidak memengaruhi hadiah (hanya grade resmi race).

## 10. File

- `main.ts` — bot (ditulis sendiri; tidak menyalin baseline — hanya shim SDK
  yang disalin byte-identik ke `vendor/`).
- `vendor/makefun-bars.ts` — salinan byte-identik `kit/sdk/makefun-bars.ts`
  (sha256 `9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8`).
- `LICENSE` — MIT. `README.md` — ringkasan. `BUILD_REPORT.md` — file ini.
- Skrip analisa/backtest (bukan bagian entry): `~/workspace/makefun/stocks-race-24h-dev/`
  (backtest.py, strat_test.py, strat2–6.py, grade-v1.json).

## 11. Langkah berikutnya (BUKAN builder — untuk parent/watcher)

1. Buat repo GitHub publik `financehubmanager/stocks-race-24h-bot`
   (setelah pembukaan 2 Des 11:00 WIB — sudah lewat) + `.makefun/owner.json`.
2. Push, bundle transkrip (sesi ini + parent), `check`, lalu submit via kit
   CLI sebelum deadline **3 Des 11:00 WIB**.
3. Tester independen + sim-judge vs top rank tetap wajib sebelum submit
   (aturan berdiri 2 Des 07:22 WIB) — untuk bounty program-scored ini
   "sim-judge" = evaluasi ulang angka di atas melawan referensi top rank
   (§3a): dev kita +$14,75 vs top dev +$99,00 — gap jujur: race engine
   kitalah yang harus bersaing, bukan angka dev.
