<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pengujian</h1>
<h2>Koleksi Postman</h2>
<p>File <strong><code>Skripsi_DTSEN_Data_Mesh.json</code></strong>: buka Postman → <strong>Import</strong> → pilih file → seluruh endpoint termuat. Atur variabel alamat server (host dan port tiap domain), lalu jalankan <strong>Collection Runner</strong>.</p>
<h2>Hasil pengujian</h2>

Jenis | Cakupan | Hasil
-- | -- | --
Black-box | 37 kasus dasar pada 9 modul fungsi, dijalankan di seluruh domain: 268 skenario | 268 lolos (100%)
Integration | IT01: rantai 7 langkah API (registrasi skema, submisi, sampel audit, keputusan audit, revisi skema, PUT, DELETE); IT02: data stitching 8 domain | seluruhnya lolos
API contract | 105 endpoint, 420 assertion terhadap OpenAPI 3.0.3 (status, header, format JSON, skema body) | 420 lolos (100%), rata-rata respons 122 ms

</body></html><!--EndFragment-->
</body>
</html>