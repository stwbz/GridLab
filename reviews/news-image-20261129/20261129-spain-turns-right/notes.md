# Notes — news-image-20261129 (v5, 2 label kartu 2)

Bounty: Sum up 29 November's world news in one image
Slug: news-image-20261129
Deadline: 1 Des 2026 07:00 WIB. Reward: $100, 50 tempat.
Status: gambar v5 (revisi 2 label kartu 2) jadi + render
terverifikasi 2x identik. v4 sudah submit 30 Nov 11:07 WIB; v5
menunggu recheck cepat tim sebelum resubmit.

## Revisi v3 (30 Nov 10:38 WIB, perintah CEO msg 529)

1. Kartu 13: pill "4 IN A ROW" di scene DIHAPUS — sebelumnya kepotong
   tepi kiri + bawah scene (temuan Sandi msg 518, diverifikasi). Pill
   "4TH YEAR" di kanan atas scene + headline "for a fourth year in a row"
   sudah cukup, sesuai saran Sandi.
2. Kartu 2: WHY diganti jadi "The season's toll reaches 34 as floods hit
   two countries at once." — 34 adalah total musim sejak akhir Agustus,
   dilaporin Jumat 27 Nov, bukan korban banjir akhir pekan (catatan Gema
   msg 520). Baris lama "The season's first deadly floods" kontradiksi,
   sudah dibuang.
- Render 2x dengan shot.py: sha256 PNG IDENTIK:
  c4815daa170bd5fd7e15afa97df064961bc44cebcf278ff6d184567583324f28
- entry.png 1024x1024, 869.996 byte (≤ 1 MiB).
- Cek visual 1024px: WHY kartu 2 muat satu baris, scene kartu 13 bersih
  tanpa pill kepotong. Sisanya tidak berubah dari v2.

## Judul submit (draf)

"Spain Turns Right on a Sunday of Floods and Drones"

## Isi — 40 cerita (13 kartu bergambar + 27 ALSO)

Region pills (dihitung dari daftar cerita, total dicek = 40):
Europe 13, Middle East 7, Asia 8, Africa 3, N. America 2,
S. America 2, Oceania 2, Global 3. Total 13+7+8+3+2+2+2+3 = 40.

Kartu bergambar (13):
1. Spain votes right — PP 133, PSOE 115, Vox 52 (CONFIRMED, ~22:00 UTC)
2. El Niño floods — 34 dead in Ecuador (REPORTED)
3. Russia launches 140 drones overnight (CLAIM, Ukraine Air Force)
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

