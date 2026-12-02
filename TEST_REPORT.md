# TEST REPORT — Cakrawala Stocks (stocks-race-24h-20261202-0400)

Tester independen (subagent tester, 2 Des 2026 ~16:30 WIB). Repo lokal
`~/workspace/makefun/stocks-race-24h-bot/`, kit
`~/workspace/makefun/stocks-race-24h-kit/`. Builder: subagent 2fb3ba22,
selesai 13:23 WIB, commit lokal `1232223`.

## Verdict: LAYAK SUBMIT

Semua klaim builder terverifikasi ulang dari nol (3× grade-local independen
+ audit kode + uji edge sintetis + check kit + cek kuota). Tidak ada cacat
KRITIS atau SEDANG yang menghalangi submit. Dua catatan KECIL (pembulatan
dan hash lingkungan) di bawah — bukan cacat. Risiko strategi (konsentrasi
jam terbaik, tanpa jadwal DP) dicatat jujur di §7, bukan alasan menahan
submit: gerbang kompetisi hanya mensyaratkan dev PnL > 0 + guardrail.

## 1. Verifikasi git (klaim: commit lokal 1232223)

- `git log`: HEAD `1232223 Cakrawala Stocks: Donchian 240/60 + pacer ...`,
  hash penuh `123222324aa560bfa1f5163897239c2da986d376` — TERKONFIRMASI.
- `git status`: bersih sebelum pengujian (tidak ada perubahan tak-tercommit).

## 2. Grade-local independen — 3 run (`--driver process --worktree`)

| Metrik | Builder | Tester run 1 | Tester run 2 | Tester run 3 (teks) |
|---|---|---|---|---|
| Net PnL dev | +$14,75 | +$14,749444 | +$14,749444 | +$14,749444 |
| Trades | 36 | 36 | 36 | 36 |
| Max drawdown | 1,07% | 0,010713812 | 0,010713812 | 0,010713812 |
| Sharpe | 0,032 | 0,032478622 | sama | 0,032478622 |
| Fees | $3,88 | $3,884973 | sama | $3,884973 |
| Net PnL 2x fees | +$10,86 | +$10,847048 | sama | +$10,847048 |
| Bootstrap 90% | −$0,83..+$30,39 | −$0,834232..+$30,393156 | sama | sama |
| Rejected | 0 | 0 | 0 | 0 |
| action_log_sha256 | 4456b928…c2df | 4456b928c64284b1ddb22015e0710e379754d36adca6c8edc6eaba862c37c2df | IDENTIK | IDENTIK |
| L1 regrade | reproduced | — (JSON tak membawa field ini) | — | "reproduced byte for byte" |

- Per-simbol (run 1, cocok dengan builder): NVDAX +$12,623207 (3 trade),
  TSLAX +$2,573371 (8), QQQX −$0,253585 (13), SPYX −$0,193549 (12).
  Core = 3+8 = **11 trade**; pacer = 13+12 = **25 trade**; total 36 ✓.
- `status: finished`, `valid: true`, `error: null`, dataset_sha256
  `389cdc74…677f` (kit terverifikasi oleh grade-local sendiri).

## 3. Gerbang dev PnL > 0 dan leave-one-hour-out (aturan berdiri)

- Dev gate: +$14,749444 > 0 — **LOLOS** (margin $14,75).
- Per-block (per jam) dari grade-local: jam terbaik block 6 = +$10,424681.
- **LOO = 14,749444 − 10,424681 = +$4,324763 ≈ +$4,32 > 0 — LOLOS.**
  Hitung ulang independen dari `per_block` JSON, cocok dengan klaim builder
  (+$4,32) sampai sen. Edge TIDAK bertumpu pada satu jam.
- Guardrail dev: `trades_ok: true` (36 ≥ 20), `drawdown_ok: true`
  (1,07% ≤ 25%), `symbols_ok: true`, `compliant: true` — **LOLOS**.

## 4. Determinisme

- `action_log_sha256` IDENTIK di ketiga run grade-local independen saya
  (dan sama dengan yang builder laporkan). Setiap grade-local menjalankan
  bot 2× secara internal; run teks menegaskan "L1 regrade reproduced
  byte for byte".
