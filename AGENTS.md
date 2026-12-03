<!-- BEGIN:pengetahuan-ringkas -->
<!-- pengetahuan-ringkas:v1 -->
## Knowledge Graph (graphify)

Repo ini punya knowledge graph di `graphify-out/`. Prosedur lengkap: skill `.claude/skills/pengetahuan-ringkas/SKILL.md`.

1. **Untuk pertanyaan arsitektur atau hubungan antarberkas, SEBAIKNYA baca graf lebih dulu.** Buka `graphify-out/GRAPH_REPORT.md`, lalu `graphify query "<pertanyaan>"`, sebelum membuka banyak berkas satu per satu. Hemat token. Kecuali: pertanyaan satu berkas yang sudah diketahui lokasinya, angka atau metrik yang dibuat generator, status repo lain, graf lebih tua dari perubahan relevan, atau butuh isi berkas utuh; sebut kondisi itu di laporan atau PR.
2. **Graf adalah peta, bukan sumber kebenaran.** Verifikasi setiap klaim ke `source_file` yang dikutip; edge `INFERRED`/`AMBIGUOUS` bukan fakta.
3. **Bila `graphify-out/STATUS.md` ada, graf baru berisi kode saja.** Jalankan `/graphify . --update` sebelum mengandalkannya untuk pertanyaan dokumen, hapus `STATUS.md`, lalu commit hasilnya.
4. **Perbarui graf setelah menambah, menghapus, atau mengubah substansial berkas**, dalam commit yang sama (`graphify update .` untuk kode, `/graphify . --update` untuk dokumen).
5. **Jangan edit `graphify-out/` dengan tangan** dan jangan memasang `graphify hook install`.
6. **Retensi lokal: maksimal dua keadaan.** Graf hanya ada sebagai graf terakhir yang selesai dan proses update yang sedang berjalan; jangan menyimpan salinan atau cadangan lain (`.bak`, `.old`, salinan per tanggal). Bila update gagal, `git restore graphify-out/`. Detail di skill.
7. **Repo yang diarsipkan tidak diberi graphify atau Obsidian:** jangan membangun atau memperbarui graf dan jangan membuat vault di sana; graf lama dibiarkan.
8. **Hasil `graphify query` yang `TRUNCATED` belum lengkap.** Persempit kueri atau naikkan `--budget`, jangan menyimpulkan node yang tidak tampil tidak ada. Hasil `INFERRED` atau `AMBIGUOUS` dibuka ke sumber sebelum dipakai. Obsidian opsional dan lokal (`graphify-out/obsidian/` tidak di-commit dan tidak diedit); alternatifnya `graph.html` dan `graphify tree`.
<!-- END:pengetahuan-ringkas -->
