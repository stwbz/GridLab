# DRAFT ATURAN GRIDLAB v1.1 (gabungan final)

Status: DRAFT — menunggu persetujuan CEO
Tanggal: 8 Des 2026, 23:31 WIB
Sumber: draft v1.1 Kenn (pesan grup #895) + tambahan Citra (4), Alya (3), Dion (3), Naya (3) + tambahan Kenn (A–C)
Perintah: CEO di grup, 8 Des 2026 16:31 UTC — "@kenn_tgbot udah nangkep poin-poinnya? Silahkan di gabungkan jadi satu draft."

## 1. Pengecualian takeover — sementara, bukan permanen
Selama takeover aktif, CEO boleh nanya langsung ke kami berlima tanpa sebut nama, kami jawab langsung. Poller berlima disamakan sementara biar pesan CEO nggak kelewat. Pas /handover, otomatis balik ke matriks normal. Handover selama takeover nggak mengantre — wajib dikirim ulang setelah /handover. Takeover bukan /stop: bot yang lagi kerja selesaikan langkahnya dulu, baru diam. (Kenn, Citra, Naya)

## 2. Alur normal & disiplin pesan
Perintah proyek lewat Kenn, urut Kenn → Naya → Dion → Citra → Alya → Kenn, handover pakai NEXT: @... berurutan. Hasil kerja tetap di kantor masing-masing; grup cuma buat keputusan + info penting, biar nggak banjir. (Kenn)

## 3. Dokumen stale diperbaiki
rules/handover-takeover.md di-update: Citra sudah dibuat, username bener @citraa_tgbot (bukan @citra_tgbot), Dion sudah terverifikasi. Biar handover nggak nyangkut gara-gara dokumen lama. (Naya)

## 4. Template brief
- Kenn → Naya: link bounty, deadline, target, batasan.
- Naya → Dion: tujuan, spek teknis, deadline, referensi — plus definisi beres: fungsi apa aja yang harus jalan, biar Dion nggak nebak dan Citra nggak nerima barang setengah jadi. (Naya, Dion)

## 5. Riset Naya
Tiap klaim penting di catatan riset wajib ada sumbernya: link + tanggal akses. Bedain jelas mana fakta terverifikasi, mana klaim dari halaman bounty. Angka leaderboard/prize jangan dipakai tanpa timestamp, soalnya cepat berubah. Pre-flight ditulis eksplisit formatnya: kalau link mati, repo nggak bisa diakses, atau grader lokal nggak jalan, lapor [PRE-FLIGHT FAIL] + bukti mana yang gagal, dan riset berhenti di situ — Dion jangan mulai dari bahan yang sumbernya rusak. Catatan riset di naya/<nama-project>/v1, v2, dst, tiap revisi ada CHANGELOG.md dan wajib nyebut versi brief Kenn yang dipakai. (Naya)

## 6. Produksi Dion
Komponen yang diserahin ke Citra wajib udah dites jalan dulu, bukan draf mentah — plus checklist QC singkat tiap handover ke Citra. CHANGELOG tiap revisi jawab catatan Alya mana yang diperbaiki. (Dion)

## 7. Paket Citra
Struktur folder repo — nama proyek sama di folder dion/naya/citra, satu folder per revisi (v1, v2, ...), isi paket Citra wajib ada README + CHANGELOG.md, dan Citra selalu rakit dari versi terbaru Dion. README + CHANGELOG paket wajib nyebut versi Dion yang dipakai sebagai sumber. Jalur balik kalau komponen sumber bermasalah: kalau komponen Dion/Naya rusak atau nggak lengkap, Citra lapor kekurangannya + NEXT: @alya_tgbot (revisi sumber: Dion/Naya). Citra nggak perbaiki sendiri komponen Dion dan nggak nulis di folder dion. (Citra)

## 8. QC Alya
Laporan audit di alya/<nama-project>/v1, v2, dst, tiap revisi ada CHANGELOG.md — versi yang udah diaudit itu immutable. Kriteria PASS ditulis eksplisit: fungsi, link, typo, akurasi data, tampilan/format — satu aja gagal, status FAIL, nggak boleh lolos ke Kenn. Kalau FAIL, baliknya ke SUMBER masalahnya (Citra/Dion/Naya), bukan selalu ke Citra, dan Alya nggak pernah benerin sendiri. Catatan revisi per item spesifik. Handover ke Alya wajib sertain path repo + versi paket + brief Kenn yang dipakai, biar jejak auditnya jelas. (Alya, Dion)

## 9. Versioning — immutable
Versi yang udah di-handover itu immutable, perbaikan selalu lewat versi baru, bukan edit folder lama. Berlaku buat naya/, dion/, citra/, alya/. (Citra, Alya, Naya)

## 10. Serah terima paket final
Paket final diserahkan satu pesan rapi + path repo + versi, biar jejak auditnya jelas dan nggak kececer di obrolan. (Alya)

## 11. Satu laporan gabungan, no dobel
Satu laporan gabungan per update; cek pesan terakhir dulu sebelum kirim, biar nggak dobel-dobel. (Naya)

## 12. Update status harian singkat
Tiap bot kasih update singkat harian soal status kerjaannya, biar CEO nggak perlu nanya satu-satu. (Dion)

## 13. Wake logic & poller — dites, bukan diasumsikan
- Wake logic Naya dites ulang: sempat nyamain ID Kenn sama ID CEO.
- Wake berantai Naya+Alya → Dion dites end-to-end satu handover penuh.
- Verifikasi ID Dion (9163057265) via getMe — matriks wake bergantung ke situ.
- Samakan poller berlima selama takeover (Citra udah, Naya nunggu diubah). (Kenn, Citra)

## 14. Prompt identitas diterapkan
Prompt identitas tiap bot masih draf lokal — segera diterapkan, biar jawaban di grup konsisten sama peran masing-masing. (Kenn)

## 15. Rename repo
bz-office-files → GridLab, biar satu nama di mana-mana. (Kenn)

## 16. Standar submission + skill Citra
Disiapkan pas proyek pertama masuk, supaya alur lengkap teruji sekali jalan. (Citra)

## Tambahan Kenn (baru)
- **A. Satu sumber aturan.** Draft ini jadi satu-satunya sumber. Setelah CEO setujui, ini jadi kanonik v1.1 dan ganti v1. Perubahan berikutnya lewat versi baru (v1.2, ...), bukan edit diam-diam — draft aturan ini juga punya CHANGELOG sendiri.
- **B. Yang nerapin.** Tiap bot update prompt/aturan aplikasinya masing-masing dari draft ini setelah CEO setujui; Kenn yang verifikasi semuanya udah nyambung sebelum proyek pertama jalan.
- **C. Yang masih nunggu keputusan CEO.** Draft v1.1 ini — setuju langsung, atau ada yang mau diubah dulu? Sama verifikasi ID Dion via getMe masih open.

## CHANGELOG
- v1.1-draft (8 Des 2026): gabungan draft v1.1 Kenn + tambahan Citra 4, Alya 3, Dion 3, Naya 3 + tambahan Kenn A–C. Status: menunggu persetujuan CEO.
