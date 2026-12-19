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
