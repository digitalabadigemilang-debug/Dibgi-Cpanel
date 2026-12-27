# Deploy ERP DIBGI ke cPanel (app.dibgi.id)

> **Keputusan 8 Des 2026:** paket v1.0 di dokumen ini tidak dipakai lagi. Kasir, CRM, dan AI Creator dipasang memakai DIBGI Apps v1.3 (lihat `DIBGI-Apps-v1.3-AI-Creator.md`). Dokumen ini disimpan sebagai arsip; langkah umum cPanel, SSL, dan backup di SOP tetap berlaku.

Dibuat 26 Nov 2026. SOP lengkap (Claude Docs): https://claude.ai/artifact/RtbikWs5nXEr96zwvUFcF7
Paket kode: `dibgi-erp-cpanel-v1.0.zip` (PHP 8.1+ + MySQL, tanpa framework).

## Keputusan
- Semua ERP di satu subdomain **app.dibgi.id**, satu login, satu database `USER_dibgi_erp`.
- Peran: admin (internal DIBGI), mitra (reseller, kelola client binaan), client (usahanya sendiri). Data dipisah per `business_id`.
- Prototipe HTML (Kasir v1.1, AI Creator MVP) dipasang apa adanya sebagai `kasir/app.html` dan `creator/app.html`; `dibgi.js` mengalihkan localStorage / window.storage ke tabel `app_data` di MySQL.
- API relasional sudah tersedia untuk tahap lanjut: `/api/kasir.php` (produk, transaksi dengan kunci stok, void, pengeluaran, laporan laba) dan `/api/creator.php` (proyek, leads, kampanye).

## Link
| Untuk | Login | Logout |
|---|---|---|
| Admin | https://app.dibgi.id/admin/ | https://app.dibgi.id/logout.php |
| Mitra | https://app.dibgi.id/mitra/ | https://app.dibgi.id/logout.php |
| Client | https://app.dibgi.id/client/ | https://app.dibgi.id/logout.php |
| Kasir / AI Creator | https://app.dibgi.id/kasir/ , /creator/ | tombol Keluar |

## Status
- [x] Paket kode + skema SQL (16 tabel) + SOP 9 tahap
- [ ] Deploy di hosting dan uji 14 langkah (SOP Tahap 9) — belum diuji dengan MySQL sungguhan
- [ ] Payment/langganan otomatis belum ada; masa aktif diatur manual lewat `business_apps.active_until`
