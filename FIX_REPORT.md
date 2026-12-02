# FIX REPORT — Cakrawala Stocks (stocks-race-24h-20261202-0400)

Fixer independen (subagent fixer, 2 Des 2026 ~22:30 WIB). Repo lokal
`~/workspace/makefun/stocks-race-24h-bot/`, kit
`~/workspace/makefun/stocks-race-24h-kit/`. Builder: subagent 2fb3ba22
(commit lokal `1232223`); tester: LAYAK SUBMIT (commit `5435c48`);
sim-judge: WORTH SUBMIT (vs top rank, kalah jauh di dev — diagnostik).
Parent sudah bundle + check: **14 passed / 1 failed — `thinking_revised`
FAIL** (main.ts ditulis sekali penuh, tidak pernah direvisi).

## Verdict: LAYAK SUBMIT (revisi terverifikasi)

Satu perbaikan genuine pada `main.ts`, terverifikasi 3× grade-local
independen (2 run teks + 1 run JSON): semua metrik penentu membaik atau
tetap, tidak ada regresi. `main.ts` kini direvisi lewat 3 pesan edit di
sesi fixer ini (konstanta + 2 blok komentar yang diperbarui ke angka
terverifikasi) — prasyarat `thinking_revised` terpenuhi di sisi file.

## 1. Masalah yang diperbaiki

`makefun check` (parent, bundle transcripts-stocks-race-24h.tar.gz):

```
FAIL  thinking_revised  no file takes its final content from 2 or more
      messages that write or edit it: the entrypoint main.ts takes its
      final content from 1 message that writes or edits it
```

Builder menulis `main.ts` sekali penuh dan tidak pernah merevisinya.
Perintah check: "Continue the same session: run the entry with the
kit's local grader, have the agent edit the code to improve it, then
bundle and submit again."

## 2. Perbaikan: PACE_TARGET 36 → 30 (satu-satunya perubahan logika)

**Alasan (terukur, bukan tebakan):** lapisan pacer adalah asuransi
trade-count yang MERUGI ~$0,45 per dev window (QQQX −$0,25 + SPYX
−$0,19). 6 round-trip mikro paling marjinal — yang hanya terpicu karena
target pace 36 menuntutnya — menghabiskan fee lebih besar dari nilainya.
Target 30 memangkas tepat 6 trade itu. 30 trade tetap 10 di atas
guardrail race ≥ 20 (margin 50%). Grid builder sendiri (BUILD_REPORT
§5 baris 19) sudah mengukur varian ini offline: target 30 → +$14,82 /
30 trade / LOO +$4,38 vs target 36 → +$14,74 / 36 trade / LOO +$4,31
— perbaikan ini BUKAN varian baru yang belum teruji, melainkan varian
yang sudah diukur builder dan tidak dipilih saat itu.

**Yang diubah di `main.ts` (edit, bukan tulis ulang):**
- `PACE_TARGET = 36` → `30`, plus komentar alasan + angka terukur.
- Komentar header "Full bot on dev" diperbarui ke angka terverifikasi
  hasil revisi (+$14,83 / 30 trade / LOO +$4,38).
- Komentar pacer: biaya lapisan ~$0,45 / 25 trade → ~$0,37 / 19 trade.

**Yang TIDAK diubah:** strategi core (Donchian 240/60, tranche
30%+20%, exit low-60) utuh; `vendor/makefun-bars.ts`, LICENSE, README,
`.makefun/owner.json` tidak disentuh; tanpa jadwal DP dev (keputusan
sadar builder/sim-judge — tidak diubah oleh fixer ini).

## 3. Verifikasi — grade-local independen (kit, `--driver process --worktree`)

