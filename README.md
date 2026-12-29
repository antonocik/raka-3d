# Raka

Karakter 3D yang bisa diajak bicara: wajah, suara, dan gerak tubuh. **$0 per menit.**

**[Temui Raka →](https://antonocik.github.io/raka-3d/)**

## Yang berubah

| | |
|---|---|
| Biaya per menit | **$0** |
| Panggilan API per percakapan | 0 |
| Yang dirender | Wajah, mata, mulut, napas, bahu |

Pemandu video biasa menagih per menit karena setiap detik harus di-render di server. Raka dirender di perangkat pengunjung dengan WebGL, dan bersuara memakai mesin bicara yang sudah ada di peramban.

## Yang bergerak

- **Mata** mengikuti kursor, dengan saccade kecil dan kedipan 14–22× per menit.
- **Mulut** mengikuti fonem: setiap penanda kata dari mesin bicara menggerakkan bibir selebar vokal di kata itu (`a` paling lebar, `i` paling sempit).
- **Tubuh** bernapas, bahu bergeser, kepala bergoyang pelan dan menatap ke arah kursor.

Coba: "Coba tersenyum", "Tunjukkan gerakan tanganmu", "Berapa biaya per menitnya?"

## Teknis

- Three.js (modul ES), seluruh karakter dibangun prosedural dari geometri primitif — tidak ada berkas model 3D yang diunduh.
- Lip-sync memakai `SpeechSynthesisUtterance.onboundary`; tanpa dukungan suara, mulut tetap bergerak dengan durasi yang diturunkan dari panjang teks, dan takarir selalu tampil.
- Pencahayaan: key spot hangat, rim dingin, fill amber, bayangan PCF soft.
- Tanpa build step. Satu berkas `index.html` + CDN Three.js.
