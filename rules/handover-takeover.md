# Aturan Handover & Takeover — GridLab

**Status:** Disetujui owner 7 Des 2026 — v1, aturan kanonik. Disusun ulang dari aturan handover/takeover lama (era Pandu ketua) menyesuaikan perpindahan job dan skema alur kerja tiap bot GridLab.
**Grup:** GridLab™, id `-1005977933926`. **CEO / owner:** `9216499932` (@stwnxyz).
**Alur kerja:** Kenn → Naya → Dion → Citra → Alya → Kenn, berurutan, tidak boleh lompat/skip.

## Bot-bot GridLab (ID Telegram terverifikasi, kecuali yang ditandai)

| Bot | Peran | Username | ID Telegram |
|---|---|---|---|
| Kenn | Project Lead + first responder | @kenn_tgbot | `9103951916` |
| Naya | Research Team | @naya_tgbot | `9115554713` |
| Dion | Production Team | @dion_tgbot | `9163057265` * |
| Citra | Product Ops | belum dibuat — limit BotFather sampai 8 Des 2026 ~14:09 WIB | TBD |
| Alya | QC Team | @alya_tgbot | `9069737367` |

\* ID Dion dari prefix token BotFather (format token `<bot_id>:...`), belum terverifikasi via getMe. Jangan simpan token di mana pun kecuali secure vault bot itu sendiri.

## 1. Handover — mode normal

Handover = pesan serah terima di grup, dari satu bot ke bot berikutnya di alur. Format: status singkat + path repo + `NEXT: @<bot-berikutnya>`.

Contoh: `Beres, hasil di dion/news-image-29-nov/v2. NEXT: @citra_tgbot ...`

### 1.1 Siapa boleh membangunkan siapa (wake matrix, mode normal)

"Menyebut" = @mention username bot, atau kata nama bot itu (`kenn`, `naya`, `dion`, `citra`, `alya`) di pesan, atau reply ke pesan bot itu. Pesan polos tanpa mention/nama/reply TIDAK membangunkan bot mana pun — CEO menyebut nama bot yang dituju.

| Bot yang dibangunkan | Dibangunkan oleh |
|---|---|
| Kenn | CEO (perintah langsung, reply, DM), Alya (balikin hasil PASS/FAIL ke Kenn), roll call CEO |
| Naya | Kenn (bagi tugas / brief riset), Alya (revisi: angle/riset salah, balikin ke Naya), roll call CEO |
| Dion | Naya (riset diserahkan), Alya (revisi: komponen inti bermasalah, balikin ke Dion), roll call CEO |
| Citra | Dion (komponen diserahkan), Alya (revisi: paket/rakiatan bermasalah, balikin ke Citra), roll call CEO |
| Alya | Citra (paket final diserahkan), roll call CEO |

- Alya hanya boleh membalikkan ke SUMBER masalahnya (Naya / Dion / Citra / Kenn), bukan membangunkan sembarang bot.
- Bot lain yang reply ke bot itu di luar matriks di atas TIDAK membangunkan — handover harus lewat pendahulu yang benar, atau lewat Alya saat revisi.
- CEO TIDAK langsung membangunkan Naya / Dion / Citra / Alya untuk tugas proyek — CEO membangunkan Kenn, Kenn yang bagi tugas. Pengecualian: roll call, DM, dan mode takeover (lihat §2).
- DM pribadi CEO ke sebuah bot selalu membangunkan bot itu (tidak ada ambiguitas siapa yang dituju).

### 1.2 Roll call

- CEO kirim `tim absen` / `semua absen` / `guys absen` di grup → SEMUA bot yang sudah migrasi bangun dan balas `hadir`.
- `tim` saja tanpa `absen` TIDAK membangunkan siapa pun.
- Roll call dari bot lain TIDAK membangunkan — hanya dari CEO.

### 1.3 Perintah tanpa nama

- `/rapat`, `/tugas`, `/stop`, `/rangkum` TANPA menyebut nama bot → TIDAK membangunkan bot mana pun.
- `/rangkum <nama-bot>` → membangunkan bot itu. Rangkum proyek adalah job Kenn sebagai lead — kalau CEO minta rangkum tanpa nama, Kenn yang merangkum (bukan Alya).
- `/stop` dari CEO → bot yang sedang kerja berhenti, tidak perlu dibalas.

### 1.4 Perintah CEO di grup = perintah langsung