- Kode: tidak ada `Date` / `Math.random` / `process.env` / `fetch` / akses
  file di `main.ts` (grep bersih; satu-satunya kemunculan kata-kata itu
  adalah komentar di shim vendor). Satu-satunya input: bar + fills.
- **Determinisme: TERKONFIRMASI.**

## 5. Kausalitas (tidak ada lookahead) — audit kode `main.ts`

- `hiOf`/`loOf`: loop `i = len−N−1 .. len−2` — hanya 240/60 bar SEBELUM
  bar berjalan; bar berjalan TIDAK termasuk. ✓
- `closeOf`: close bar batch berjalan (bar yang baru tutup — data sah). ✓
- Pacer: return 60-bar memakai close s.d. bar berjalan. ✓
- Tidak ada akses bar masa depan, jam, atau fase di mana pun. ✓
- Batas order: maks ~7 order/reply menurut alur kode (≤ 16 cap);
  grade-local: 0 rejected. `weightRoom()` + `min_notional` dipakai di
  setiap buy; sell memakai `held.qty` (posisi sendiri). ✓

## 6. Kit check resmi (`node cli/makefun.mjs check --kit . --repo … --worktree`)

- **Pass (4):** `competition_open`, `snapshot` (5 file, 51.266 byte),
  `license_osi` (MIT), `entrypoint` (main.ts → node22).
- **FAIL (1, expected — urusan langkah submit):** `transcripts_present`
  (belum ada bundle transkrip; dibuat di langkah submit oleh parent).
- Skip 14 (semua check transkrip lain, tanpa sesi untuk dibaca);
  5 "at submission" (repo_public, repo_owner, repo_created_after_open,
  commit_in_repo, duplicate_snapshot) — urusan langkah submit.
- Sama persis dengan laporan builder. ✓

## 7. Kuota submit (cek independen via CLI, 2 Des ~16:20 WIB)

- `can_submit: true`, day cap 6/6 tersisa, hard limit 40/40 tersisa,
  `entry_fee: null` (FREE). Cocok dengan klaim builder. ✓

## 8. Vendor shim

- `vendor/makefun-bars.ts` sha256
  `9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8`
  — IDENTIK byte-per-byte dengan `kit/sdk/makefun-bars.ts`. ✓
- `main.ts` hanya mengimpor shim itu; tidak ada `fs`/`require`/baca file.

## 9. Uji edge sintetis independen (mini-harness sendiri, `/tmp/tester_edge.py`)

Bot dijalankan langsung (`node main.ts`) dengan hello + 300 batch + done
sintetis; fills disimulasikan (buy terisi di open berikutnya, sell
mengosongkan posisi); akun kas/posisi dilacak.

| Skenario | Hasil |
|---|---|
| A. 300 bar flat (semua aset) | exit 0, 300/300 reply, seq cocok, 6 order, stderr 0 byte |
| A-ulang | exit 0, 300/300 reply — stream reply BYTE-IDENTIK dengan A (deterministik) |
| B. Tren naik +0,1%/bar + NVDAX hilang tiap bar ke-7 | exit 0, 300/300 reply, 10 order, stderr 0 byte |
| C. Crash −1% di bar 150 lalu recovery | exit 0, 300/300 reply, 7 order, stderr 0 byte |

Catatan: jumlah order skenario A saya (6) berbeda dari klaim builder (10)
karena pemodelan fill berbeda — harness saya mensimulasikan fills sehingga
slot pacer tetap terisi; harness builder tampaknya tanpa fills sehingga
pacer menembak ulang tiap 24 bar. Bukan cacat bot: sifat robustness yang
diuji (tidak crash, satu reply per batch, tanpa stderr, deterministik)
terkonfirmasi di kedua pemodelan.

## 10. Kriteria juri / penilaian (RULES.txt + competition.yaml)

`~/workspace/makefun/judge-briefs.md` **belum punya seksi stocks-race**
(terkonfirmasi — grep kosong; yang terdekat §30 pump sprint,
program-scored). Bounty ini program-scored, tanpa juri AI. Kriteria
berurut dari RULES.txt:

1. **Net PnL race window** — satu-satunya penentu ranking/hadiah.
   Tidak bisa dinilai dari dev (race window belum terlihat).
