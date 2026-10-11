<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Instalasi dan Deployment</h1>
<p>Kode dilengkapi fitur <strong>Auto-Migrate Database</strong>. Administrator hanya perlu menarik kode terbaru, menyiapkan file konfigurasi, dan menjalankan skrip utama di dalam <code>screen</code> agar layanan tetap aktif di latar belakang.</p>
<h2>Prasyarat</h2>

Kebutuhan | Keterangan
-- | --
Git, Bash, screen | di server
Go | <!-- TODO: versi -->
PostgreSQL / Docker | <!-- TODO: versi dan cara menjalankan database -->


<h2>1. Konfigurasi jaringan dan firewall</h2>
<p>Sistem terdiri dari banyak microservice dengan port berbeda. Pastikan port <strong>8000</strong> dan <strong>8080–8090</strong> sudah dibuka pada firewall server (pada Azure: Network Security Group, aturan <em>Inbound</em>).</p>
<h2>2. Update repositori kode</h2>
<pre><code class="language-bash">cd ~/bps-datamesh
git pull origin main
</code></pre>
<h2>3. Penyiapan kredensial</h2>
<p>Demi keamanan, file kredensial tidak diunggah ke repositori. Administrator wajib mengunduh konfigurasi <strong><code>db.env</code></strong> dari pengembang, lalu menyimpannya di <em>root</em> proyek di server. Lihat [[Konfigurasi]].</p>
<h2>4. Menyalakan seluruh service</h2>
<p>Gunakan <code>screen</code> agar seluruh 8 domain service tidak mati saat terminal SSH ditutup:</p>
<pre><code class="language-bash"># masuk ke virtual terminal screen
screen -S datamesh

# beri hak akses dan jalankan skrip utama
chmod +x start-all.sh
./start-all.sh

# keluar tanpa mematikan aplikasi (detach): tekan Ctrl+A, lalu D
</code></pre>
<h2>5. Verifikasi</h2>
<p>Periksa salah satu domain, misalnya Kependudukan:</p>
<pre><code class="language-bash">curl -i http://&lt;host&gt;:8081/api/v1/domains/penduduk/schemas/latest
</code></pre>
<p>Respons <code>200 OK</code> berisi skema metadata domain menandakan layanan aktif.</p>
<p>Selanjutnya lihat [[Troubleshooting]] bila ada layanan yang tidak berjalan.</p></body></html><!--EndFragment-->
</body>
</html>