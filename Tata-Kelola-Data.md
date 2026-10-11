<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tata Kelola Data dan Aturan Bisnis</h1>
<p>Halaman ini mendefinisikan aturan sistem dalam menerima, menolak, dan menilai kualitas data.</p>
<h2>Parameter utama</h2>
<ul>
<li><strong><code>reference_date</code></strong>: tanggal rujukan kapan fenomena data dikumpulkan di lapangan. Berdasarkan logika SCD Type 2, data baru hanya membuat versi baru jika <code>reference_date</code> lebih mutakhir atau dikirim oleh instansi dengan otoritas lebih tinggi.</li>
<li><strong><code>source_id</code></strong>: kode angka institusi pengirim. Wajib diisi benar pada payload karena menentukan status Wali Data.</li>
</ul>
<h2>Kode <code>source_id</code> dan Wali Data</h2>
<p>Pengguna API memasukkan angka pada <code>source_id</code> saat POST/PUT data. Jika kode sesuai dengan domainnya sebagai Wali Data sah, <code>is_wali_data</code> otomatis bernilai <code>TRUE</code>.</p>

Domain | Kode dan instansi
-- | --
Kependudukan | 1 BPS · 2 Ditjen Dukcapil Kemendagri · 3 Lainnya
Pendidikan | 1 BPS · 2 Kemendikbudristek · 3 Lainnya
Wilayah | 1 BPS · 2 Ditjen Dukcapil Kemendagri · 3 Lainnya
Kesehatan | 1 BPS · 2 Kementerian Kesehatan · 3 BPJS Kesehatan · 4 Dinas Kesehatan · 5 Lainnya
Ketenagakerjaan | 1 BPS · 2 BPJS Ketenagakerjaan · 3 Lainnya
Kesejahteraan (Kementerian Sosial) | 1 BPS · 2 Kementerian Sosial · 3 Lainnya
Hunian | 1 BPS · 2 Kementerian PUPR · 3 PKP · 4 Lainnya
Energi | 1 BPS · 2 PT PLN (Persero) · 3 Kementerian ESDM · 4 Lainnya

</body></html><!--EndFragment-->
</body>
</html>