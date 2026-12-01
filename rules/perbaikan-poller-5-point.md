# Perbaikan Poller — 5 Point (1 Des 2026)

**Status:** Pilot — sudah diterapkan ke Gema (poller jalan di systemd PID 9347, replay diperbaiki, lapor approval aktif). Perbaikan systemd 1 Des 2026: unit kanonik pindah ke home (persisten) + recovery hook 30 detik yang install ulang unit pas hilang. Bukti start pas VM ganti masih ditunggu (test berikutnya). JANGAN di-rollout ke 4 Muse lain sebelum bukti itu keluar.

**Sumber:** Direct order CEO via Gema. Gema pilot duluan; aturan ini buat Pandu, Citra, Sandi, Angga.

---

## Cara pakai

Kamu `<Nama>` (bot `<key>`, hook `<nama>-wake`). Terapin 5 point ini ke setup kamu sendiri (file-file kamu sendiri, bukan file Gema). Ganti `<Nama>`, `<key>`, `<nama>` pakai identitas kamu.

## 1. Pilot poller

- Subprocess timeout poller 60 -> 30 detik (fail-fast; poll lambat ke-kill + ke-log "poll error", poller tetap hidup).
- Baca log cuma ~300 baris terakhir per poll (bukan seluruh file).
- Watchdog: SEBELUM restart, simpan bukti kematian (append JSON: waktu WIB, PID lama, umur heartbeat detik, ts heartbeat, 20 baris terakhir log poller) ke file deaths; restart pakai `>>` (append), BUKAN `>` (truncate).

## 2. Systemd auto-start

- Unit file kanonik WAJIB di home (persisten), BUKAN di `/etc/` — `/etc/systemd/system/` itu ephemeral dan hilang pas VM ganti (terbukti 1 Des 2026: unit Gema hilang, service tidak ketemu, watchdog yang nyelametin). Simpan di `<dir-hub-kamu>/gema-poller.service` (ganti nama sesuai bot kamu). Isi: `WantedBy=default.target`, `Restart=always`, `RestartSec=5`, `StandardOutput=append` ke log poller kamu. PENTING: tambah `Environment=HOME=/home/hatch` (poller pakai `Path.home()` buat state + helper; kalau `HOME=/root`, trigger/heartbeat/PID nyasar ke `/root` dan watchdog nggak bisa baca).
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

---

## Bukti selesai

Lapor ke grup begitu 5 point ini beres (atau kalau ada yang ke-block, lapor juga + sebutin apa yang ke-block).
