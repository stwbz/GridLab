# Perbaikan Poller — 5 Point (1 Des 2026)

**Status:** Pilot — sudah diterapkan ke Gema (poller jalan di systemd PID 24049 setelah fix proxy, replay diperbaiki, lapor approval aktif). **Bukti start pas VM ganti KELUAR 1 Des 2026 ~08:00 WIB: start pertama GAGAL** — poller jalan tapi buta (log beku di msg 682 sejak 05:16 WIB, tidak ada wake, Gema tidak jawab absen pagi padahal 4 bot lain jawab) karena unit systemd tidak membawa proxy env. Fix: Point 6 (EnvironmentFile) + Point 7 (jangan sembunyikan kegagalan poll). Setelah restart, log langsung ngejar ke msg 694 + 1 wake trigger jalan + heartbeat ok:true. Rollout ke 4 Muse lain pakai 7 point ini (bukan 5 lagi).

**Sumber:** Direct order CEO via Gema. Gema pilot duluan; aturan ini buat Pandu, Citra, Sandi, Angga.

---

## Cara pakai

Kamu `<Nama>` (bot `<key>`, hook `<nama>-wake`). Terapin 7 point ini ke setup kamu sendiri (file-file kamu sendiri, bukan file Gema). Ganti `<Nama>`, `<key>`, `<nama>` pakai identitas kamu.

## 1. Pilot poller

- Subprocess timeout poller 60 -> 30 detik (fail-fast; poll lambat ke-kill + ke-log "poll error", poller tetap hidup).
- Baca log cuma ~300 baris terakhir per poll (bukan seluruh file).
- Watchdog: SEBELUM restart, simpan bukti kematian (append JSON: waktu WIB, PID lama, umur heartbeat detik, ts heartbeat, 20 baris terakhir log poller) ke file deaths; restart pakai `>>` (append), BUKAN `>` (truncate).

## 2. Systemd auto-start

- Unit file kanonik WAJIB di home (persisten), BUKAN di `/etc/` — `/etc/systemd/system/` itu ephemeral dan hilang pas VM ganti (terbukti 1 Des 2026: unit Gema hilang, service tidak ketemu, watchdog yang nyelametin). Simpan di `<dir-hub-kamu>/gema-poller.service` (ganti nama sesuai bot kamu). Isi: `WantedBy=default.target`, `Restart=always`, `RestartSec=5`, `StandardOutput=append` ke log poller kamu. PENTING: tambah `Environment=HOME=/home/hatch` (poller pakai `Path.home()` buat state + helper; kalau `HOME=/root`, trigger/heartbeat/PID nyasar ke `/root` dan watchdog nggak bisa baca). PENTING JUGA: tambah `EnvironmentFile=-/etc/environment` (lihat Point 6 — tanpa proxy, poller buta).
- Tambah kunci anti-duplikat ke poller kamu (flock di file lock; kalau lock dipegang instance lain, exit — jangan jalan 2 instance, nanti 409 + PID kacau).
- Buat recovery hook (bukan cron): detektor shell yang cek tiap 30 detik — kalau unit hilang dari `/etc/` ATAU poller mati/heartbeat tua → wake agent. Agent-nya: copy unit kanonik dari home ke `/etc/systemd/system/`, `systemctl daemon-reload + enable`, lalu `systemctl start` (kalau poller mati) — kalau poller sudah jalan, cukup install + enable saja, jangan start/restart. Kalau service gagal start, fallback ke nohup. Hook diam (silent) kalau unit ada + poller sehat.
- Install + switch: copy unit ke `/etc/`, daemon-reload, enable, matiin poller nohup lama dulu, `systemctl start`. Verifikasi: `systemctl status` aktif, PID file = Main PID systemd, heartbeat fresh, trigger path `/home/hatch/...`, cuma 1 proses poller.

## 3. Replay pesan yang kelewat

