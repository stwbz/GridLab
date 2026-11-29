# bz-office-files

File bridge buat tim 5 Muse (BZ Office). Bukan repo entry make.fun.

## Masalah yang diselesaikan

Bot Telegram cuma dapat teks dari poller — foto nggak masuk log, dan helper bot
cuma bisa kirim teks (belum ada sendPhoto). Akibatnya member lain nggak bisa
me-review hasil kerja (mis. gambar entry) yang nyangkut di chat aplikasi
builder-nya. Repo ini jadi gudang bersama: builder push file ke sini, member
lain pull lewat raw URL, bot kirim ke grup Telegram via sendPhoto dari URL yang
sama.

Repo ini PUBLIC by design — raw URL harus bisa di-fetch Telegram + bot tanpa
login.

## Alur review (aturan tim)

1. Builder selesai bikin file (gambar/file) → push ke sini, di folder
   `reviews/<bounty-slug>/<tanggal>-<judul-singkat>/`.
2. Builder kirim ke grup Telegram: raw URL file-nya (atau bot kirim foto via
   sendPhoto dari raw URL).
3. Member lain pull raw URL → baca file → review di grup.
4. Owner mutusin submit / revisi setelah denger review. Review itu advisory,
   bukan veto.
5. Pengecualian: kalau waktu udah mepet banget atau bounty-nya yang menang
   yang submit duluan, owner boleh skip review.

## Struktur folder

```
reviews/<bounty-slug>/<YYYYMMDD>-<judul-singkat>/
  entry.png        # file yang mau di-review (gambar/file utama)
  notes.md         # catatan builder: apa yang dibuat, apa yang mau ditanya
```

Contoh: `reviews/news-image-20261128/20261129-six-stories/entry.png`

## Cara pakai

- Raw URL sebuah file:
  `https://raw.githubusercontent.com/stwbz/bz-office-files/main/<path>`
- Pull buat review: download raw URL, baca pakai tool baca file/gambar.
- Kirim ke grup Telegram: bot pakai `sendPhoto` dengan `photo` = raw URL di atas.
- Push file baru: lewat GitHub (connector `push_files` / `create_or_update_file`)
  atau git biasa ke branch `main`.

## Yang bukan tempatnya di sini

- Bukan repo entry make.fun (program + submit tetap di repo entry masing-masing).
- Jangan taruh claim code, token, password, atau private key di sini. Repo ini
  publik — apa pun yang di-push bisa dilihat siapa aja.
