# Deployment Notes (M03)

Status per 14-11-2026. Seluruh bagian bertanda [x] sudah terverifikasi di server.

## Application Path
`/srv/cc-m03` (clone dari GitHub melalui alias SSH `github-m03` dengan deploy key khusus repository)

## Service
`cc-m03.service` (systemd, user `cloudstudent`, enabled). Gunicorn 1 worker, 2 thread.
File unit: `/etc/systemd/system/cc-m03.service`

## Backend
`127.0.0.1:8000` (loopback saja, tidak diekspos ke publik)

## Public Endpoint
- `http://15.134.62.116/`
- `http://15.134.62.116/health`

Caddy menerima koneksi di port 80 dan meneruskan ke backend (`/etc/caddy/Caddyfile`).

## Infrastruktur
| Item | Nilai |
|---|---|
| Provider | Amazon Web Services, EC2 |
| Instans | t3.micro (VPS-Ubuntu-PTI) |
| Region | Asia Pacific (Sydney), ap-southeast-2b |
| OS | Ubuntu Server 24.04.5 LTS |
| Kapasitas | 2 vCPU (nproc), RAM 909 MiB, swap 1 GB, disk 20 GB gp3 |
| IP publik | 15.134.62.116 (Elastic IP) |
| Domain | Belum ada (rencana M04) |

## Keamanan Dasar (selesai)
- [x] Akun administrasi non-root dibuat
- [x] SSH key-only (Ed25519), login password dinonaktifkan
- [x] Login root SSH dinonaktifkan
- [x] UFW aktif (OpenSSH dan 80/tcp)
- [x] AWS Security Group: hanya TCP 22 dan 80
- [x] Disk diperbesar dari 8 GiB ke 20 GiB (07-11-2026)
- [x] Backend Gunicorn hanya listen di 127.0.0.1:8000

## Aplikasi (selesai)
- [x] Flask + Gunicorn berjalan sebagai service systemd
- [x] Gunicorn hanya listen di 127.0.0.1:8000
- [x] Caddy reverse proxy di port 80
- [x] GET /health mengembalikan HTTP 200

## Update Procedure
```bash
cd /srv/cc-m03
git pull
source .venv/bin/activate
python -m pip install -r requirements.txt
sudo systemctl restart cc-m03
sudo systemctl status cc-m03 --no-pager
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1/health
```

## Perintah Verifikasi
```bash
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication"
sudo ufw status
sudo ss -ltnp
systemctl status cc-m03 --no-pager
nproc
free -h
df -h
```

## Uji Penerimaan AT-03
Status: PASS (14-11-2026).

```powershell
curl.exe http://15.134.62.116/health
curl.exe -I http://15.134.62.116/
```

Hasil: HTTP 200, header `Via: 1.1 Caddy` (request melewati Caddy sebelum Gunicorn).
Bukti disimpan di `docs/evidence/m03/`.

## Rollback
```bash
git log --oneline --decorate -10
git checkout m03
sudo systemctl restart cc-m03
git switch main
```
Backup dan restore database direncanakan pada M05.

## Troubleshooting Ringkas
| Gejala | Kandidat utama |
|---|---|
| SSH bisa, HTTP timeout | Security Group / UFW / Caddy |
| HTTP 502 | Gunicorn / aplikasi |
| `curl :8000` gagal | Gunicorn / Flask |
| `curl :8000` berhasil, `:80` gagal | Caddy |
| Aplikasi hilang setelah reboot | systemd enable / konfigurasi |

## Catatan
Tidak ada password, private key, atau token di dokumen ini.
