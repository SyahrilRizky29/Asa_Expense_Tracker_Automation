# Asa Expense Tracker Automation 📧📊

Sistem otomatisasi pencatatan keuangan yang mengubah email transaksi menjadi baris data rapi di Google Sheets secara real-time.

## 🚀 Fitur Utama
- **Real-time Monitoring**: Memantau INBOX email secara otomatis menggunakan protokol IMAP.
- **Smart Routing**: Memilah transaksi berdasarkan merchant (Grab, Tokopedia, IDCloudHost) menggunakan Switch Logic.
- **Regex Extraction**: Teknik ekstraksi data canggih untuk mengambil nominal harga dari body email yang berantakan.
- **Data Consolidation**: Menggabungkan berbagai sumber data ke dalam satu format laporan yang seragam.
- **Google Sheets Integration**: Pencatatan otomatis tanpa intervensi manual.

## 🛠️ Tech Stack
- **n8n**: Workflow Automation Tool.
- **Regular Expressions (Regex)**: Untuk pemrosesan string dan ekstraksi data.
- **IMAP Protocol**: Untuk pengambilan data email.
- **Google Sheets API**: Sebagai database pencatatan keuangan.

## 📦 Cara Instalasi
1. Download file `Asa_Pencatat_Keuangan.json`.
2. Import ke dalam instance n8n Anda.
3. Atur kredensial **IMAP** (gunakan App Password jika menggunakan Gmail).
4. Hubungkan ke **Google Sheets** Anda dan sesuaikan ID kolomnya.
5. Jalankan workflow dan tes dengan mengirimkan email dummy.

## 👤 Author
Muhammad Syahril Rizky Fauzan - NF Academy (2026)
