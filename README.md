# QEMU Desktop Explorer (QEMU di GitHub Actions)

Menjalankan VM **Debian 12 + XFCE** dengan [QEMU](https://github.com/qemu/qemu)
(versi apt) di GitHub runner — runner punya `/dev/kvm` jadi VM jalan dengan
akselerasi penuh — lalu mendesainnya (noVNC) ke browser via tunnel
Cloudflare gratis.

## Cara pakai

1. Buka tab **Actions** di repo ini → pilih **QEMU Desktop Explorer** → **Run workflow**.
2. Tunggu hingga langkah **"Boot VM, buka tunnel, pertahankan job"**
   mencetak URL (total ±5–10 menit: apt install, unduh image 334 MB,
   ekstrak kernel, boot VM + cloud-init di dalam guest).
3. Salin URL `https://xxx.trycloudflare.com?autoconnect=true&password=demo123`
   dari log job, job summary, atau file `vnc-url.txt` di repo:
   `gh api repos/ArchDityaa/qemu-desktop-explorer/contents/vnc-url.txt --jq .content`
   (isi base64 — decode untuk membaca URL-nya).
4. Buka URL itu di browser → tampilan desktop XFCE muncul dan bisa
   diklik/diketik langsung. Login VM: **demo / demo123** (autologin aktif).
5. **Cancel job** saat selesai. VM & disk otomatis dihapus saat job berakhir.

## Cara mengakses VNC secara manual (tanpa browser)

QEMU juga menyiarkan VNC mentah di port 5900 pada runner (tidak terekspos
ke internet). Jika butuh klien VNC asli, jalankan port-forward melalui
`gh` atau ganti langkah tunnel agar mengarahkan cloudflared ke
`tcp://localhost:5900`.

## Catatan

- Konsumsi kuota GitHub Actions: ~20–40 menit per sesi.
  Repo private = 2.000 menit/bulan gratis (akun Free).
- Password VNC (`demo123`) **wajib diubah** — tunnel cloudflared gratis
  bersifat publik, siapa pun dengan URL + password bisa mengakses VM.
- VM: 4 GB RAM, 2 vCPU, disk 16 GB. User `demo` punya sudo tanpa password.
- Batas job: 6 jam. Semua data VM tidak persisten antar-job.
- Fallback jika `/dev/kvm` tidak tersedia: edit `boot-vm.sh`
  (dibuat oleh langkah "Boot VM") — ganti `-machine accel=kvm -cpu host`
  menjadi `-machine accel=tcg` (emulator jadi sangat lambat).
- Image cloud Debian terbaru punya bug GRUB saat di-boot lewat QEMU
  (Debian bug #1111240). Workflow ini menghindarinya dengan
  mengekstrak `vmlinuz` + `initrd.img` dari image dan melakukan
  boot kernel langsung (`-kernel`/`-initrd`), melewati GRUB.
- Untuk distro lain: ganti URL qcow2 pada langkah "Siapkan disk &
  cloud-init" (image harus mendukung cloud-init agar autologin &
  package install otomatis bekerja).
- Ubuntu 24.04 memasang noVNC sebagai `vnc.html` (tanpa
  `index.html`); workflow membuat symlink `index.html` agar
  URL root langsung membuka noVNC.

## Referensi

- QEMU: <https://github.com/qemu/qemu>
- Debian cloud images: <https://cloud.debian.org/images/cloud/bookworm/latest/>
- noVNC query params: `?autoconnect=true`, `?autoconnect=true&password=...`
