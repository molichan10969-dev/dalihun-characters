# Character NARA — Semua (chat NARA, 25 Desember 2026)

Paket semua character seri Dalihun–Nara dari chat NARA, untuk diambil Dira / dipakai di Muse lain.

## Acuan resmi (baca dulu)

- **Wajah/identitas resmi = Nara Episode 1 asli** (kuncir dua pita merah, kaos mint, celana biru, sepatu merah). Episode 1 terbukti paling disukai penonton dan mengundang subscriber (+20 dari satu video), jadi identitas ini jangan diganti jauh.
- **Design rapi v2** (`01-sheet-design/design-character-episode1-rapi-v2.png`) adalah versi rapi dari model Episode 1 yang sama: wajah persis, tangan dipendekkan berhenti di pinggul atas, badan langsing perut rata, gradasi kaya halus. Status per 25 Des 2026: **menunggu oke Dira** sebelum dipakai remake Episode 3, 4, 5.
- Design rapi v1 disertakan hanya sebagai riwayat (tangan masih panjang, gradasi kurang — dikoreksi Dira).
- Character sheet Ep4 v9 + Ep5 adalah versi wajah lebih langsing; jangan dipakai lagi untuk seri Nara kecuali Dira memerintahkan, karena terbaca tokoh lain dibanding Episode 1.
- Sheet gambar ulang ilustrasi datar yang ditolak Dira ("jelek tidak mirip") TIDAK dimasukkan.

## Isi paket

- `01-sheet-design/` — design Episode 1 asli, rapi v1, rapi v2, frame Nara Ep1 asli (badan penuh + pegang rapot), character sheet Ep4 v9, character sheet Ep5.
- `02-builder-model-asli/` — `design.html` builder model Three.js asli Episode 1–2 (makePerson) + PNG per pose di `poses/`.
- `03-builder-rapi-v2/` — `design-rapi-v2.html` builder versi rapi v2 + `compose_sheet.py` + PNG per pose (Nara/Dalihun/Bimo/Ibu/Pak Penjaga × depan/samping/belakang/bicara/senang).
- `04-ep4-v9/` — builder character sheet Ep4 (`char_sheet_ep4.html`, compose, capture) + sprite PNG v9.
- `05-ep5/` — builder character sheet Ep5 + sprite PNG (termasuk Pak Penjaga Wahana + kucing).

Tokoh: Nara, Dalihun (kakak, kaos kuning mustard), Bimo (kaos oranye), Ibu (hijab teal gamis krem), Pak Penjaga Wahana (peci hitam, flanel merah, kunci pinggang).

## Cara pakai di Muse lain

1. Unggah zip ini / folder Drive-nya ke Muse lain, minta dibaca README ini dulu.
2. Untuk character seri Nara, pakai builder `03-builder-rapi-v2/design-rapi-v2.html` apa adanya — jangan gambar ulang character-nya.
3. Render builder butuh server lokal + Chrome headless flag swiftshader (WebGL), bukan `--disable-gpu`.
4. Urutan kerja Dira: character sheet → persetujuan → background → persetujuan → tes gerak → persetujuan → video penuh. Character yang bergerak harus sama persis sheet yang disetujui.

## Standar character (Standar Dira)

- Tangan tidak terlalu panjang: lengan mungil menyatu bahu, siluet terpisah badan, ujung jari berhenti di pinggul atas, tepat dua tangan, telapak+jari natural rileks, tidak dobel/lepas/bola nempel.
- Badan rapi langsing perut rata, tetap chibi mungil; kaki menyatu pinggul, sepatu mungil.
- Gradasi kaya halus berlapis (wajah/baju/rambut/hijab), warna identitas tidak berubah, tajam bersih aesthetic, pipi polos tanpa blush.
- Mulut bibir sungguhan bukan garis smile; hanya pembicara yang mulutnya bergerak, menghadap kamera/tiga perempat.
- Mata rata tidak menonjol dari samping, iris di tengah; hidung mungil.
- Warna character asli tidak berubah oleh cahaya scene/video.
- Video final 60 fps, master + versi upload ringan + YouTube 1080, QA anti-slop sebelum kirim, perbaiki kekurangan sendiri jangan kirim daftar kekurangan.
