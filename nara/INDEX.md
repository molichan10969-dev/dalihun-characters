# Paket Character Nara di repo ini

Paket asli `character-nara-semua.zip` (85 file, sekitar 95 MB, dari chat Nara 25 Desember 2026) dipecah jadi 7 zip di folder `nara/` ini karena batas upload GitHub 25 MB per file. Ekstrak semua zip ke tempat yang sama, strukturnya kembali utuh sebagai folder `character-nara-semua/` (84 file di dalam zip, file ke-85 adalah `README.md` di folder ini).

- `character-nara-01-sheet-design.zip` - sheet Episode 1 asli, rapi v1, rapi v2, frame Nara Ep1, sheet Ep4 v9, sheet Ep5
- `character-nara-02-builder-model-asli.zip` - builder Three.js model asli Episode 1-2 + PNG pose
- `character-nara-03-builder-rapi-v2.zip` - builder rapi v2 + compose_sheet.py + PNG pose 5 tokoh x 5 pose
- `character-nara-04-ep4-v9-a.zip` dan `character-nara-04-ep4-v9-b.zip` - builder sheet Ep4 + sprite v9
- `character-nara-05-ep5-a.zip` dan `character-nara-05-ep5-b.zip` - builder sheet Ep5 + sprite (termasuk Pak Penjaga Wahana dan kucing)

Baca `README.md` di folder ini dulu sebelum memakai character-nya. Catatan penting dari README: identitas resmi Nara adalah Episode 1 asli, design rapi v2 menunggu persetujuan sebelum remake Episode 3, 4, 5, dan sheet Ep4 v9/Ep5 tidak dipakai lagi kecuali diperintahkan.

Kekurangan paket asli: builder HTML membutuhkan `three.module.js` yang tidak ikut di dalam zip asli, dan beberapa script masih memakai path workspace asal, jadi sesuaikan dulu sebelum render.
