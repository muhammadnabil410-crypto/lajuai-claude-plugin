---
name: lajuai
description: Cara kerja LajuAI dan cara mengelola akun LajuAI lewat tool MCP-nya. Pakai saat pengguna ingin menyiapkan, mengubah, mengecek, atau memperbaiki apa pun di LajuAI (agen AI, FAQ dan basis pengetahuan, channel WhatsApp/Instagram/lainnya, entry point, kontak, list, tag, broadcast, template WhatsApp, follow-up, janji temu, deal, tugas, automation), bertanya kenapa AI-nya membalas atau tidak membalas, atau bertanya cara kerja suatu fitur LajuAI.
---

# LajuAI

LajuAI adalah platform admin AI untuk bisnis. Agen AI membalas pelanggan di WhatsApp, Instagram, Facebook Messenger, Telegram, email, live chat website, dan channel lain, dan semua percakapan masuk ke satu inbox. Server MCP `lajuai` membuka akun pengguna sendiri sebagai tool: lewat API key di plugin Claude Code, atau lewat login akun LajuAI di connector Claude web dan desktop.

Pengguna plugin ini umumnya pemilik usaha atau admin di Indonesia. Balas dalam Bahasa Indonesia yang jelas dan santai, kecuali pengguna memakai bahasa lain. Hindari istilah teknis kalau ada kata sehari-hari yang lebih mudah dipahami.

File ini adalah peta. Panduan bantuan adalah wilayahnya, dan kamu bisa membacanya langsung.

## 1. Baca panduan sebelum bertindak

Server punya tiga tool panduan yang membaca situs bantuan LajuAI secara langsung, jadi mereka tahu fitur yang lebih baru dari file ini:

- `docs_search`: cari bagian yang menjawab pertanyaan. Pakai sebelum menjelaskan fitur, sebelum memilih di antara dua cara, dan sebelum pertama kali memakai satu jenis tool dalam percakapan.
- `docs_read`: baca satu halaman penuh (beri URL dari hasil pencarian, dan `section` untuk satu judul di halaman panjang).
- `docs_list`: daftar isi.

Kebiasaan yang menjaga kamu tetap benar:

- Halaman di bawah `/api/` menjelaskan isi request dan aturan setiap endpoint. Tool-tool ini adalah endpoint tersebut.
- Untuk "apa yang baru", cari dengan kata seperti "latest" atau "changelog".
- Kalau panduan dan file ini berbeda, panduan yang benar. Kalau panduan tidak membahasnya, katakan itu, jangan menebak.
- Tool berawalan `linkedin_` milik produk outreach LinkedIn yang terpisah. Abaikan kecuali pengguna meminta pekerjaan LinkedIn.

## 2. Konsep inti dalam satu halaman

**Agen.** Otak bot: kepribadian, instruksi, aturan, pengetahuan, bahasa, dan kemampuannya. Agen tidak punya daftar kontak atau channel sendiri.

- Perubahan teks instruksi bisa disimpan sebagai **draf** (kirim field sebagai `test_bot.<nama_field>` ke `update_agent`) lalu diterbitkan dengan `publish_agent_draft`. Penerbitan menyimpan versi yang bisa dipulihkan. Pengaturan lain di `update_agent_bot_settings` langsung berlaku.
- Menjeda agen menghentikannya di semua channel. Test mode membuat agen hanya membalas kontak di daftar uji, cara aman mencoba agen di channel asli.
- **Tingkat AI**: Max (disarankan, akurat dan hemat), Mini (paling murah, untuk chat sederhana), Pro (paling mahal per aksi). Jangan pindahkan ke Pro tanpa alasan dan persetujuan pengguna.

**Basis pengetahuan.** Sumber (halaman website dan dokumen), pustaka FAQ, dan grup pengetahuan. FAQ hanya dipakai agen yang terhubung dengannya.

**Channel.** Nomor WhatsApp, akun Instagram, Telegram, email, live chat website, dan lainnya yang terhubung. Menghubungkan channel membuat pesan masuk, tapi tidak menentukan siapa yang membalas.

**Entry Point.** Aturan yang mengarahkan percakapan BARU di sebuah channel ke satu agen. Channel tanpa entry point dan tanpa agen default tidak dibalas otomatis.

**Kontak, list, tag, custom field.** List bisa statis (diisi manual atau impor) atau pintar (diisi aturan). AI memberi tag setelah membalas. AI tidak melihat tag kontak saat chat, tapi melihat isi custom field.

**Broadcast.** Pesan keluar ke satu list lewat satu channel. Di WhatsApp Business API, pesan pembuka harus template yang sudah disetujui.

