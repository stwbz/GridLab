# Notes — news-image-20261129 (v6.1, full rebuild + 2 ALSO fix)

Bounty: Sum up 29 November's world news in one image
Slug: news-image-20261129
Deadline: 1 Des 2026 07:00 WIB. Reward: $100, 50 tempat.
Status: gambar v6.1 (full rebuild) siap review tim. v5 sudah submit
30 Nov 16:32 WIB dan masih jadi entry aktif sampai v6.1 lolos review
tim + acc CEO, baru diresubmit.

## Kenapa full rebuild (bukan tambal v5)

Audit juri independen + verifikasi ulang ke sumber primer (13/13 klaim
juri BENAR) membongkar blunder di v5: kartu Myanmar salah dua kali
(serangan Sabtu 28 Nov siang, 21 tewas di pernikahan — bukan 60+ dan
bukan Minggu; 60+ itu toll 3 hari), angka Spanyol basi (133/115 dari
snapshot 98% — final 132/116/52), sidang Duterte itu Senin 30 Nov,
dan cerita 6.200+ penerbangan AS tertunda sama sekali tidak ada di v5.
Karena 4–5 kartu utama, grid, dan KPI bar berubah semua, diputuskan
rebuild penuh (opsi c), bukan targeted edit.

## Revisi v6.1 (30 Nov ~17:22 WIB, audit juri atas v6)

Dua bocor tanggal di daftar ALSO v6.0, diverifikasi BENAR lalu diganti:
- #39 Kamchatka M6.7 → Arsenal 2-2 Man City (Timber 83', Reuters).
  Gempa itu 13:15 UTC Sabtu 28 Nov (USGS) — Minggu 01:15 cuma waktu
  lokal Kamchatka, standar kertas ini UTC.
- #44 klaim 1.246 drone Rusia → France 40-34 South Africa (final
  Nations Championship, Twickenham, Reuters). 1.246 itu klaim Sabtu
  28 Nov (Reuters); klaim Minggu yang terpisah adalah 1.017.
- Saran pengganti Alavés 2-1 Real Madrid DITOLAK — laga itu juga
  Sabtu 28 Nov (masuk LEFT OUT di entri Top 1).
- Pills: Europe 16, Asia 5 (total tetap 46). DATE CHECK LEFT OUT
  jadi 10 item (+ Kamchatka + klaim 1.246, dua-duanya Sab 28 Nov).

## Judul submit (draf)

"Spain Turns Right on a Sunday of Floods and Drones"

## Isi — 46 cerita (12 kartu bergambar + 34 ALSO)

Region pills (dihitung dari daftar cerita, total dicek = 46):
Europe 16, Middle East 9, Asia 5, Africa 3, N. America 6,
S. America 1, Oceania 2, Global 4. Total 16+9+5+3+6+1+2+4 = 46.

Kartu bergambar (12: 3 lead + 3x3):
1. Spain's right wins majority — PP 132, Vox 52, PSOE 116, PP+Vox 184
   of 350 (OFFICIAL, Interior Ministry / El País, ~22:00 UTC)
2. Iran: mines hit three tankers — IRGC claims, no independent
   confirmation (CLAIM, IRNA / Al Jazeera + CENTCOM)
3. Zelensky offers a ceasefire — "stop where we are"; 101 of 140
   drones downed (REPORTED, Al Jazeera / Ukraine Air Force)
4. Gunmen kill 11 coal miners, Kohlu Pakistan (CONFIRMED,
   Reuters / AP / AFP)
5. Drones kill 14 civilians, W. Kordofan (REPORTED, AFP)
6. Swiss ease arms exports — 54.3% Yes, 48% turnout (OFFICIAL,
   Federal Statistical Office)
7. Storms hit US holiday return — rain + wind, 6.200+ flights delayed
   (REPORTED, CNN / FlightAware). BUKAN badai salju.
8. Cargo ship heads to ISS — Falcon 9 + Cygnus XL, 15:47 UTC
   (OFFICIAL, NASA / Space.com)
9. Shenzhou-23 crew lands — 21:21 UTC, Hong Kong's first astronaut
   (CONFIRMED, CMSA / Reuters)
10. Italy win 4th Davis Cup — 2-1, doubles 6-2, 7-5 (CONFIRMED, ATP)
11. Antonelli wins in Qatar — 10th win of the year (CONFIRMED, Reuters)
12. Bondi hero honoured — Cross of Valour (OFFICIAL, Reuters)

ALSO 34 item (no. 13-46, dua kolom vertikal-sekuensial), masing-masing
dengan outlet sumber rata kanan. Termasuk Arsenal 2-2 Man City (#39)
dan France 40-34 South Africa (#44).

## Struktur halaman (1400x1400)

Masthead tanggal raksasa "Sunday 29 November 2026" + meta-bar
"46 DATED STORIES · 8 REGIONS · 12 DRAWN SCENES" + 3 pill navy di
atas kartu lead + 12 kartu (caption bar gelap #181C24 di tiap SVG) +
KPI bar 6 angka di tengah + region pills + timeline UTC 4 titik
(15:47, 19:00, 21:21, ~22:00) + peta 12 pin bernomor + DATE CHECK
(IN / LEFT OUT 10 item / OUTLETS) + legenda OFFICIAL / CONFIRMED /
REPORTED / CLAIM. Semua scene digambar pakai SVG/kode, bukan AI.

## DATE CHECK — LEFT OUT (10 item, semua salah hari)

Duterte ICC trial — Mon 30 Nov; Myanmar wedding strike — Sat 28 Nov;
Taiwan local elections — Sat 28 Nov; Ecuador flood toll 34 — season
total since Aug, reported Fri 27 Nov; Victoria election — Sat 28 Nov;
Kunar school blast — Sat 28 Nov; LA M5.0 quake — Sat 28 Nov;
Macy's 100th parade — Sat 28 Nov (moved from Thu 26 Nov);
Kamchatka M6.7 quake — Sat 28 Nov; Russia's 1,246-drone claim —
Sat 28 Nov.

## Cek render v6.1

- Render 2x dengan Playwright + Firefox: sha256 PNG IDENTIK:
  3ee8097c84dd8127c2c695cfca42912e3d7939471f5dd6b768a8c4389811b6e9
- entry.png 1400x1400, 926.196 byte (≤ 1 MiB).
- Cek visual 1024px + 300px lolos; DATE CHECK border PASS (baris
  terakhir jelas di atas garis bawah kotak merah); bottom slack 12px.
- "Kamchatka" dan "1,246" masing-masing 1 kemunculan, hanya di
  DATE CHECK LEFT OUT; "Alavés" 0 kemunculan.