2. **Dev gate PnL > 0** — LOLOS (+$14,75).
3. **Guardrail race (≥ 20 trade, DD ≤ 25%)** — di dev: 36 trade, DD
   1,07% — LOLOS dengan margin besar. Di race, pacer (target pace 36)
   menjaga trade count bila core sepi.
4. **Tie-break (DD lebih kecil → receipt lebih awal)** — DD dev kecil
   (1,07%), menguntungkan bila seri.
5. **Determinisme byte-identik** — TERKONFIRMASI (§4).
6. **Anti-duplikasi** — strategi ditulis sendiri; tidak menyalin baseline
   (hanya shim SDK byte-identik di `vendor/`).

Penilaian jujur vs top rank (BUILD_REPORT §3a, diverifikasi klaimnya
masuk akal dari pola yang didokumentasikan): top dev +$95–99 memakai
jadwal DP dev eksak + race engine terpisah; entry ini +$14,75 dengan
satu strategi kausal. Gap dev besar — TAPI hadiah hanya ditentukan PnL
race window, dan peringkat dev hanya menentukan prioritas live 64 besar,
bukan hadiah. Keputusan tanpa-DP adalah keputusan sadar builder dengan
alasan tertulis (risiko tabrakan action log + kerapuhan deteksi fase).
Tidak ada perbaikan konkret yang bisa menutup gap itu tanpa mengganti
arsitektur menjadi DP-schedule — itu revisi besar di luar mandat tester,
dan gerbang sim-judge vs top rank tetap wajib sebelum submit (untuk
bounty program-scored ini: perbandingan angka di atas = sim-judge-nya).

## 11. Daftar cacat

### KRITIS — tidak ada.
### SEDANG — tidak ada.

### KECIL
1. **Pembulatan 2x-fee di BUILD_REPORT §6.** Tertulis "+$10,86";
   nilai eksak grade-local $10,847048 → **$10,85** (selisih $0,01).
   Immaterial; tidak memengaruhi gerbang apa pun. Bukti: §2 tabel di atas.
2. **`result_sha256` berbeda dari yang builder kutip.**
   Builder: `2a776632…`; grade-local saya: `c7a34eb09958…`.
   BUKAN cacat bot: output grade-local sendiri menjelaskan
   `result_sha256` mengikat versi harness/Node (server grader node
   v26.13.1 vs mesin ini v24.22.1; entry berjalan di image node 22.23.4
   yang dipin). Hash yang menentukan determinisme,
   `action_log_sha256`, IDENTIK di semua run. Tidak perlu tindakan.
3. **Catatan kit (bukan cacat entry):** CLI kit lokal (0420fb1a) berbeda
   dari yang disajikan situs saat ini (d1eb1abe), level sama 92. Grade
   berjalan normal; tidak ada tindakan yang diambil/diperlukan dari
   sisi tester.

## 12. Risiko (bukan cacat — dicatat untuk parent/sim-judge)

- **Konsentrasi:** jam terbaik (block 6, +$10,42) = 71% PnL dev.
  LOO tetap +$4,32, tapi bila race window tanpa swing sebesar itu,
  hasil bisa mendekati $0–5.
- **Ketidakpastian race:** interval bootstrap 90% dev mencakup −$0,83 —
  edge positif tapi tidak besar; race window belum terlihat.
- **Trade count race** bertumpu pada pacer bila hari race datar
  (core dev hanya 11 trade); pacer dibatasi $20 eksposur, kerugian
  per-trade kecil.

## 13. Langkah berikutnya (bukan tester)

1. Buat repo GitHub publik `financehubmanager/stocks-race-24h-bot` +
   `.makefun/owner.json`, push commit ini.
2. Bundle transkrip (builder + parent), `check`, lalu submit via kit CLI
   sebelum deadline **3 Des 2026 11:00 WIB**.
3. Gerbang sim-judge vs top rank sebelum submit (aturan berdiri 2 Des):
   untuk bounty program-scored ini perbandingan §10 di atas adalah
   bahan sim-judge-nya — skor jujur: dev kita +$14,75 vs top dev +$99,00.

---
*Tester: subagent tester independen, 2 Des 2026 ~16:30 WIB. Semua angka di
atas dihitung ulang dari output grade-local yang saya jalankan sendiri
(`/tmp/tester-grade1.json`, `/tmp/tester-grade2.json`,
`/tmp/tester-grade3.txt`) dan audit kode `main.ts`.*
