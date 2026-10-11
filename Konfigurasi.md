<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Konfigurasi</h1>
<h2>File kredensial <code>db.env</code></h2>
<p>File <code>db.env</code> <strong>tidak disimpan di repositori</strong>. Dapatkan dari pengembang, simpan di <em>root</em> proyek di server. 
<h2>Basis data per domain</h2>
<p>Setiap domain memiliki basis data PostgreSQL sendiri:</p>

Domain | Basis data 
-- | --
Wilayah | DB_WILAYAH
Kependudukan | DB_KEPENDUDUKAN
Kesejahteraan | DB_KESEJAHTERAAN
Hunian | DB_HUNIAN
Energi | DB_ENERGI
Kesehatan | DB_KESEHATAN
Pendidikan | DB_PENDIDIKAN
Ketenagakerjaan | DB_KETENAGAKERJAAN
