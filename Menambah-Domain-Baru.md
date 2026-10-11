# Menambah Domain Baru

Domain baru dapat ditambahkan **tanpa mengubah kode domain yang sudah berjalan**. Hal ini telah dibuktikan pada simulasi domain Pariwisata: 0 baris kode eksisting diubah dan 8 kontainer basis data eksisting tetap berjalan tanpa terputus.

1. Buat direktori `services/<domain-baru>/`.
2. Buat kontainer PostgreSQL baru dan konfigurasi `.env` untuk domain tersebut.
3. Buka port baru pada firewall (pada Azure: aturan *Inbound* NSG khusus untuk port tersebut).
4. Jalankan layanan domain baru.
5. Daftarkan skema kontrak data: `POST /api/v1/domains/<domain-baru>/schemas`. Status skema `ACTIVE` menandakan layanan siap beroperasi.