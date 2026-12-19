# nv-addon-audius — Audius

Addon NovarioN untuk katalog gratis **Audius**. Tanpa akun, tanpa kredensial.

## Yang dilakukan addon

- Mencari lewat `api.audius.co/v1/tracks/search` (`app_name` disetel ke `NovarioN`).
- Menyusun URL stream resmi: `/v1/tracks/{id}/stream`.
- **Memverifikasi header berkas teratas lewat `Range`**, sehingga label `MP3 320 kbps`
  atau `ID3`-non-lossless muncul dari pengukuran, bukan asumsi.

## Cara pakai

1. `cp config.example.json config.json`.
2. `./run.sh` atau `run.bat` (port default **8790**).
3. Periksa: `python3 selftest.py lofi` atau `curl http://127.0.0.1:8790/au-selftest`.
4. Tempel `http://<ip-lan>:8790/manifest.json` di **NovarioN → Pengaturan → Sumber**.

## Konfigurasi penting

| Kunci | Arti |
|---|---|
| `au_host` | Endpoint Audius (default `https://api.audius.co`) |
| `au_app_name` | Nama app yang dikirim ke Audius (default `NovarioN`) |
| `au_limit` | Hasil per pencarian (default 25) |
| `au_verify` | Jumlah kandidat yang diverifikasi header (default 2) |
| `au_timeout` | Timeout HTTP (default 8 s) |

## Batasan yang jujur

- Audius **mentranskode semua stream ke MP3**: tidak ada jalur lossless di sini.
  Kelas plafonnya `high`, dan rantai lossless NovarioN akan menolak berkas ini
  (sebagaimana mestinya).
- Kuota/rate limit Audius tidak diukur.
- Hak karya tetap pada kreatornya; addon hanya membangun ulang alamat stream resmi.

## Keamanan (v1.1.0)

- **Bind default `127.0.0.1`.** Addon hanya menerima koneksi dari komputer yang
  menjalankannya. Untuk memakai dari HP di jaringan rumah, ubah jadi
  `"host": "0.0.0.0"` di `config.json` (sadar risiko: perangkat lain di jaringan
  yang sama juga bisa memakai addon, aktifkan `token` bila jaringan tidak
  dipercaya).
- **Rute sensitif menuntut `token`** bila `token` diisi: `/search`, `/stream/{id}`,
  `/file/`, `/dav/`, `/raw/`, `/debug/`, `/stats`, `/rescan`, `/reindex`,
  `/health`, `/selftest`. Token dibandingkan dengan `hmac.compare_digest`.
  Cara utama: header `X-Addon-Token` atau `Authorization: Bearer <token>`.
  Parameter `?token=` tetap diterima demi kompatibilitas NovarioN (protokol
  addon hanya bisa menambah parameter query); matikan dengan
  `"allow_query_token": false`.
- **URL berkas tidak memuat token tetap.** `streamURL` yang dikirim ke NovarioN
  memakai tiket sementara (`?k=<exp>.<hmac>`, masa berlaku `ticket_minutes`),
  jadi token aktif tidak pernah muncul di URL yang tercatat di log/perantara.
- **Host header tidak dipercaya mentah.** `public_base` kosong + `Host` tidak
  berbentuk host/port yang sah -> addon memakai `127.0.0.1:<port>`.
  `X-Forwarded-Host` hanya dipakai bila `"trust_forwarded_host": true`.
- **Pesan galat tidak bocor.** HTTP 500 mengirim pesan generik; rincian hanya ke log.
- **`Content-Disposition` di-escape** (tanpa CR/LF/kutip liar).
- **Cache dibatasi**: `cache_max` entri + TTL (`cache_ttl_minutes`), entri terlama dibuang.