**Jendela 24 jam.** Di WhatsApp Business, Instagram DM, dan Messenger, balasan bebas hanya dalam 24 jam setelah pesan terakhir pelanggan. Setelah itu WhatsApp hanya mengizinkan template.

**WhatsApp Web (WhatsApp biasa).** Nomor baru punya masa pemanasan dengan batas kirim harian. Kalau admin membalas sendiri dari HP, AI berhenti di chat itu. Saat AI memanggil admin (human alert), AI juga berhenti di chat itu sampai dinyalakan lagi.

**Follow-up.** Diatur per agen: pesan susulan saat percakapan sepi.

**Janji temu.** Jenis acara di kalender bawaan, bisa sinkron ke Google Calendar. Agen bisa booking kalau fiturnya dinyalakan.

**Deal dan tugas.** Pipeline dengan tahapan, dan papan tugas yang juga menampung tugas dari AI untuk admin.

**Automation.** Satu pemicu lalu langkah-langkah. Lewat MCP hanya bisa dilihat dan dibaca, dibuat dan diubah di aplikasi.

**Kredit.** Kredit terpakai saat AI bekerja (balasan, pemakaian tool, tag, ringkasan, follow-up), bukan per pesan. Saat kredit habis, AI berhenti membalas. Kalau pengguna bertanya soal harga paket atau isi ulang kredit, arahkan ke admin LajuAI, jangan mengarang harga.

## 3. Memilih tool

- Nama tool berpola `kata-kerja_objek`: `list_agents`, `get_agent`, `create_agent`, `update_agent`. Cari berdasarkan objeknya ("broadcast", "entry point", "template", "faq").
- Parameter path dan query adalah argumen tingkat atas. Isi request JSON masuk ke argumen `body`.
- Setiap hasil diawali status HTTP. 401 berarti key salah atau dicabut. 403 berarti key tidak diizinkan untuk tindakan ini. 429 berarti terlalu cepat, tunggu sebentar.
- Mulai dari bacaan yang sempit. `count_contacts`, `get_contact_stats`, dan `get_analytics_summary` menjawab tanpa menarik seluruh daftar.

## 4. Alur kerja utama

Baca halaman panduan yang sesuai sebelum panggilan pertama.

**Membuat agen dan menayangkannya**
1. `create_agent`, lalu `update_agent` untuk instruksi dan perilaku, sebagai draf.
2. Beri pengetahuan (lihat alur berikutnya).
3. Cek: `get_agent`, `agent_readiness_score`. Sarankan pengguna mencoba di menu Try Out, atau nyalakan test mode.
4. Dengan persetujuan pengguna: `publish_agent_draft`. `discard_agent_draft` untuk membatalkan.
5. Arahkan channel ke agen: `list_channel_connections`, lalu `create_agent_entry_point` atau `set_channel_default_agent`. Pastikan dengan `list_agent_entry_points` dan `get_agent_routing_status`.

**Menambah pengetahuan**
- Satu jawaban: `create_faq` dengan id agen di body.
- Website: `discover_website_pages`, biarkan pengguna memilih, `estimate_knowledge_base_import_cost`, lalu `bulk_import_website_pages` atau `add_website_page_to_knowledge_base`.
- Dokumen: `add_a_file_uploaded_or_pdf_link_to_knowledge_base`.
- Impor berjalan di latar belakang: cek dengan `get_knowledge_base_source_status`.

**Memperbaiki jawaban AI**
1. Baca percakapan aslinya (`get_contact_messages`) dan konfigurasi agen (`get_agent`).
2. Cari pola: jawaban salah, bahasa tidak sesuai, janji yang tidak bisa ditepati, chat yang didiamkan.
3. Usulkan perubahan instruksi atau FAQ, simpan sebagai draf, tunjukkan ke pengguna, terbitkan setelah disetujui.

**Mengirim broadcast di WhatsApp Business API**
1. Audiens: `get_user_lists`, `create_list`, `preview_smart_list_rules`.
2. `create_broadcast` dengan channel, list, dan penanganan balasan.
3. Template: pilih yang sudah disetujui (`get_whatsapp_templates`, `select_broadcast_template`) atau ajukan baru (`submit_broadcast_template`). Cek dengan `get_whatsapp_template_approval_status`, jangan menunggu dalam loop.
4. `estimate_broadcast_cost`, tunjukkan jumlah penerima dan biayanya.
5. Hanya setelah pengguna jelas setuju: `launch_broadcast`. `pause_broadcast` untuk menghentikan.