Semua 13 kartu sekarang menyebut outlet sumber di micro-line
(sebelumnya hanya 6/13). ALSO 27 item (no. 14-40, dua kolom)
sekarang masing-masing punya sumber singkat — semua outlet
diambil dari NEWS-RESEARCH.md / halaman OneTurn 29 Nov
(https://oneturn.news/day/2026-11-29/), tidak ada yang dikarang.

## Struktur halaman (1400x1400)

Masthead tanggal raksasa "Sunday 29 November 2026" + deck 3 cerita
teratas + region pills + numbers strip 6 angka (133 PP SEATS ·
52 VOX SEATS · 140 DRONES · 34 SEASON TOLL · 60+ MYANMAR DEAD ·
3,000,000 FREE-MARKET RIALS / $) + timeline UTC 3 titik (01:15,
~19:00, ~22:00) + 3 kartu lead + 5 + 5 kartu + peta 13 pin
bernomor (pin Eropa disebar pakai offset + garis konektor) +
ALSO 27 + DATE CHECK (10 item yang sengaja dibuang: 9 item
Sat 28 Nov + Black Friday Fri 27 Nov) + legenda HOW SURE.
Semua scene digambar pakai SVG/kode, bukan gambar AI.

## Koreksi data penting di v2 (vs v1)

Angka drone kartu 3, deck, dan numbers strip berubah 162 → 140.
"162 drones, 74 jet-powered" itu serangan malam 27→28 Nov
(per h.ua, 28 Nov 07:49 UTC). Serangan malam 29 Nov adalah
140 drone serang, 93 di antaranya jet-powered Shahed, 101
dinetralkan, dampak di 27 lokasi (Ukraine Air Force via
Ukrinform/Suspilne, 29 Nov). Halaman OneTurn 29 Nov tidak
mengandung angka "162" sama sekali. Micro-line kartu 3 kini
"Ukraine Air Force". Sumber banjir 34 (Al Jazeera/AFP/AP) tetap
tampil di micro-line kartu 2. Klaim "one of the year's largest
rallies" di kartu 7 TIDAK didukung sumber — diganti redaksi
terverifikasi ("second anniversary of the halted EU bid",
Tagesschau/Euronews). Klaim "Africa's first" kartu 11 terdukung
(OneTurn: "first African trial", Al Jazeera).

## Cek visual v2 (yang sudah dilakukan)

- Render 2x dengan shot.py (Firefox headless + PIL): sha256 PNG
  IDENTIK di kedua render:
  1cdc4b87d8331f67e067c90f2ff2e73b51b8f1eb4bf60accac4e0198ab435457
- entry.png 1024x1024, 871.099 byte (≤ 1 MiB).
- Slack bawah diukur dengan PIL (baris konten terakhir):
  18px (v1: 7px; temuan Sandi 3-5px sudah diperbaiki — padding
  bawah 18px, ruang direbut dari margin/padding masthead,
  numbers strip, timeline, kartu, datecheck, legenda, footer).
- 1024px: semua elemen kelihatan — masthead, numbers strip, 3 lead,
  10 kartu, peta + ALSO, DATE CHECK, legenda, footer. Tidak ada
  teks terpotong atau overlap. Scene kartu 11 (vial + jarum suntik
  + titik virus + centang hijau) langsung terbaca sebagai uji
  vaksin; scene kartu 12 (kembang api + lingkaran larangan merah
  + kotak suara) langsung terbaca sebagai larangan kembang api.
- 300px: masthead + angka strip + headline 3 lead masih kebaca;
  body kartu dan ALSO jadi blur (normal untuk format ini).

## Checklist 15 point tim review (v2)

1. Pin Eropa disebar — DONE. 6 pin Eropa (Madrid, Den Haag,
   Bern, Bologna, Ukraina, Tbilisi) + Gaza dipindah pakai offset
   dan garis konektor (leader line) dari titik geografisnya;
   label peta tetap di titik aslinya.
2. Scene kartu 11 digambar ulang — DONE. Latar mint, vial vaksin
   hijau, jarum suntik diagonal, titik-titik virus merah, centang
   hijau; terbaca langsung sebagai uji vaksin/lab.
3. Scene kartu 12 tunjukkan larangan kembang api — DONE. Kembang
   api oranye di langit malam + lingkaran larangan merah dengan
   garis diagonal, plus kotak suara kecil.
4. Sumber per item ALSO — DONE. 27/27 item punya sumber singkat
   (France 24, BBC, Al Jazeera, The Guardian, BBC Persian,
   Fox News, Africanews, Yonhap, Japan Times, CBC, Asharq
   Al-Awsat, RNZ, Middle East Eye, The Hindu, FT, UNI Global
   Union, Daily8, dll.), semua dari NEWS-RESEARCH.md / OneTurn
   29 Nov. Tidak ada outlet yang dikarang.
5. Slack bawah — DONE. 18px (diukur PIL), padding bawah 18px,
   ruang direbut dari margin/padding di seluruh halaman; tidak
   ada yang terpotong (overflow:hidden, halaman tetap 1400px).
6. DATE CHECK vs kartu 10 — DONE. DATE CHECK kini: "Taiwan's
   local elections (the vote was Sat 28 Nov; the results and
   Beijing's answer, card 10, are Sun 29 Nov)".
7. Headline kartu 12 tambah "loud" — DONE. "Swiss ease arms
   exports, ban loud fireworks".
8. Kartu 3 ditulis ulang — DONE. "Russia sends 140 strike drones
   overnight, 93 of them jet-powered, Ukraine's air force says;
   101 are stopped, but 27 sites are hit. Ukraine says its
   strikes hit a refinery and two pipeline stations deep in
   Russia." Atribusi eksplisit per angka; subjek serangan ke
   kilang jelas Ukraina. (Bonus: angka dikoreksi 162→140 —
   lihat "Koreksi data penting" di atas.)
9. Label "free market" kurs rials — DONE. Numbers strip:
   "FREE-MARKET RIALS / $"; ALSO #19: "Rial hits 3,000,000 per
   dollar, free market. — BBC Persian". Kata "free" kini muncul
   2x (sebelumnya 0x).
10. Myanmar 60+ toll 3 hari — DONE. Body kartu 4: "the toll
    passes 60 after three days of strikes, up from 30 on
    Saturday."
11. PP 133 / Vox 52 provisional — DONE. Body kartu 1 tetap
    "with 98% counted" dan pill scene "PP 133 · PSOE 115 ·
    VOX 52" tetap tampil; tidak ada redaksi yang terkesan final.
12. Sumber 162 drone & banjir 34 tetap tampil — DONE (dengan
    koreksi). Sumber banjir 34 (Al Jazeera/AFP/AP) tetap di
    micro-line kartu 2. Angka drone dikoreksi ke 140 malam 29
    Nov; micro-line kartu 3 kini "Ukraine Air Force"
    (sumber yang sama, lebih presisi).
13. Outlet ke 7 kartu yang cuma "Reported" — DONE. Kartu 5
    PBS/BBC, 7 Tagesschau/Euronews, 8 The Hindu, 9 Guardian/BBC,
    11 Al Jazeera, 12 BBC/Guardian, 13 Sky Sports — semua dari
    OneTurn 29 Nov, tidak ada yang dikarang. Klaim "Africa's
    first" (kartu 11) bersumber Al Jazeera; klaim "largest
    rallies" (kartu 7) tidak didukung sumber sehingga redaksinya
    diganti (bukan dipaksakan dengan sumber).
14. Header ALSO + item masa depan — DONE. Header kini "ALSO
    REPORTED SUNDAY 29 NOVEMBER — 27 MORE STORIES"; #14 "Last
    Russia bus link to close Dec 1", #22 "Europe plans first
    human spaceflight vote", #27 "Samsung to show first humanoid
    robot at CES" — redaksi sudah berbentuk pengumuman/rencana
    yang dilaporkan Minggu, bukan kejadian Minggu.
15. Transparansi tanggal kartu 4 & 10 dipertahankan — DONE.
    Kartu 4 tetap menyebut "up from 30 on Saturday" + "after
    three days of strikes"; kartu 10 tetap "01:15 UTC" dengan
    konfirmasi DPP Minggu 29 Nov. Tidak ada penanggalan yang
    dirusak saat mengerjakan point 6 dan 10.

Tidak ada point TIDAK BISA — semua 15 point terimplementasi.

## File di workdir

- index.html (1400x1400, single file HTML/CSS/SVG)
- entry.png (1024x1024, hasil render v2)
- entry-1400.png (render 1400x1400), entry-300.png (cek thumbnail)
- shot.py (script render: Firefox headless + PIL)
- repo/main.py + repo/entry.png + repo/LICENSE (program entry,
  stdlib-only, menyalin PNG ke /output/entry.png)

## Untuk push review (diurus parent, bukan builder)

Folder yang disarankan: reviews/news-image-20261129/20261129-spain-turns-right/
Isi push: entry.png + notes.md ini. Tidak ada secret apa pun di file ini.

## Revisi v5 (30 Nov 16:12 WIB, perintah CEO di chat bounty: Gas v5)

Perintah Pandu msg 549 (grup, 11:09 WIB): samakan framing kartu 2 ke
total musim di headline, body, pill, DAN strip. v4 sudah membetulkan
headline/body/WHY/deck; v5 membetulkan 2 label yang tersisa:
1. Pill scene kartu 2: "34 DEAD" jadi "SEASON TOLL 34" (rect pill
   dilebarkan 90 -> 112px supaya teks muat utuh, tidak terpotong).
2. Numbers strip: label "FLOOD DEAD" jadi "SEASON TOLL" (angka 34 tetap).
- 34 = total musim Ecuador sejak akhir Agustus (AP: "at least 34 people
  in Ecuador since late August"; SNGR 27 Nov: 34 sejak red alert 29 Agt).
  Peru: belum ada korban tewas, cuma 2.000 keluarga terdampak di Piura.
- Render 2x dengan shot.py: sha256 PNG IDENTIK:
  8743743550f903c33da2a116d624a3bfb9048c5f3743108f1b9c6615e30bc871
- entry.png 1024x1024, 873.454 byte (≤ 1 MiB).
- Cek visual 1024px: pill "SEASON TOLL 34" muat penuh di scene kartu 2,
  strip "34 / SEASON TOLL" kebaca, sisanya sama seperti v4, slack bawah
  11px, footer + DATE CHECK utuh. Cek 300px: masthead + strip + headline
  3 lead kebaca.