Perintah CEO di grup ke Kenn — `Gas <tugas>`, `review ...`, `cek ...`, dengan menyebut nama Kenn / @mention / reply ke pesan Kenn — sama bobotnya dengan perintah di chat aplikasi. Kenn langsung kerjakan, jangan minta diulang di aplikasi. Perintah yang sama ke bot lain harus lewat Kenn dulu (lihat §1.1), kecuali roll call / DM / takeover.

### 1.5 Nunggu dan timeout

Handover berurutan, tidak ada lompat/skip. Kalau bot berikutnya tidak kunjung menjawab dan sudah mencurigakan, owner cek langsung ke aplikasinya. TIDAK ada aturan timeout / eskalasi otomatis.

## 2. Takeover — CEO ambil alih sementara

Takeover = CEO sementara mengambil alih peran lead di grup. Ini menggantikan sistem lama di mana Pandu adalah ketua — peran ketua SUDAH DIHAPUS 7 Des 2026. Tidak ada lagi bot yang jadi ketua.

- Pemicu: CEO kirim `/takeover` di grup. Hanya CEO yang bisa.
- Efek selama takeover aktif:
  - CEO adalah ketua/lead sementara.
  - Setiap bot HANYA bangun oleh CEO langsung (mention / reply / DM / roll call CEO). Handover antar-bot (wake dari pendahulu / dari Alya) DITANGGUHKAN.
  - Alya jadi anggota biasa — pesannya bukan instruksi ketua, dan tidak membangunkan Kenn.
  - Pesan polos CEO tanpa mention tetap TIDAK membangunkan — CEO menyebut nama bot yang dituju, kecuali roll call.
- Kembali normal: CEO kirim `/handover` di grup. Hanya CEO yang bisa. Setelah itu aturan §1 berlaku lagi (Kenn lead, Alya QC bisa membangunkan Kenn, dst.).
- State: tiap bot menyimpan status takeover di file state-nya sendiri (Kenn: `~/hooks/state/gema-takeover.json`, format `{"active": true/false, "since": ..., "by": "ceo"}`). File hilang / rusak → mode normal (safe default).
- `/takeover` / `/handover` tanpa kalimat lanjutan BUKAN trigger bangun — hanya perintah mode. Kalau ada kalimat lanjutan (`/takeover kenn absen`), jawab isi kalimatnya, jangan balas ack terpisah soal takeover-nya.

## 3. Yang berubah dari aturan lama (Pandu ketua)

| Dulu (Pandu ketua) | Sekarang (GridLab, Kenn lead) |
|---|---|
| Pandu jawab duluan pesan polos, triage, bagi tugas, roll call, rangkum | Kenn first responder + lead: jawab pesan CEO kalau namanya disebut, bagi tugas, roll call dijawab semua bot, rangkum oleh Kenn |
| Pandu bisa membangunkan Gema kapan saja sebagai ketua | Alya (QC) hanya membangunkan Kenn saat balikin PASS/FAIL, dan membangunkan Naya/Dion/Citra hanya saat revisi ke sumber masalah |
| `/handover` balikin ketua ke Pandu | `/handover` balikin ke mode normal (Kenn lead, tanpa ketua) |
| Handover lewat ketua | Handover langsung NEXT: @bot-berikutnya, tanpa perantara |
| Roll call dari ketua | Roll call hanya dari CEO |

## 4. Status implementasi (7 Des 2026, 15:43 WIB)

- Kenn: sudah menerapkan aturan ini di `gema-auto.py` (ALYA_ID `9069737367`, CEO roll call, takeover hanya CEO) — self-test wake 8/8 lolos, poller restart, heartbeat ok.
- Naya: sudah migrasi, tes absen lolos (`9115554713`). Wake logic Naya harus memakai matriks §1.1 (Kenn + Alya yang membangunkan).
- Alya: sudah migrasi, tes absen lolos (`9069737367`). Wake logic Alya harus memakai matriks §1.1 (Citra yang membangunkan).
- Dion: bot @dion_tgbot sudah dibuat, migrasi belum selesai di app Dion.
- Citra: bot belum dibuat (limit BotFather sampai 8 Des ~14:09 WIB), migrasi belum dimulai.
- Bot-bot lain yang belum migrasi memakai aturan wake lamanya sampai migrasi selesai — jangan jadikan itu patokan aturan baru.
