# Job Application Indonesia 🇮🇩

**Skill AI agent edisi pasar kerja Indonesia** — untuk melamar kerja & magang di Indonesia:
CV format lokal, email/surat lamaran formal, platform lokal (JobStreet, Glints, Kalibrr,
MagangHub), jawaban form khas Indonesia, negosiasi gaji IDR (UMR/UMK/THR/BPJS), dan
persiapan interview.

Bekerja dengan agent apa pun yang membaca folder `skills/` — Claude Code, AutoClaw,
Cursor, Windsurf, Codex, Gemini CLI, dan lainnya (format SKILL.md standar).

## Kenapa edisi Indonesia?

Skill pack internasional (lihat kredit di bawah) bagus untuk pasar global, tapi kurang
menjawab hal-hal yang khas Indonesia:

- 📷 **Foto formal di CV** — di Indonesia dianjurkan, di AS/UK dihindari
- 🇮🇩 **Email & surat lamaran formal** — "Yth. Bapak/Ibu HRD", format surat dinas untuk BUMN
- 💰 **Gaji IDR** — ekspektasi fresh graduate, UMR/UMK, THR, BPJS, masa percobaan, PKWT vs PKWTT
- 🏢 **Platform lokal** — JobStreet, Glints, Kalibrr, MagangHub (bukan cuma LinkedIn/Indeed)
- 📋 **Pertanyaan form khas Indonesia** — "bersedia ditempatkan di seluruh Indonesia?", notice period, referensi
- 🎓 **Jalur fresh graduate** — MagangHub, graduate program, dan kapan skip lowongan yang minta 1–3 tahun pengalaman

## Isi skill

Satu file `SKILL.md` berisi 10 bagian:

1. Panduan memilih bahasa CV (Indonesia vs Inggris) per tipe perusahaan
2. Aturan CV format Indonesia (foto, data diri, penamaan file, ATS)
3. Template email lamaran formal + format surat lamaran resmi (BUMN/instansi)
4. Tabel platform lamaran + catatan praktis tiap platform
5. Pertanyaan form khas Indonesia + jawaban model
6. Tabel gaji indikatif fresh graduate (IDR) + fakta ketenagakerjaan (THR, BPJS, PKWT)
7. Alur interview & tes di perusahaan Indonesia (STAR versi Indonesia)
8. Aturan kejujuran (anti-mengarang kualifikasi)
9. Pelajaran lapangan LinkedIn Easy Apply (vendor Workable)
10. Checklist sebelum kirim lamaran

## Instalasi

```bash
# via npx skills (direkomendasikan)
npx skills add <username-anda>/job-application-indonesia -y

# manual: salin folder skill ke lokasi skills agent Anda
# contoh Claude Code:
cp -r job-application-indonesia ~/.claude/skills/
# contoh AutoClaw / agent lain:
cp -r job-application-indonesia .agents/skills/
```

Setelah terpasang, cukup minta agent: *"bantu saya bikin CV lamaran ke tokopedia"*
atau *"ekspektasi gaji fresh graduate data analyst Jakarta berapa?"* — skill akan
aktif otomatis berdasarkan deskripsinya.

## Referensi & Kredit

Skill ini adalah karya turunan (derivative work) dari dua skill pack publik:

- [**Paramchoudhary/ResumeSkills**](https://github.com/Paramchoudhary/ResumeSkills) (MIT License) —
  kerangka ATS optimization, job-description analysis, resume tailoring
- [**OneWave-AI/claude-skills**](https://github.com/OneWave-AI/claude-skills) —
  struktur file SKILL.md dan pola deskripsi skill

Terima kasih kepada kedua author — kontribusi lokal Indonesia (platform, konvensi,
gaji IDR, hukum ketenagakerjaan) dibangun di atas fondasi mereka.

## Lisensi

[MIT](LICENSE) © 2026 — bebas dipakai, dimodifikasi, dan didistribusikan.
Bagian **Referensi & Kredit** di SKILL.md wajib dipertahankan pada karya turunan.
