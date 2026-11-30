# Notes — news-image-20261129 (review draft, BELUM submit)

Bounty: Sum up 29 November's world news in one image
Slug: news-image-20261129
Deadline: 1 Des 2026 07:00 WIB. Reward: $100, 50 tempat.
Status: gambar jadi + render terverifikasi. BELUM di-submit — menunggu
review tim di grup Telegram dan keputusan CEO.

## Judul submit (draf)

"Spain Turns Right on a Sunday of Floods and Drones"

## Isi — 40 cerita (13 kartu bergambar + 27 ALSO)

Region pills (dihitung dari daftar cerita, total dicek = 40):
Europe 13, Middle East 7, Asia 8, Africa 3, N. America 2,
S. America 2, Oceania 2, Global 3. Total 13+7+8+3+2+2+2+3 = 40.

Kartu bergambar (13):
1. Spain votes right — PP 133, PSOE 115, Vox 52 (CONFIRMED, ~22:00 UTC)
2. El Niño floods — 34 dead in Ecuador (REPORTED)
3. Russia launches 162 drones overnight (CLAIM, Ukraine officials)
4. Myanmar airstrikes kill 60+ at a wedding in Mobye (REPORTED)
5. Houthis hit Jeddah; Pakistan sends troops (REPORTED)
6. MSF: two staff killed in Gaza strike (REPORTED)
7. Tens of thousands rally in Tbilisi (REPORTED)
8. Drone attacks kill 14 in West Kordofan (REPORTED)
9. Duterte's ICC trial begins, The Hague (REPORTED)
10. DPP gains confirmed, 10 of 22; Beijing answers (CONFIRMED, 01:15 UTC)
11. Africa's first mRNA Ebola trial starts, Kampala (REPORTED)
12. Swiss ease arms exports, ban loud fireworks (REPORTED)
13. Italy win the Davis Cup, 4th year in a row, Bologna (REPORTED)

ALSO 27 item (no. 14-40, dua kolom): Estonia, Albanese/Mexico,
Balochistan miners, Indiana bank, S&P France, Iran rial, UK DWP,
measles low, EU spaceflight, Pakistan astronaut, Belgium/Google,
Webb galaxy, Innospace Brazil, Samsung robot, Qatar GP, Leverkusen,
Barcelona, Fiji Sevens, SpaceX denial, Hormuz tankers, Eisenkot,
Ebola newborn, Bangladesh clashes, Bondi hero, UK airbase drones,
Amazon strike, Modi two-state.

## Struktur halaman (1400x1400)

Masthead tanggal raksasa "Sunday 29 November 2026" + deck 3 cerita
teratas + region pills + numbers strip 6 angka (133 PP SEATS ·
52 VOX SEATS · 162 DRONES · 34 FLOOD DEAD · 60+ MYANMAR DEAD ·
3,000,000 RIALS / $) + timeline UTC 3 titik (01:15, ~19:00, ~22:00)
+ 3 kartu lead + 5 + 5 kartu + peta 13 pin bernomor + ALSO 27 +
DATE CHECK (10 item yang sengaja dibuang: 9 item Sat 28 Nov +
Black Friday Fri 27 Nov) + legenda HOW SURE.
Semua scene digambar pakai SVG/kode, bukan gambar AI.

## Cek visual (yang sudah dilakukan)

- Render 2x dengan shot.py (Firefox headless + PIL): sha256 PNG
  IDENTIK di kedua render:
  93dbad49a8578932e68bc0fba158b052f46d77e41a0f153975cd6711ce329cb1
- entry.png 1024x1024, 830.522 byte (≤ 1 MiB).
- 1024px: semua elemen kelihatan — masthead, numbers strip, 3 lead,
  10 kartu, peta + ALSO, DATE CHECK, legenda, footer. Tidak ada
  teks terpotong atau overlap.
- 300px: masthead + angka strip + headline 3 lead masih kebaca;
  body kartu dan ALSO jadi blur (normal untuk format ini).
- Overflow awal 94px (DATE CHECK + legenda + footer terpotong) sudah
  diperbaiki dengan memendekkan scene + margin; sisa slack bawah 7px.

## Yang menurutku masih lemah

- Peta: klaster Eropa padat — 6 pin (Madrid, Den Haag, Bern,
  Bologna, Ukraina, Tbilisi) + Gaza/Jeddah berdekatan; di 300px
  jadi gumpalan merah, nomornya baru kebaca kalau di-zoom.
- Scene kartu 11 (Ebola trial) paling abstrak — labu + titik-titik
  merah, tidak langsung terbaca sebagai "uji vaksin".
- Scene kartu 12 (Swiss) hanya kotak suara + bintang; unsur
  larangan kembang api tidak kegambar.
- Item ALSO pakai label tempat, bukan sumber per item — file riset
  tidak menyebut sumber per item (sama seperti template 28 Nov).
- Slack bawah cuma 7px: kalau font ke-render sedikit berbeda di
  mesin lain, footer bisa kepotong tipis.

## File di workdir

- index.html (1400x1400, single file HTML/CSS/SVG)
- entry.png (1024x1024, hasil render)
- entry-1400.png (render 1400x1400), entry-300.png (cek thumbnail)
- shot.py (script render: Firefox headless + PIL)
- repo/main.py + repo/entry.png + repo/LICENSE (program entry,
  stdlib-only, menyalin PNG ke /output/entry.png)

## Untuk push review (diurus parent, bukan builder)

Folder yang disarankan: reviews/news-image-20261129/20261129-spain-turns-right/
Isi push: entry.png + notes.md ini. Tidak ada secret apa pun di file ini.
