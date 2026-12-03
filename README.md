# Praktikum Sistem Operasi — Mail Server & Webmail (`mail.tim2-so.lab`)

Dokumentasi konfigurasi layanan **Mail Server** dan **Webmail** berbasis Ubuntu Linux menggunakan **Postfix**, **Dovecot**, dan **Roundcube** pada lingkungan virtualisasi Oracle VM VirtualBox.

## Anggota Kelompok (Tim 2)
* **Naufal Ahmad Muhtarom** **(2501020074)**
* **Dharma Artahsasta** **(2501020080)**
* **Oza Fahrurrozi** **(2501020084)**
* **Adinda Dwi Azizah** **(2501020058)**
* **Hanifah Luthfia** **(2501020099)**
* **Dikky Permana Akbar** **(2501020100)**
---

## Spesifikasi Lingkungan Sistem
* **Sistem Operasi:** Ubuntu 24.04 LTS (Oracle VM VirtualBox)
* **Domain Lokal:** `mail.tim2-so.lab` (pemetaan melalui `/etc/hosts`)
* **Mail Transfer Agent (MTA):** Postfix (SMTP Port 25 / 587)
* **Mail Delivery Agent (MDA):** Dovecot (IMAP Port 143)
* **Webmail Client:** Roundcube (Apache2 + PHP 8.3 + MySQL/MariaDB)
* **Format Penyimpanan:** `Maildir/` (`~/Maildir/{new,cur,tmp,.Sent,.Drafts,.Trash,.Junk}`)
* **Keamanan Jaringan:** Firewall UFW & Jaringan Lokal VirtualBox

---

## Arsitektur Layanan

```mermaid
flowchart TB
    Klien["<b>KLIEN</b><br/>Browser (Firefox / Chrome)"]

    subgraph Server["<b>VM SERVER - Ubuntu 24.04 LTS (mail.tim2-so.lab)</b>"]
        direction TB
        Web["<b>Apache2 + PHP 8.3</b><br/>Roundcube Webmail"]
        DB[("<b>MySQL / MariaDB</b><br/>Database Roundcube")]
        MTA["<b>Postfix (MTA)</b><br/>SMTP Port 25 / 587"]
        MDA["<b>Dovecot (MDA)</b><br/>IMAP Port 143 & Namespace"]
        Maildir[("<b>Penyimpanan Maildir</b><br/>~/Maildir/{new,cur,tmp}")]
        PAM["<b>Akun Sistem Linux</b><br/>(naufalam & dahta)"]
    end

    Klien <-->|"HTTP (Port 80)"| Web
    Web <-->|"SQL"| DB
    Web -->|"SMTP"| MTA
    Web <-->|"IMAP (Port 143)"| MDA
    MTA -->|"Local Delivery"| Maildir
    MDA <-->|"Baca / Tulis"| Maildir
    MDA -->|"Autentikasi PAM"| PAM
```

## Daftar File Konfigurasi di Repository

| Nama File | Lokasi Asli di Server | Fungsi Utama |
| :--- | :--- | :--- |
| `postfix-main.cf` | `/etc/postfix/main.cf` | Mengatur identitas hostname (`mail.tim2-so.lab`), `mydestination`, jaringan lokal (`mynetworks`), dan direktori `home_mailbox = Maildir/`. |
| `dovecot-10-mail.conf` | `/etc/dovecot/conf.d/10-mail.conf` | Menentukan lokasi penyimpanan email (`mail_location = maildir:~/Maildir`) serta konfigurasi `namespace inbox` untuk folder Sent, Drafts, Trash, dan Junk. |
| `README.md` | — | Dokumentasi arsitektur, struktur file, dan panduan pengujian server. |

## Alur Pengiriman & Pengujian Email
1. **Penulisan Pesan:** Pengguna login ke antarmuka webmail di `http://mail.tim2-so.lab/roundcube/` menggunakan akun sistem Linux (`naufalam` atau `dahta`).
2. **Pengiriman (MTA):** Roundcube mengirimkan email ke **Postfix** melalui protokol **SMTP**.
3. **Penyerahan Lokal (MDA):** Postfix memvalidasi tujuan domain lokal `mail.tim2-so.lab` dan meneruskan pesan ke **Dovecot**.
4. **Penyimpanan & Pembacaan:** Dovecot menyimpan email ke direktori `~/Maildir/new` milik penerima, lalu menampilkannya di kotak masuk penerima melalui protokol **IMAP**.

## Verifikasi Layanan & Log
Untuk memastikan seluruh layanan berjalan normal dan memantau status pengiriman email pada server:

```bash
sudo systemctl status postfix dovecot apache2 mysql
sudo tail -n 20 /var/log/mail.log
