<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Troubleshooting dan Maintenance</h1>

Gejala | Tindakan
-- | --
Ingin kembali ke sesi layanan | screen -r datamesh
Ada service yang crash | periksa log, contoh domain Energi: cat ~/bps-datamesh/services/energi/output.log
ECONNRESET pada satu domain | layanan tersebut mati; domain lain tetap berjalan (terisolasi). Nyalakan ulang layanan itu
Skor data turun 10 poin | layanan referensi (mis. Kependudukan) tidak merespons atau data referensi tidak ditemukan
Data ditolak sebagai usang | periksa reference_date dan source_id; lihat [[Tata Kelola Data]]


&lt;!-- TODO: tambahkan error umum lain (port bentrok, gagal koneksi database, migrasi gagal) --&gt;</body></html><!--EndFragment-->
</body>
</html>