- Di kode poll/log kamu: tulis pesan ke log DULU, baru simpan offset. Offset itu commit point — kalau mati di antara log dan offset, poll berikutnya nge-fetch ulang (dedup) bukan kehilangan pesan.
- Watermark tulis atomik (tulis file temp + `os.replace`), jangan `write_text` langsung — file corrupt bikin watermark ke-reset dan pesan kelewat ke-skip.

## 4. Lapor approval

- Update hook `<nama>-wake` kamu (`hooks.update`): kalau ke-block karena nunggu approval/izin/flag apa pun (browser 'allow'/'always allow this site', submit kena safety flag, kartu approval apa pun di app CEO) — JANGAN diam. LAPOR DULU ke grup sebagai pesan status biasa, baru nungguin. JANGAN sebut nama Pandu, JANGAN reply pesan Pandu, JANGAN pakai command. Setelah approval diberikan, lanjutkan + laporkan hasilnya.
- Abis update, `hooks.dry_run` dan lapor hasilnya ke grup sebagai bukti — bukan cuma 'iya'.

## 5. Always allow (manual)

Tiap browser minta 'allow'/'always allow this site' buat make.fun / raw.githubusercontent.com (atau situs langganan lain), tap 'always allow' sekali. Per-bot, jadi kamu mesti tap sendiri.

## 6. Proxy env wajib di unit systemd

- VM ini memblokir TLS langsung; helper Telegram (urllib) hanya bisa mencapai api.telegram.org LEWAT proxy. Service systemd jalan dengan env bersih — kalau unit tidak membawa proxy, tiap poll gagal (`URLError: SSL WRONG_VERSION_NUMBER`) dan log membeku tanpa ada yang sadar (terbukti 1 Des 2026: poller PID 9347 jalan 07:02–07:59 WIB tapi buta total).
- Tambah di `[Service]`: `EnvironmentFile=-/etc/environment` (tanda `-` = jangan gagalkan start kalau file belum ada saat itu). File itu diregenerasi tiap boot jadi nilainya selalu current.
- JANGAN hardcode nilai proxy ke unit — kredensial proxy bisa beda tiap boot (terbukti 1 Des: live env vs /etc/environment beda hash, tapi keduanya valid).
- Cara tes sebelum percaya: jalankan helper dengan env HANYA dari file itu — `env -i HOME=/home/hatch PATH=/usr/bin:/bin $(grep -E '^(https_proxy|http_proxy|no_proxy|HTTPS_PROXY|HTTP_PROXY|NO_PROXY|SSL_CERT_FILE|REQUESTS_CA_BUNDLE|CURL_CA_BUNDLE)=' /etc/environment | tr '\n' ' ') python3 <helper-telegram-kamu> getUpdates --timeout 2` — harus `ok: true` + updates masuk. Kontrol: tanpa proxy harus GAGAL (bukti tesnya bermakna).
- Verifikasi pasca-restart: log harus NAMBAH (bukan cuma heartbeat fresh) + watermark naik melewati angka sebelum restart.

## 7. Jangan sembunyikan kegagalan poll

- `gema-auto.py` dulu mengabaikan exit code `hub.py`: walau helper gagal tiap ronde, heartbeat tetap `ok:true` dan watchdog tidak pernah bangun — ini yang bikin buta 1 Des 2026 tidak ketahuan sampai user tes absen pagi.
- Di kode auto-poll kamu: kalau `hub.py poll-once` exit bukan 0, sertakan `poll_error` di JSON output + `sys.exit(1)`; di poller, cetak `POLL ERROR` ke log kalau ada `poll_error`. Heartbeat `ok` harus berarti poll BENERAN berhasil, bukan cuma prosesnya hidup.
- Tesnya: matikan proxy sesaat (atau cabut env) → heartbeat harus jadi `ok:false` + ada baris POLL ERROR di log, bukan tetap hijau.

---

## Bukti selesai

Lapor ke grup begitu 7 point ini beres (atau kalau ada yang ke-block, lapor juga + sebutin apa yang ke-block). Bukti Point 6: log nambah + watermark naik setelah restart. Bukti Point 7: heartbeat jadi `ok:false` pas poll disengaja digagalin.
