# Plugin LajuAI untuk Claude

Atur admin AI LajuAI Anda cukup dengan mengobrol bersama Claude: cek chat yang belum dibalas, tambah FAQ, ubah gaya bicara AI, siapkan broadcast, dan lainnya.

Plugin ini berisi tiga hal:

1. **Koneksi ke akun Anda.** Server MCP LajuAI, memakai API key Anda sendiri.
2. **Panduan untuk Claude.** Cara kerja LajuAI, alur kerja umum langkah demi langkah, dan hal-hal yang wajib ditanyakan ke Anda sebelum dijalankan.
3. **Panduan bantuan langsung.** Claude bisa membaca docs.lajuai.id kapan saja, jadi fitur baru langsung diketahui.

## Cara pasang

Yang dibutuhkan: [Claude Code](https://claude.com/claude-code) dan API key LajuAI Anda (di app.lajuai.id: Settings > Integrations > API Key).

```bash
claude plugin marketplace add muhammadnabil410-crypto/lajuai-claude-plugin
claude plugin install lajuai@lajuai
```

Lalu masukkan API key. Jalankan `claude`, kemudian ketik:

```
/plugin configure lajuai@lajuai
```

Tempel key saat diminta. Key disimpan di keychain komputer Anda, bukan di file. Setelah itu jalankan `/reload-plugins` atau buka ulang Claude Code.

Cek koneksinya: ketik `/mcp` dan pastikan server `lajuai` tersambung, lalu coba tanya "agen AI saya yang aktif apa saja, dan membalas di channel mana?".

## Tidak memakai Claude Code?

Di Claude versi web atau desktop, plugin tidak diperlukan.

**1. Sambungkan akun LajuAI**

Customize > Connectors > + Add > Add custom connector > isi `https://mcp.lajuai.id/mcp` > Authentication: **Sign in now** > Connect > login dengan akun **pemilik** LajuAI > Allow.

Syarat: paket LajuAI dengan akses API. Panduan lengkap dan solusi masalah: https://docs.lajuai.id/integrations/connect-ai-clients/

**2. (Disarankan) Pasang panduan LajuAI**

Supaya Claude paham cara kerja LajuAI seperti di Claude Code:

1. Unduh [lajuai-skill.zip](https://github.com/muhammadnabil410-crypto/lajuai-claude-plugin/raw/main/dist/lajuai-skill.zip).
2. Di claude.ai buka Settings > Capabilities > Skills > Upload skill, lalu pilih file zip tadi.
3. Pastikan skill `lajuai` dalam keadaan aktif.

## Contoh perintah

- "Cek chat hari ini yang belum dibalas AI, dan kenapa."
- "Tambahkan 5 FAQ ini ke agen CS saya."
- "Baca 10 percakapan terakhir, lalu sarankan perbaikan instruksi AI-nya."
- "Siapkan broadcast promo untuk list pelanggan VIP, tunjukkan biayanya, dan tunggu persetujuan saya."
- "Berapa sisa kredit saya dan apa yang paling banyak memakainya minggu ini?"

## Keamanan

Claude akan selalu meminta persetujuan Anda sebelum mengirim pesan ke pelanggan, menghapus data, atau melakukan hal yang memakai biaya. API key tidak pernah ditampilkan atau disimpan oleh Claude.

## Bantuan

Panduan lengkap: https://docs.lajuai.id
