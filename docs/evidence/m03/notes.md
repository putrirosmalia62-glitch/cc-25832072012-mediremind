# Catatan Evidence M03

Tanggal pengambilan: 14-11-2026. Tidak ada password, private key, atau token pada berkas evidence.

## Berkas
| Berkas | Bukti |
|---|---|
| os.txt | Ubuntu Server 24.04 |
| resources.txt | CPU, RAM, disk |
| ufw.txt | UFW aktif, hanya OpenSSH dan 80/tcp |
| ports.txt | Gunicorn di 127.0.0.1:8000, Caddy di :80, sshd di :22 |
| service.txt | cc-m03.service active (running), enabled |
| health-internal.txt | /health lewat Gunicorn (127.0.0.1:8000) |
| health-public.txt | /health lewat Caddy (127.0.0.1:80) |

## Uji dari luar server
- Windows PowerShell: `curl.exe http://15.134.62.116/health` mengembalikan status ok (14-11-2026 sekitar 18:06 WIB).
- Windows PowerShell: `curl.exe -I http://15.134.62.116/` mengembalikan HTTP/1.1 200 OK dengan header `Via: 1.1 Caddy`.
- Browser laptop: halaman `/`, `/health`, dan `/api/info` tampil (screenshot disimpan lokal).
- Browser HP (Android, data seluler): halaman / tampil rapi (11-12-2026 12:46 WIB).

## Verifikasi keamanan
- sshd: permitrootlogin no, passwordauthentication no, kbdinteractiveauthentication no, allowusers cloudstudent.
- UFW: default deny incoming; allow 22/tcp dan 80/tcp.
- AWS Security Group: inbound TCP 22 dan 80.
- Backend loopback-only: 127.0.0.1:8000 (lihat ports.txt).

## Uji reboot (11-12-2026)
- `apt full-upgrade`, kernel 7.0.0-1014-aws diperbarui ke 7.0.0-1021-aws, lalu `sudo reboot`.
- Setelah reboot (uptime 3 menit): `cc-m03` dan `caddy` berstatus enabled dan active tanpa intervensi manual.
- `curl http://127.0.0.1/health` mengembalikan status ok; backend tetap di 127.0.0.1:8000.
- `/var/run/reboot-required` sudah tidak ada.
- `curl.exe http://15.134.62.116/health` dari Windows mengembalikan status ok.
