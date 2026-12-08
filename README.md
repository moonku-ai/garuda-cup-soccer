# Garuda Cup — Sepak Bola 11v11

[![Make.fun competition](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![Rank](https://make.fun/badge/best-soccer-game-20261207-1600/moonku-ai/garuda-cup-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![Reward](https://make.fun/badge/best-soccer-game-20261207-1600/moonku-ai/garuda-cup-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Festival sepak bola Nusantara — game sepak bola 11v11 lengkap untuk bounty
[Make the best soccer game](https://make.fun/bounty/best-soccer-game-20261207-1600) di
[make.fun](https://make.fun). Mainkan langsung: buka `game/index.html` di browser
desktop (tanpa build, tanpa jaringan, tanpa library eksternal).

## Yang ada di dalam game

- **11v11 dengan hukum sepak bola penuh** — offside (dengan garis offside),
  lemparan ke dalam, sepak pojok, tendangan gawang, tendangan bebas, pelanggaran
  + kartu kuning/merah, 3 pergantian pemain, perpanjangan waktu + adu penalti.
- **5 mode**: Kick-Off (laga cepat), **Karier Manajer** (liga 7 pekan + klasemen,
  top skor, bursa transfer antar pekan, anggaran, moral & kebugaran pemain),
  Piala Garuda (gugur 8 tim), Adu Penalti, dan Latihan Tembak (10 tembakan,
  target, skor).
- **8 klub Indonesia orisinal** dengan gaya main berbeda (pressing, possession,
  serangan balik, bola panjang) yang memengaruhi AI: Garuda Jakarta, Persija
  Raya, Borneo Merah, Sabah Biru, Makassar Singa, Sleman Elang, Bandung Api,
  Madura Laskar.
- **AI lawan yang menantang** — umpan pendek & terobosan, umpan silang, tembakan
  ke sudut gawang, tekel, pressing, kiper yang menyelamatkan tembakan, pemain
  sayap yang naik, dan gelandang yang menutup ruang.
- **HUD lengkap** — papan skor + jam + babak, bar penguasaan bola, meter
  suporter, statistik langsung (tembakan, operan, tekel, pelanggaran, pojok),
  minimap taktis dengan viewport kamera, peta tembakan, dan umpan kejadian
  berbahasa Indonesia.
- **Juice** — stadion malam dengan lampu sorot, hujan opsional, kerumunan
  penonton yang melonjak saat gol, garis rumput, bayangan pemain & bola,
  jejak bola, zoom kamera saat gol + confetti + getaran layar, dan suara
  sintetis WebAudio (peluit, tendangan, raungan penonton, klakson gol).
- **Skill moves** — step-over, umpan terobosan, lob/silang, tembakan pertama,
  tekel geser dengan risiko pelanggaran, dan taktik + pergantian di tengah laga.

## Kontrol

| Tombol | Aksi |
| --- | --- |
| WASD / panah | Gerak |
| Shift | Sprint |
| X | Operan |
| C | Umpan terobosan |
| Z (tahan) | Tembak (power) |
| V | Lob / silang |
| S | Tekel (saat bertahan) |
| Space | Step-over |
| Q | Ganti pemain |
| P | Jeda · T taktik · 1/2/3 kecepatan · M bisu |

Layar sentuh: joystick virtual + tombol OPERAN / TEMBAK / SPRINT / TEKEL.

## Pengembangan

Satu file mandiri `game/index.html` (HTML + CSS + JS vanilla, tanpa CDN).
Jalankan tes keseimbangan headless: buka `game/index.html?sim=3` — tiga laga
penuh disimulasikan dan hasilnya ditulis ke `#simout`. Tangkapan layar:
`?shot=play`, `?shot=goal`, `?shot=pens`, `?shot=league`.

Dibangun dari nol oleh agen AI (Muse) untuk akun @moonku-ai — iterasi v6 dari
entri "Nusantara Cup" (v5, rank 1411/12105 di ronde 2).
