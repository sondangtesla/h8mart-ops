# 03 · TCO 12 Bulan + Keputusan Deployment · H8Mart Quick-Commerce Ops

**Nama:**

## 1. Opsi yang Dibandingkan

**Harga dan kurs (dicek 3 Des 2026):**

| Item | Harga | Sumber |
| --- | --- | --- |
| EC2 `t3.small` Linux, on-demand, Jakarta (ap-southeast-3) | US$0,0264/jam | AWS Price List API resmi, file `AmazonEC2/current/ap-southeast-3/index.csv` ([pricing.us-east-1.amazonaws.com](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/ap-southeast-3/index.csv)), berlaku sejak 1 Nov 2026 |
| Public IPv4 (in-use), Jakarta | US$0,005/jam | AWS Price List API, file `AmazonVPC/current/ap-southeast-3/index.csv`, berlaku sejak 17 Nov 2026 |
| EBS gp3, Jakarta | US$0,096/GB-bulan | AWS Price List API (EC2), berlaku sejak 1 Nov 2026 |
| EBS snapshot, Jakarta | US$0,05/GB-bulan | AWS Price List API (EC2), berlaku sejak 1 Nov 2026 |
| n8n Cloud **Pro** (10.000 eksekusi/bulan) | €50/bulan (bayar tahunan) | [n8n.io/pricing](https://n8n.io/pricing/) |
| Kurs USD | US$1 = Rp18.431 | JISDOR Bank Indonesia, 3 Des 2026 ([bi.go.id](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx)) |
| Kurs EUR | €1 = Rp20.092,98 (kurs jual) | Kurs Transaksi BI, 3 Des 2026 ([bi.go.id](https://www.bi.go.id/id/statistik/informasi-kurs/transaksi-bi/default.aspx)) |
| Tarif engineer (asumsi) | Rp75.000/jam | Sama dengan dokumen 02 |

**Kenapa n8n Cloud harus Pro, bukan Starter (2.500 eksekusi):** perkiraan eksekusi kita ±8.900 per bulan.
- Sinkron stok 96/hari × 30 = 2.880
- Order ±4.180
- Voucher dan refund ±610
- Pertanyaan merchant 360 × 2 (WF3b + WF3) = 720
- Panggilan tool MCP (WF2) ±460
- Digest 30

| Opsi | Bentuk | Biaya awal | Biaya bulanan | Biaya 12 bulan | Catatan kepatuhan / data |
| --- | --- | --- | --- | --- | --- |
| Cloud (n8n Cloud) | n8n Pro dikelola n8n. PostgreSQL, mock API, dan Kuma tetap butuh VPS (sama dengan opsi self-hosted) | Rp450.000 (setup 6 jam) | Rp1.621.727 | **Rp19.910.729** | Data n8n (termasuk isi eksekusi: order, pertanyaan merchant) disimpan di **Frankfurt, Jerman** (halaman harga n8n). Database `ops.*` harus dibuka ke internet agar bisa dijangkau n8n Cloud. |
| Self-hosted (VPS + Docker Compose) | AWS EC2 `t3.small` Jakarta, 20 GB gp3, Docker Compose + Caddy | Rp600.000 (setup 8 jam) | Rp767.078 | **Rp9.804.941** | Semua data tetap di region **Jakarta**. Hanya Caddy (80/443) yang terbuka; database tidak terbuka ke internet. |
| On-premise (server H8Mart) | Server tower kecil di kantor H8Mart | Rp26.200.000 (server Rp25.000.000 *asumsi* + setup 16 jam) | Rp1.204.000 | **Rp40.648.000** | Data di gedung sendiri. Backup dan keamanan fisik sepenuhnya tanggung jawab H8Mart. |

**Rumus per bulan:**
- **Self-hosted:**
  - Infra = (US$0,0264 + US$0,005) × 730 jam + 20 GB × US$0,096 + 10 GB snapshot × US$0,05 = **US$25,34 × Rp18.431 = Rp467.078**
  - Ditambah admin 4 jam × Rp75.000 = Rp300.000
  - Total **Rp767.078**
- **Cloud:**
  - €50 × Rp20.092,98 = Rp1.004.649
  - Ditambah VPS untuk database dan Kuma Rp467.078, plus admin 2 jam × Rp75.000 = Rp150.000
  - Total **Rp1.621.727**
- **On-premise** (semua angka *asumsi*):
  - Listrik 100 W × 24 jam × 30 hari = 72 kWh × Rp1.444,70 = ±Rp104.000
  - Internet dengan IP statis Rp500.000
  - Admin 8 jam × Rp75.000 = Rp600.000
  - Total **Rp1.204.000**
- **12 bulan** = biaya awal + 12 × biaya bulanan.

**Asumsi dan batasan:**
- Harga server on-premise belum ada harga resmi: halaman Dell Indonesia untuk PowerEdge T150/T160 hanya menampilkan "Contact Sales". Tarif listrik juga perlu dicek ke tarif PLN.
- Data transfer keluar AWS diabaikan karena volumenya kecil (pesan JSON dan Telegram).
- Domain memakai DuckDNS (gratis). Domain berbayar untuk produksi belum dihitung.
- LLM (±Rp1.100/bulan, dokumen 02) sama untuk ketiga opsi, jadi tidak ikut dibandingkan.

## 2. Keputusan & Justifikasi

**Dipilih: Self-hosted VPS (AWS EC2 Jakarta + Docker Compose + Caddy).**

1. **Biaya paling rendah.** Rp9,8 juta per 12 bulan, sekitar setengah dari n8n Cloud (Rp19,9 juta) dan seperempat dari on-premise (Rp40,6 juta). Dengan opsi Cloud pun, database dan Kuma tetap butuh server, jadi Cloud hanya menambah biaya.
2. **Teknis lebih aman dan sederhana.** Semua service berada di satu jaringan Docker dan saling memanggil dengan nama service (`postgres`, `mock-api`). Database dan endpoint MCP tidak terbuka ke internet (Caddy hanya meneruskan n8n dan memblokir `/mcp/*`). Dengan n8n Cloud, database `ops.*` harus dibuka ke internet.
3. **Syarat kepatuhan: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, Pasal 56** (transfer data pribadi ke luar wilayah hukum Indonesia).
   - `[ISI SETELAH MEMBACA PASAL 56: ringkasan 1–2 kalimat dengan kata-katamu sendiri]`
   - Sumber: salinan resmi di [peraturan.go.id](https://peraturan.go.id/id/uu-no-27-tahun-2022) / [peraturan.bpk.go.id](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022).
   - Relevansinya: data order dan pelanggan (`customer_id`, catatan pelanggan) yang lewat n8n Cloud akan disimpan di Frankfurt, artinya transfer ke luar Indonesia. Dengan VPS di region Jakarta, data n8n dan database tetap di Indonesia.
   - Catatan jujur: pertanyaan merchant tetap dikirim ke OpenAI. Karena itu tool MCP hanya mengirim angka agregat dan potongan catatan pelanggan, tanpa nama atau telepon.

## 3. Rencana Deployment (final)

| Item | Nilai |
| --- | --- |
| Penyedia & spesifikasi instance | AWS EC2 `t3.small` (2 vCPU, 2 GiB RAM) + swap 2 GiB, region Asia Pacific (Jakarta), Ubuntu Server 24.04 LTS, 20 GiB gp3. Security Group: 22 hanya My IP, 80/443 terbuka. |
| `compose.yaml`: service yang dijalankan | `n8n` + `task-runners` (2.44.7), `postgres`, `mock-api`, `postgrest`, `uptime-kuma`, ditambah `caddy` dari `compose.vps.yaml`. Dijalankan dengan `docker compose -f compose.yaml -f compose.vps.yaml up -d`. |
| Variabel penting di `.env` (tanpa nilai rahasia) | `DOMAIN_NAME`, `SSL_EMAIL`, `N8N_ENCRYPTION_KEY` (hasil `openssl rand -hex 32`), `PG_SUPERUSER_PASSWORD`, `PG_READER_PASSWORD`, `PG_WRITER_PASSWORD`, `MOCK_API_KEY`, `WEBHOOK_TOKEN`, `N8N_RUNNERS_AUTH_TOKEN` (semua dibuat baru dengan `openssl rand -hex 24`, tidak memakai nilai lab). `OPENAI_API_KEY` dan token bot hanya dimasukkan ke credential n8n. |
| Database n8n | SQLite bawaan di volume `n8n_data`. PostgreSQL hanya untuk data H8Mart (`core.*`, `ops.*`). |
| HTTPS (domain + reverse proxy + sertifikat) | Subdomain DuckDNS `[ISI].duckdns.org` → Public IPv4 EC2. Caddy 2 sebagai reverse proxy ke `n8n:5678`, sertifikat Let's Encrypt otomatis. `/mcp/*`, `/mcp-test/*`, `/mcp-server/*` diblokir (403). |
| Production URL yang dipanggil penilai | `https://[ISI].duckdns.org/webhook/order-created` (WF1), `.../webhook/kompensasi-refund` (WF4), `.../webhook/asisten-merchant` (WF3), semuanya dengan Header Auth. Token dikirim lewat DM, tidak ditulis di repo. |
| Backup (apa, seberapa sering, uji restore) | Rencana produksi: snapshot EBS harian (Data Lifecycle Manager, simpan 7 hari; ±10 GB → US$0,50/bulan, sudah masuk TCO). Workflow juga tersimpan sebagai JSON di git. Uji restore: workflow sudah diuji dengan import CLI di instance bersih (dry run 3 Des 2026, id tetap). Restore snapshot belum diuji karena VPS milestone hanya hidup sampai penilaian selesai. |

## 4. Bukti Verifikasi

| Bukti | File |
| --- | --- |
| Browser membuka editor n8n lewat HTTPS (gembok) | `evidence/deploy/01-browser-https.png` *(diisi 4 Des)* |
| `docker compose ps`: semua service Up | `evidence/deploy/02-docker-compose-ps.png` *(diisi 4 Des)* |
| Panggilan Production URL dari laptop: 200, 409, 403 tanpa token, 403 MCP | `evidence/deploy/03-curl-dari-luar.png` *(diisi 4 Des)* |
| Approval refund lewat Telegram Send and Wait di VPS | `evidence/wf4/20-21` *(diisi 4 Des)* |
| Chat merchant via Telegram (dijawab dan chat asing ditolak) | `evidence/wf3/15-17` *(diisi 4 Des)* |