| Metrik | Baseline v3 (sebelum) | Revisi fixer (sesudah) | Arah |
|---|---|---|---|
| Net PnL dev | +$14,749444 | **+$14,828559** | naik +$0,079 |
| Trades | 36 (core 11 + pacer 25) | **30 (core 11 + pacer 19)** | turun 6, tetap ≥ 20 |
| Max drawdown | 1,071% | **1,071%** | tetap |
| Sharpe (per bar) | 0,032478622 | **0,032633195** | naik tipis |
| Fees | $3,884973 | **$3,825091** | turun $0,060 |
| Net PnL 2x fees | +$10,847048 | **+$10,985982** | naik +$0,139 |
| 90% bootstrap interval | −$0,83 .. +$30,39 | **−$0,68 .. +$30,39** | batas bawah naik |
| Per-simbol | NVDAX +$12,62 (3), TSLAX +$2,57 (8), QQQX −$0,25 (13), SPYX −$0,19 (12) | NVDAX +$12,62 (3), TSLAX +$2,57 (8), QQQX −$0,21 (10), SPYX −$0,16 (9) | core identik; pacer rugi −$0,45 → −$0,37 |
| Jam terbaik (block 6) | +$10,424681 | +$10,446759 | — |
| **Leave-one-hour-out** | **+$4,324763** | **+$4,381800** | naik +$0,057, tetap > 0 |
| Guardrail | trades ok, drawdown ok, compliant | **trades ok, drawdown ok, compliant** | lolos |
| Rejected | 0 | 0 | tetap |
| action_log_sha256 | 4456b928c642…c2df | **43f9272a1a0b…be09** | berubah (wajar — trade berbeda) |
| L1 regrade | reproduced byte for byte | **reproduced byte for byte** | deterministik |

- **Baseline:** 1 run grade-local fixer (`/tmp/fixer-grade-baseline.txt`) —
  persis sama dengan builder + tester (+$14,749444, 36 trade, sha
  `4456b928…c2df`).
- **Revisi:** 3 run grade-local fixer — rev1 teks
  (`/tmp/fixer-grade-rev1.txt`), rev2 JSON (`/tmp/fixer-grade-rev2/`,
  per-block dipakai untuk hitung LOO di atas), rev3 teks setelah
  pembaruan komentar (`/tmp/fixer-grade-rev3.txt`). Ketiganya:
  +$14,828559, 30 trade, `action_log_sha256`
  `43f9272a1a0b7a060e844f631a716588bbc2eb132d702025804b71c22510be09`
  IDENTIK — deterministik lintas run terkonfirmasi (tiap grade-local
  sendiri menjalankan bot 2× secara internal).
- **Gerbang berdiri:** dev PnL +$14,83 > 0 — LOLOS; LOO +$4,38 > 0 —
  LOLOS; guardrail 30 trade ≥ 20, DD 1,07% ≤ 25% — LOLOS.

## 4. Catatan jujur (tidak berubah dari sim-judge)

- Perbaikan ini menaikkan dev PnL sebesar **+$0,08** — perbaikan
  genuine tapi kecil. Gap vs top rank dev tetap jauh (top-1 +$99,10;
  zona berbayar #50 +$95,20). Dev BUKAN penentu hadiah — hadiah hanya
  ditentukan PnL race window (belum terlihat) — dan sim-judge sudah
  memutuskan WORTH SUBMIT atas dasar itu. Fixer ini TIDAK mengubah
  ekspektasi race dan TIDAK membangun jadwal DP (di luar mandat satu
  putaran; sim-judge menolaknya dengan alasan tertulis).
- Komentar header `main.ts` kini memuat angka revisi terverifikasi;
  tidak ada angka yang dikutip tanpa sumber grade-local di atas.

## 5. Langkah berikutnya (BUKAN fixer — untuk parent/watcher)

1. Push file yang berubah (`main.ts` + FIX_REPORT.md ini) ke repo
   GitHub `financehubmanager/stocks-race-24h-bot` (PAT helper, seperti
   push sebelumnya) — catat remote commit SHA baru.
2. Re-bundle transkrip dengan sesi fixer ini ditambahkan (`--session`
   sesi ini + `--muse-usage` yang mencakup agent_id fixer ini dan
   parent-nya) + sesi-sesi sebelumnya, lalu `check` (target 14/0 —
   `thinking_revised` harus PASS sekarang).
3. Submit via kit CLI sebelum tutup **3 Des 2026 11:00 WIB**
   (04:00 UTC), dengan commit SHA yang ada di remote.

---
*Fixer: subagent independen, 2 Des 2026 ~22:30 WIB. Semua angka di atas
dari output grade-local yang saya jalankan sendiri (baseline + 3 run
revisi; file /tmp/fixer-grade-*.txt dan /tmp/fixer-grade-rev2/result.json).*