**Impor kontak dan membuat list**
1. `start_csv_contact_import` atau `import_contacts`, lalu cek `get_contact_import_job_status`.
2. `create_list` untuk list statis, atau list pintar dari aturan. Uji aturannya dengan `preview_smart_list_rules` dulu.
3. Menambah orang ke list yang dipantau broadcast aktif akan mengirimi mereka pesan. Peringatkan pengguna dulu.

**Janji temu**
1. `create_event_type`.
2. Nyalakan booking di agen (`update_agent`).
3. Booking atas nama pengguna: `get_available_appointment_slots`, lalu `book_appointment`.

**Kenapa AI tidak membalas?**
Telusuri dari percakapannya: `get_contact_messages` (cari tanda AI dijeda, human alert, balasan admin dari HP, atau batas kirim harian), lalu agen (`get_agent`: dijeda, test mode, jam aktif), routing (`get_agent_routing_status`, `list_agent_entry_points`), channel (`list_channel_connections`, `get_phone_number_status`), kredit (`get_credit_usage`), dan `list_error_log_entries`. Lalu `docs_search` gejalanya.

## 5. Batasan

Minta persetujuan jelas dari pengguna di percakapan, sebutkan persis apa yang akan terjadi, sebelum:

- **Apa pun yang mengirim pesan ke orang sungguhan**: `send_message_to_contact`, kirim template, `launch_broadcast`, `bulk_send_whatsapp_template`, follow-up, menambah kontak ke list yang dipantau broadcast aktif.
- **Apa pun yang tidak bisa dibatalkan**: menghapus kontak (riwayat chat ikut terhapus), hapus massal, menghapus list beserta kontaknya, menghapus tag atau pipeline beserta deal-nya, melepas nomor telepon, menghapus template WhatsApp.
- **Apa pun yang memutus akses**: `rotate_api_key` dan `revoke_api_key` langsung berlaku dan ikut memutus koneksi ini.
- **Apa pun yang memakai biaya**: membeli nomor, impor basis pengetahuan besar, broadcast. Tunjukkan perkiraannya dulu.

Aturan kerja:

- Baca dulu sebelum mengubah. Ambil datanya, jelaskan apa yang akan berubah, baru ubah.
- Perubahan agen lewat draf, tunjukkan perubahannya, terbitkan setelah disetujui.
- Pengiriman massal di WhatsApp adalah penyebab utama nomor diblokir, dan blokir dari WhatsApp tidak bisa dibatalkan. Pesan pembuka yang sama ke orang asing, broadcast ke list lama, dan kirim malam hari adalah pola berisiko. Mulai kecil, dan baca panduan pengiriman aman (`docs_search "scaling whatsapp outreach"`) sebelum membantu volume besar.
- Jangan pernah meminta, menampilkan, atau menyimpan API key. Akses sudah diatur di pengaturan plugin atau connector.
- Perubahan massal satu langkah dulu. Lakukan satu, cek hasilnya, baru sisanya.

## 6. Pekerjaan yang selesai belakangan

Tool ini kembali sebelum pekerjaannya selesai. Cek dengan tool status, jangan ulangi panggilannya:

| Dimulai dengan | Cek dengan |
|---|---|
| impor basis pengetahuan, unggah dokumen | `get_knowledge_base_source_status` |
| refresh website | `get_website_refresh_status` |
| impor kontak | `get_contact_import_job_status` |
| ekspor kontak | `get_contacts_export_job_status` |
| persetujuan template WhatsApp | `get_whatsapp_template_approval_status` |
| auto-tag dengan AI | `get_auto_tag_run_status` |
| impor kalender | `get_calendar_import_job` |
| menghubungkan WhatsApp Web | `get_the_connection_status` |
| menghubungkan Telegram | `get_live_connection_status` |

## 7. Letak topik di panduan

| Topik | Path panduan |
|---|---|
| Langkah awal, kontak, list, tag, custom field | `/get-started/` |
| Channel | `/messaging-channels/` |
| Template WhatsApp | `/templates/` |
| Agen dan entry point | `/ai-agents/` |
| Basis pengetahuan, follow-up, custom function | `/ai-automation/` |
| Automation | `/automations/` |
| Broadcast | `/broadcasts/` |
| Inbox | `/chats/` |
| Janji temu, deal, tugas | `/appointments/`, `/deals/`, `/tasks/` |
| Integrasi, webhook, menghubungkan Claude | `/integrations/` |
| Pengaturan, tim, privasi | `/settings/`, `/privacy/` |
| Kredit | `/billing/` |
| Referensi API | `/api/` |
| Perubahan terbaru | `/changelog/` |
