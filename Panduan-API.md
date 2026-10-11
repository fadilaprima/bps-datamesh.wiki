<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Panduan API</h1>
<p>Spesifikasi lengkap ada pada <strong><code>contract_api.yaml</code></strong> (OpenAPI 3.0.3). Buka di <a href="https://editor.swagger.io/">Swagger Editor</a>. Setiap domain memiliki 12–13 endpoint (total 105 endpoint).</p>
<h2>Pola endpoint</h2>

Fungsi | Method | Path
-- | -- | --
Registrasi skema domain | POST | /api/v1/domains/{domain}/schemas
Skema aktif | GET | /api/v1/domains/{domain}/schemas/latest
Revisi skema | PATCH | /api/v1/domains/{domain}/schemas
Kirim data (ingest) | POST | /api/v1/domains/{domain}/submissions
Sampel dan keputusan audit | GET / POST | /api/v1/domains/{domain}/audit/...
Ambil data | GET | /api/v1/domains/{domain}/datasets/{id}
Ubah / hapus data | PUT / DELETE | /api/v1/domains/{domain}/datasets/{id}
Profil terpadu (stitching) | GET | /api/v1/social-economy/datasets/{nik}


&lt;!-- TODO: cocokkan path persis dengan contract_api.yaml --&gt;
<h2>Parameter pada pengiriman data</h2>
<ul>
<li><strong><code>reference_date</code></strong>: tanggal rujukan kapan fenomena data dikumpulkan di lapangan.</li>
<li><strong><code>source_id</code></strong>: kode angka instansi pengirim; menentukan status Wali Data. Lihat [[Tata Kelola Data]].</li>
</ul>
<h2>Contoh: profil terpadu per NIK</h2>
<pre><code class="language-bash">curl http://&lt;host&gt;:8000/api/v1/social-economy/datasets/&lt;NIK&gt;
</code></pre>
<p>Respons <code>200 OK</code> berupa satu JSON yang menggabungkan atribut dari delapan domain.</p>
<h2>Contoh: kirim data</h2>
<pre><code class="language-bash">curl -X POST "http://&lt;host&gt;:8081/api/v1/domains/penduduk/submissions" \
  -F "file=@penduduk_dummy.json" \
  -F "source_id=2" \
  -F "reference_date=2026-09-12"
</code></pre>
<p>Respons memuat jumlah <code>success</code> dan <code>fail</code>. Data yang ditolak dilaporkan pada atribut <code>errors</code>.</p>
&lt;!-- TODO: samakan nama field dan format request dengan implementasi; tambahkan contoh respons dan daftar kode status --&gt;</body></html><!--EndFragment-->
</body>
</html># Panduan API

Spesifikasi lengkap ada pada **`contract_api.yaml`** (OpenAPI 3.0.3). Buka di [[Swagger Editor](https://editor.swagger.io/)](https://editor.swagger.io/). Setiap domain memiliki 12–13 endpoint (total 105 endpoint).

## Pola endpoint

| Fungsi | Method | Path |
|---|---|---|
| Registrasi skema domain | `POST` | `/api/v1/domains/{domain}/schemas` |
| Skema aktif | `GET` | `/api/v1/domains/{domain}/schemas/latest` |
| Revisi skema | `PATCH` | `/api/v1/domains/{domain}/schemas` |
| Kirim data (ingest) | `POST` | `/api/v1/domains/{domain}/submissions` |
| Sampel dan keputusan audit | `GET` / `POST` | `/api/v1/domains/{domain}/audit/...` |
| Ambil data | `GET` | `/api/v1/domains/{domain}/datasets/{id}` |
| Ubah / hapus data | `PUT` / `DELETE` | `/api/v1/domains/{domain}/datasets/{id}` |
| Profil terpadu (stitching) | `GET` | `/api/v1/social-economy/datasets/{nik}` |

<!-- TODO: cocokkan path persis dengan contract_api.yaml -->

## Parameter pada pengiriman data

- **`reference_date`**: tanggal rujukan kapan fenomena data dikumpulkan di lapangan.
- **`source_id`**: kode angka instansi pengirim; menentukan status Wali Data. Lihat [[Tata Kelola Data]].

## Contoh: profil terpadu per NIK

```bash
curl http://<host>:8000/api/v1/social-economy/datasets/<NIK>
```

Respons `200 OK` berupa satu JSON yang menggabungkan atribut dari delapan domain.

## Contoh: kirim data

```bash
curl -X POST "http://<host>:8081/api/v1/domains/penduduk/submissions" \
  -F "file=@penduduk_dummy.json" \
  -F "source_id=2" \
  -F "reference_date=2026-09-12"
```

Respons memuat jumlah `success` dan `fail`. Data yang ditolak dilaporkan pada atribut `errors`.