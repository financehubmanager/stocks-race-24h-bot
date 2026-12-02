# SIM-JUDGE REPORT — Cakrawala Stocks (stocks-race-24h-20261202-0400)

**Tanggal:** 2 Des 2026 ~19:33 WIB (12:33 UTC). **Sim-judge:** subagent sim-judge
independen (bukan builder, bukan tester).
**Entry:** v1 pertama (tidak ada versi lama). **Tester:** LAYAK SUBMIT
(commit lokal `1232223`, lalu diverifikasi ulang commit `5435c48` — 0 KRITIS /
0 SEDANG, grade-local independen 3 run identik +$14,749444).

## Metode — sim-judge OBJEKTIF, tanpa panggilan model

Bounty ini **program-scored** (harness `bars-replay/v1`, scorer objektif —
TIDAK ada juri AI, TIDAK ada contact sheet / dossier yang dinilai). Maka
sim-judge diadaptasi seperti preseden **BTC Race 4h (run 22:07)**: duel
**objektif berbasis angka grade-local vs angka board resmi**, tanpa panggilan
Gemini/DeepSeek — tidak ada teks/gambar untuk diduelkan model, dan memanggil
model untuk menilai angka akan menambah noise, bukan sinyal.

Sumber referensi top rank: **live board bounty ini sendiri** (placements
`live`, skor terlihat) — `GET /api/competitions/stocks-race-24h-20261202-0400/leaderboard?view=performance`,
diambil 2 Des 19:33 WIB (3.049 entry ter-rank). Angka "+$99 top dev" dari
jadwal **TERVERIFIKASI dari API** (bukan dipakai mentah-mentah dari BUILD
REPORT): top-1 saat ini **koyan +$99,10**; tabel builder (~13:20 WIB,
calm-condor-80 #1 +$99,00) sudah bergeser — board bergerak sejak itu.
Referensi tersimpan di
`~/workspace/makefun/sim-judge/references/stocks-race-24h-top10.json`.
Tidak ada kode/teks/gambar entry lain yang dibaca atau disalin — hanya
angka metrik publik board.

Kriteria duel = urutan RULES.txt / competition.yaml (program-scored, tanpa
juri AI; `~/workspace/makefun/judge-briefs.md` terkonfirmasi TIDAK punya
seksi stocks-race):

1. Net PnL race window — satu-satunya penentu ranking/hadiah (belum
   terlihat; dev PnL dipakai sebagai proksi satu-satunya yang teramati).
2. Dev gate PnL > 0 (syarat ikut race).
3. Guardrail race: ≥ 20 trade + max DD ≤ 25%.
4. Tie-break: DD lebih kecil → receipt lebih awal.
5. Determinisme: action log byte-identik di 2 eksekusi.
6. Anti-duplikasi (strategi ditulis sendiri; hanya shim SDK byte-identik).

## DUEL vs TOP RANK (WAJIB) — entry kita vs top-1 dev board

| Kriteria (berurut) | Kita (Cakrawala Stocks) | Top-1: koyan "Kind Prism" | Hasil |
|---|---|---|---|
| 1. Net PnL dev (proksi race) | **+$14,75** (14.749.444 micro-USDC) | **+$99,10** (99.100.000) | **KALAH −$84,35** (−85,1%; kita hanya 14,9% dari top-1) |
| 2. Dev gate PnL > 0 | LOLOS (+$14,75) | LOLOS (+$99,10) | Seri (keduanya lolos) |
| 3a. Guardrail trade ≥ 20 | LOLOS (36 trade: core 11 + pacer 25) | LOLOS (329 trade) | Seri (keduanya lolos; top-1 9,1× lebih banyak) |
| 3b. Guardrail DD ≤ 25% | LOLOS (1,07%) | LOLOS (0,24%) | Seri (keduanya lolos) |
| 4. Tie-break DD | 1,07% | 0,24% | **KALAH** (DD kita 4,4× lebih besar; 1.933 entry punya DD lebih kecil) |
| 5. Determinisme | TERKONFIRMASI (action_log sha `4456b928…c2df` identik di 2 run builder + 3 run tester) | Tidak dapat diverifikasi dari board (field `reproduced: false` pada baris top-1 — artinya belum jelas, BUKAN bukti gagal) | Tidak diputuskan |
| 6. Sharpe (per bar) | 0,032 | 0,164 | **KALAH** (5,1× lebih rendah; peringkat Sharpe kita ~#1.027/3.049) |
| 7. PnL pada fee 2× (ketahanan biaya) | +$10,85 (tetap positif) | +$61,90 | **KALAH −$51,05** (tapi keduanya tetap positif) |
| 8. Leave-one-hour-out | **+$4,32 > 0 — LOLOS** (jam terbaik +$10,42 = 71% PnL; edge TIDAK bertumpu satu jam) | Tidak dapat dihitung (board tidak memublikasi PnL per jam) | Tidak diputuskan |

**Margin duel vs top rank: KALAH JAUH.** Pada skala sim-judge 1–5 ini setara
margin 5 — gap terbesar yang mungkin. Kriteria penentu: **(1) Net PnL**,
dengan **(6) Sharpe** dan **(7) ketahanan biaya** menguatkan arah yang sama.

### Konteks peringkat (dari board yang sama, 19:33 WIB)

- Peringkat dev kita bila ikut board hari ini: **~#830 dari 3.049**
  (829 entry ≥ +$14,75). Median board +$9,35 — kita di atas median, tapi
  jauh dari zona hadiah.
- **Batas zona hadiah (top 50 dibayar): #50 = +$95,20** (cicihandayani,
  317 trade, DD 0,24%, Sharpe 0,161, PnL 2× +$58,90).
  **Gap kita ke tempat berbayar terakhir: −$80,45.**
- #64 (prioritas live 64 besar): +$95,10. #100: +$94,10. #200: +$86,40.
  70 entry ≥ $95; 376 ≥ $50; 537 ≥ $20.
- Pola top-15: semuanya +$94,80–99,10, 197–476 trade, DD 0,24–0,25%,
  Sharpe ~0,16 — satu klaster rapat di plafon yang sama (jadwal DP dev
  eksak + race engine kausal terpisah, sesuai judul-judul entry mereka).
  Top-1 bahkan bukan yang terbaik di Sharpe (peringkat kolom 39) atau DD
  (peringkat kolom 238) — **PnL adalah satu-satunya kunci ranking**.
- Catatan jujur: **dev PnL BUKAN penentu hadiah** — hadiah hanya ditentukan
  PnL race window (3 Des 11:15 WIB → 4 Des 11:15 WIB, belum terlihat).
  Dev hanya proksi. Race engine top entries (dip/trend/rotation) juga
  kausal dan belum teruji di data race — sama seperti kita. Yang bisa
  dikatakan dari dev: mesin race kita (Donchian swing + pacer) menangkap
  ~15% dari edge dev klaster teratas, dan ekspektasi race kita menurut
  builder sendiri adalah $0–5 bila race window tanpa swing sebesar jam-6
  dev — jauh dari zona berbayar bila klaster teratas mengulang performa
  dev-nya di race.

### Konteks tambahan (bukan duel): final BTC Race 24h terpublikasi

Pemenang BTC 24h (#1 akedoge) menang race dengan **+$38,27 dari 2 trade**
(one-ride trend). Skala PnL race ≠ skala PnL dev — satu swing besar di
race window bisa mengubah segalanya, dan itu tidak bisa diprediksi dari
dev. Ini melemahkan, bukan menguatkan, keyakinan pada proksi dev: kalah
jauh di dev TIDAK membuktikan kalah di race, sama seperti menang di dev
tidak menjamin menang di race.

## Gerbang kelayakan — SEMUA LOLOS (terverifikasi tester, bukan klaim builder)

- Dev gate PnL > 0: **+$14,749444 — LOLOS** (margin $14,75).
- LOO: +$14,749444 − $10,424681 (jam terbaik) = **+$4,324763 — LOLOS**.
- Guardrail dev: 36 trade ≥ 20, DD 1,07% ≤ 25%, `compliant: true` — LOLOS.
- Determinisme: action_log identik di 5 run grade-local (2 builder + 3
  tester independen); tanpa `Date`/`random`/`env`/network di `main.ts`.
- Kuota (dicek ulang sim-judge 19:33 WIB via kit CLI):
  `can_submit: yes`, day 6/6 tersisa, hard limit 40/40, entry 0 dibuat,
  entry fee null (FREE).
- Check kit: pass `competition_open`, `snapshot`, `license_osi`,
  `entrypoint`; hanya `transcripts_present` yang FAIL (expected — urusan
  langkah submit).

## Opsi fixer yang dipertimbangkan — dan mengapa TIDAK ada yang konkret

Aturan gerbang mensyaratkan bila ITERASI LAGI, fixer harus punya brief
konkret yang terukur. Empat kandidat dipertimbangkan dan ditolak dengan
bukti (bukan asumsi):

1. **Bangun jadwal DP dev (joint-DP) seperti top-15** — terukur di dev
   (plafon per-aset builder sendiri +$55,70; joint-DP top ~+$95–99), TAPI:
   (a) itu rebuild arsitektur, bukan satu putaran fixer; (b) hanya
   memperbaiki peringkat DEV, yang tidak menentukan hadiah sama sekali;
   (c) menambah risiko tabrakan action log dengan entry lain yang
   menghitung optimum yang sama (tanpa hadiah bila identik) — risiko
   yang sudah dipertimbangkan builder dengan alasan tertulis; (d) efek
   pada PnL race = nol (race engine terpisah, tidak berubah).
2. **Tambah sleeve kausal kedua (dip-buy / rotation / momentum)** —
   builder sudah menguji keluarga-keluarga ini di grid 19 varian
   (dip-buy −$38 s.d. +$1,09; rotation −$36,40 / −$8,53 s.d. −$18,06;
   EMA cross −$8,48 s.d. −$17,77) — semuanya merugi di dev window.
   Mengulang varian yang sudah gagal bukan brief konkret.
3. **Tuning parameter di sekitar plateau** — varian #17/#18/#19 menunjukkan
   plateau datar +$13,96–14,82 (n_hi 240, n_lo 60–90, target pace 30–40).
   Tidak ada gain yang tersedia.
4. **Kurangi konsentrasi jam-6 (71% PnL)** — jam itu ADALAH edge-nya;
   membatasinya menurunkan dev PnL tanpa manfaat race yang terukur.

Kesimpulan: **tidak ada satu putaran fixer yang dapat memperbaiki metrik
penentu hadiah (PnL race) secara terukur.** Satu-satunya yang bisa
diperbaiki fixer adalah peringkat dev — metrik yang tidak dibayar.

## VERDICT: WORTH SUBMIT

**Lanjut ke repo → push → bundle → submit.** Alasan, berurut:

1. **Entry pertama — panel vs referensi bersifat diagnostik, bukan gerbang
   veto.** Skill sim-judge: bila TIDAK ada versi lama, panel hanya melawan
   referensi dan "verdictnya diagnostik, bukan gerbang". Tidak ada versi
   lama yang didominasi entry ini; tidak ada yang bisa dimenangkan dengan
   menahan submit.
2. **Gerbang TIDAK BOLEH membunuh entry yang sudah LAYAK SUBMIT menurut
   tester.** Tester independen: 0 KRITIS / 0 SEDANG, semua gerbang
   kelayakan lolos dengan margin (dev +$14,75, LOO +$4,32, guardrail,
   determinisme). Menahan submit karena kalah jauh di proksi dev akan
   melanggar aturan gerbang itu — proksi dev bukan penentu hadiah.
3. **Tidak ada brief fixer konkret** (lihat § di atas). Memaksakan satu
   putaran fixer tanpa perbaikan terukur hanya membakar waktu (~1 run
   watcher ≈ 3 jam dari sisa ~15,5 jam sampai tutup 3 Des 11:00 WIB)
   dan berisiko merusak entry yang determinismenya sudah terverifikasi
   5× identik — tanpa ekspektasi gain pada PnL race.
4. **Biaya submit ≈ nol, kuota melimpah:** FREE, `can_submit: yes`,
   day 6/6, hard 40/40, ini entry pertama di bounty ini. Tidak ada
   kuota yang terbuang sia-sia secara material.
5. **Ekspektasi jujur (bukan janji):** kalah jauh dari top rank di dev
   (gap −$84,35 vs top-1; −$80,45 dari zona berbayar #50) — kemungkinan
   besar finis di luar 50 besar berbayar. TAPI race window belum terlihat
   dan satu swing besar bisa mengubah segalanya (preseden BTC 24h: #1
   menang race dengan +$38,27 dari 2 trade). Entry ini lolos semua gerbang
   dan layak berada di race; itulah tepatnya fungsi gerbang dev.

**Yang WAJIB ditulis jujur di laporan ke user:** skor mock judge vs top
rank di atas — kalah jauh di dev (kita +$14,75 vs top-1 +$99,10, gap
−$84,35; peringkat dev ~#830/3.049; gap −$80,45 dari tempat berbayar
terakhir #50 +$95,20) — dan bahwa dev bukan penentu hadiah, jadi entry
tetap di-submit sebagai entry yang lolos gerbang dengan ekspektasi
realistis di luar zona berbayar.

## Langkah berikutnya (BUKAN sim-judge)

1. Buat repo GitHub publik `financehubmanager/stocks-race-24h-bot` +
   `.makefun/owner.json`, push commit lokal.
2. Bundle transkrip (builder + parent), `check`, submit via kit CLI
   sebelum **tutup 3 Des 2026 11:00 WIB** (04:00 UTC; sisa ~15,5 jam
   dari 19:33 WIB).
3. Tidak ada putaran fixer dari sim-judge ini; bila watcher/parent tetap
   menginginkan perbaikan, satu-satunya kandidat yang jujur adalah
   rebuild DP-schedule + race engine terpisah — di luar mandat satu
   putaran fixer dan tanpa jaminan perbaikan PnL race.

---
*Sim-judge: subagent independen, 2 Des 2026 19:33 WIB. 0 panggilan model
(program-scored — adaptasi objektif, preseden BTC Race 4h). Referensi top
rank: `~/workspace/makefun/sim-judge/references/stocks-race-24h-top10.json`
(board live, diambil 19:33 WIB). Angka entry kita dari BUILD_REPORT.md +
TEST_REPORT.md (grade-local 5 run identik, terverifikasi tester).*
