# firewall

Firewall lab using OPNsense for network security, traffic filtering, and attack simulation in a SOC environment.

---

> 📺 **Channel YouTube:** [Very Research — @veryresearch](https://www.youtube.com/@veryresearch) · 💻 **GitHub:** [veryacademy057-del](https://github.com/veryacademy057-del)

## 📖 Tentang

Lab firewall dan deteksi jaringan: konsep firewall, IDS/IPS, dan Suricata; integrasi log OPNsense ke Splunk; lalu pembuktian deteksi dengan mengirim scan Nmap dan Nikto dari Kali Linux.

## 📚 Daftar Modul

| # | Modul | Isi | Video |
|:-:|-------|-----|:-----:|
| 1 | [Firewall — Konsep Dasar & Cara Kerja](./firewall-basics-and-concepts/) | Jenis firewall, cara kerja, dan kombinasinya dengan IDS/IPS. | [▶️ Tonton](https://youtu.be/KZbySud9L3c) |
| 2 | [IDS & IPS](./IDS-IPS/) | Konsep IDS dan IPS: cara kerja, perbandingan, metode deteksi. | [▶️ Tonton](https://youtu.be/a7dwX8LnINw) |
| 3 | [Suricata — Engine IDS/IPS](./suricata-concept/) | Suricata: definisi, jenis rules, dan integrasi dengan Splunk SIEM. | [▶️ Tonton](https://youtu.be/_E3yVBDhxrc) |
| 4 | [Integrasi Firewall ke SIEM — OPNsense → Splunk](./integrasi-firewall-splunk/) | Mengirim log OPNsense ke Splunk secara real-time lewat Syslog UDP 514. | [▶️ Tonton](https://youtu.be/sPRvSwbKl9E) |
| 5 | [Suricata Detection — Nmap Scan](./Suricata-Detection-NMAP/) | Verifikasi deteksi Nmap scan; alert dikirim ke Splunk dalam format EVE JSON. | [▶️ Tonton](https://youtu.be/5hg_m_DpZfY) |
| 6 | [Suricata Detection — Nikto](./Suricata-Detection-Nikto/) | Deteksi web vulnerability scanning Nikto dengan Suricata. | [▶️ Tonton](https://youtu.be/x53LVeUtzdc) |

## 🚀 Cara Mengikuti Lab

1. Ikuti modul sesuai urutan pada tabel di atas.
2. Tiap modul punya README sendiri berisi konsep, langkah praktik, verifikasi, dan troubleshooting bila ada.
3. Video YouTube di kolom terakhir adalah penjelasan langkah demi langkah untuk modul tersebut.
4. Jalankan praktik di lingkungan yang sah: VM lab sendiri atau platform latihan seperti TryHackMe.

## 🧰 Prasyarat

- OPNsense (VM di VirtualBox)
- Suricata sebagai IDS/IPS di OPNsense
- Splunk SIEM untuk menerima log (Syslog UDP 514)
- Kali Linux untuk simulasi serangan (Nmap, Nikto)

## 🗂️ Struktur Repo

```text
firewall/
├── firewall-basics-and-concepts/
├── IDS-IPS/
├── suricata-concept/
├── integrasi-firewall-splunk/
├── Suricata-Detection-NMAP/
├── Suricata-Detection-Nikto/
├── LICENSE
└── README.md
```

## 📌 Catatan

- Folder `integrasi-firewall-splunk` sebelumnya bernama `integrasi firewall->splunk`; tanda `>` dan spasi tidak bisa dibuka lewat URL GitHub, jadi namanya diubah.

## 🔗 Tautan

- ▶️ YouTube: https://www.youtube.com/@veryresearch
- 💻 GitHub: https://github.com/veryacademy057-del

## 📝 Lisensi

MIT — lihat [LICENSE](./LICENSE).
