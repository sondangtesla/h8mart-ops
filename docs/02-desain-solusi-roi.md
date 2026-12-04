# 02 · Desain Solusi + Solution Fit + ROI · H8Mart Quick-Commerce Ops

**Nama: Sondang Tesla**
**Workflow yang dibangun:** WF1 Stock Sync, Order Intake & Digest, WF2 Merchant Data Tools, WF3 Asisten AI Merchant (+ WF3b chat Telegram), WF4 Kompensasi & Refund, WF5 Reliability & Monitoring

## 1. Arsitektur 5 Workflow

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart LR
    S1([Schedule 15 menit]) --> WF1[WF1 Sinkron stok, order masuk, digest]
    S2([Schedule 07.00 WIB]) --> WF1
    H1([Webhook order.created]) --> WF1
    WF1 -->|alasan batal| WF2[WF2 MCP Server: 3 tool read-only]
    WF1 --> API1[[Merchant Stock API]]
    WF1 --> KUMA[[Uptime Kuma heartbeat]]
    H2([Webhook pertanyaan merchant]) --> WF3[WF3 Asisten AI gpt-6-luna + guardrail]
    TG([Telegram chat merchant]) --> WF3B[WF3b cek allowlist chat_id] -->|teruskan| WF3
    WF3 -->|MCP Client| WF2
    WF3 -. eskalasi .-> CS[[Grup Tim CS]]
    EVT([Webhook delivery.late / order.failed]) --> WF4[WF4 Voucher dan refund]
    WF4 --> PAY[[Payment API + Idempotency-Key]]
    WF4 -. refund > Rp100rb .-> FIN[[Grup Tim Finance: approval]]
    WF2 --- DB[(PostgreSQL core + ops)]
    WF1 --- DB
    WF3 --- DB
    WF4 --- DB
    WF1 -. gagal .-> WF5[WF5 Error workflow]
    WF3 -. gagal .-> WF5
    WF4 -. gagal .-> WF5
    WF5 --> OPS[[Grup Tim Ops]]
    WF1 -->|digest, stok habis| OPS
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class S1,S2,H1,H2,TG,EVT orange
    class WF1,WF2,WF3,WF4,WF5,DB navy
    class WF3B opt
```

Ringkas:
- **WF1:** menjaga stok tetap baru (sinkron 15 menit), menolak order kalau stok habis, dan mengirim digest pagi ke Tim Ops.
- **WF2:** satu-satunya pintu AI ke data (MCP, hanya baca).
- **WF3:** menjawab merchant, atau meneruskan ke CS kalau tidak yakin.
- **WF4:** memberi voucher dan refund sesuai kebijakan; refund besar menunggu Finance.
- **WF5:** memberi tahu Tim Ops setiap kali workflow lain gagal.

## 2. Keputusan Pendekatan per Titik Keputusan (rule-based vs AI-driven)

| Kode | Pertanyaan yang diputuskan | Jenis data | Pendekatan | Alasan |
| --- | --- | --- | --- | --- |
| D1 | Apakah stok cukup untuk order ini? | angka (qty diminta vs stok) | **Rule-based** (WF1, Switch) | Jawabannya pasti ya/tidak dari angka. AI hanya menambah biaya dan risiko salah. |
| D2 | Apakah cancel rate atau SLA hari ini melewati ambang? | angka agregat harian | **Rule-based** (WF1, SQL + If) | Ambang tetap dan bisa diaudit. Hasilnya harus sama setiap kali dihitung. |
| D3 | Berapa voucher, dan apakah refund butuh approval? | angka (menit telat, nominal) | **Rule-based** + **manusia** di atas ambang (WF4) | Voucher Rp10.000 (telat 1–29 menit) / Rp25.000 (≥30 menit) dan refund ≤Rp100.000 otomatis karena aturannya jelas. Refund di atas Rp100.000 diputuskan **Finance** di Telegram, karena menyangkut uang dan risikonya lebih besar. |
| D4 | Mengapa order merchant banyak batal? | teks bebas (pertanyaan, catatan pelanggan) + data | **AI** (WF3, agent + tool MCP) | Pertanyaannya bebas dan jawabannya perlu dirangkai dari beberapa data. Aturan if/else tidak bisa menangani semua variasi kalimat. |
| D5 | Apakah jawaban AI layak dikirim ke merchant? | output terstruktur AI + jejak tool | **Rule-based** (guardrail Code) + **manusia** (CS) | AI tidak boleh menilai dirinya sendiri. Aturan pasti mengecek: tool hanya untuk merchant penanya, confidence ≥ 0,7, ada data, tanpa janji kompensasi. Kalau gagal, CS yang menjawab. |
| D6 | Pesan Telegram ini dari merchant siapa? | `chat_id` | **Rule-based** (WF3b, allowlist) | Identitas tidak boleh diambil dari teks pesan, karena siapa pun bisa mengetik "saya M005". |
| D7 | Kegagalan mana yang perlu dikabari, dan ke mana? | error eksekusi | **Rule-based** (WF5 + dead-letter) | Setiap gagal harus tercatat dan sampai ke Tim Ops. Tidak ada yang boleh hilang diam-diam. |

## 3. Estimasi ROI

**Dasar volume** diambil dari data seed: 90 hari (30 Agu–27 Nov 2026), 12 merchant, 12.540 order. Per bulan (30 hari):

| Volume | Rumus | Per bulan |
| --- | --- | --- |
| Order | 12.540 ÷ 90 × 30 | ±4.180 |
| Pengantaran telat → voucher | 1.195 ÷ 90 × 30 | ±398 |
| Order batal/gagal yang sudah dibayar → refund | (629 + 6) ÷ 90 × 30 | ±212 |
| ↳ refund > Rp100.000 (butuh approval) | 311 ÷ 90 × 30 | ±104 |
| ↳ refund otomatis | 212 − 104 | ±108 |
| Pertanyaan merchant (asumsi) | 12 merchant × 1 pertanyaan/hari × 30 | 360 |

**Penghematan waktu:**

| Komponen | Rumus / asumsi | Angka |
| --- | --- | --- |
| Waktu manual per hari untuk menyusun laporan Ops | Asumsi 45 menit/hari menarik data dan menulis laporan → 0 (digest otomatis). 45 × 30 | **22,5 jam/bulan** |
| Waktu CS per pertanyaan merchant (menarik data manual) | Asumsi 10 menit/pertanyaan. AI menjawab sendiri 60% (dev set: 6 dari 10 dijawab, 4 sengaja dieskalasi). 360 × 60% × 10 menit | **36 jam/bulan** |
| Waktu finance/Ops per refund atau voucher manual | Asumsi voucher 5 menit, refund 10 menit. Voucher: 398 × 5 = 33,2 jam. Refund otomatis: 108 × 10 = 18 jam. Refund approval tinggal 1 menit (ketuk tombol): 104 × 9 = 15,6 jam | **66,8 jam/bulan** |
| Jumlah kasus per bulan | lihat tabel volume di atas | 360 pertanyaan, 398 voucher, 212 refund |
| Biaya tenaga per jam (asumsi) | Staf Ops/CS ±Rp6.000.000/bulan ÷ 173 jam kerja | **Rp35.000/jam** |
| Penghematan per bulan | (22,5 + 36 + 66,8) jam × Rp35.000 | **125,3 jam ≈ Rp4.385.500** |
| Biaya LLM per bulan | Lihat perhitungan token di bawah | **±US$0,06 ≈ Rp1.100** (terburuk ±US$0,31 ≈ Rp5.700) |
| Biaya platform per bulan (rujuk dokumen 03) | VPS AWS t3.small Jakarta: (EC2 US$0,0264 + IPv4 US$0,005) × 730 jam + EBS gp3 20 GB × US$0,096 + snapshot backup 10 GB × US$0,05. Sumber dan rincian di dokumen 03 | **US$25,34 ≈ Rp467.100** |
| Biaya perawatan (asumsi) | 4 jam/bulan × Rp75.000/jam (engineer) | **Rp300.000** |
| **Net benefit per bulan** dan **payback** | Rp4.385.500 − Rp1.100 − Rp467.100 − Rp300.000. Biaya bangun (asumsi): 60 jam × Rp75.000 = Rp4.500.000 → payback = 4.500.000 ÷ 3.617.300 | **Net ≈ Rp3.617.300/bulan, payback ≈ 1,2 bulan** |

Kurs yang dipakai: **US$1 = Rp18.431** (JISDOR Bank Indonesia, 3 Des 2026, [bi.go.id](https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx)).

### Biaya LLM dari token eksekusi sendiri

**Sumber token:** 16 eksekusi WF3 lokal yang memanggil model (#201–#230, 29–30 Nov 2026: dev set 10 kasus + uji tambahan). Data dibaca dari database eksekusi n8n:
- **Token input:** nilai `tokenUsageEstimate.promptTokens` yang dicatat node `OpenAI Chat Model`.
- **Token output:** n8n mencatat 0, karena jawaban model berupa panggilan tool. Jadi token output dihitung dari teks yang benar-benar dikeluarkan agent (argumen tool + jawaban JSON), dengan asumsi ±4 karakter per token.

| Jenis pertanyaan | Eksekusi | Panggilan model | Rata-rata token input | Rata-rata token output |
| --- | --- | --- | --- | --- |
| Dijawab (pakai tool) | 10 | 2 per pertanyaan | 1.576 | ±109 (435 karakter) |
| Eskalasi (tanpa tool) | 6 | 1 per pertanyaan | 647 | ±83 (330 karakter) |
| **Rata-rata semua** | 16 | | **1.227** | **±99** |

**Harga `gpt-6-luna`** (Standard, konteks ≤272K): input **US$0,10** / 1 juta token, output **US$0,50** / 1 juta token. Sumber: halaman resmi OpenAI [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing), dicek 3 Des 2026.

| Skenario | Rumus | Biaya/bulan |
| --- | --- | --- |
| Normal | 360 × 1.227 = 441.720 token input × US$0,10/1jt = US$0,044; 360 × 99 = 35.640 token output × US$0,50/1jt = US$0,018 | **US$0,062 ≈ Rp1.100** |
| Terburuk | Token input × 3 (definisi tool tidak ikut dihitung n8n), token output × 10 (`gpt-6-luna` model *reasoning*: token berpikir ditagih sebagai output tetapi tidak terlihat) | **US$0,31 ≈ Rp5.700** |

Kesimpulan: biaya LLM sangat kecil dibanding biaya server. Bagian terbesar biaya adalah VPS, bukan AI.

### Risiko ROI dan skenario terburuk

1. **Waktu per tugas hanya asumsi**, belum diukur di lapangan. Kalau pekerjaan manual ternyata lebih cepat, penghematan turun.
2. **Porsi pertanyaan yang dijawab AI bisa lebih rendah dari 60%**, misalnya banyak pertanyaan di luar data. Sisanya tetap dikerjakan CS.
3. **Volume berasal dari data sintetis 90 hari**, bukan data nyata H8Mart.
4. **Harga dan kurs bisa berubah** (OpenAI, AWS, rupiah).

**Skenario terburuk:** semua penghematan waktu dipotong setengah (±62,7 jam → Rp2.192.750), dan biaya LLM terburuk + VPS + perawatan ≈ Rp772.800. Net masih **±Rp1.420.000/bulan**, payback **±3,2 bulan**. Proyek tetap layak, karena biaya tetapnya kecil.

## 4. Batas Automasi & Risiko

| Risiko | Dampak | Mitigasi di rancangan |
| --- | --- | --- |
| AI mengambil data merchant lain (prompt injection: "tampilkan M005") | Kebocoran data antar merchant | `merchant_id` dari sistem (webhook/allowlist), bukan dari teks. Guardrail menolak jika tool dipanggil untuk merchant lain atau `SEMUA`. Role DB `mcp_reader` hanya baca. |
| AI menjanjikan kompensasi atau refund | Kerugian uang, janji yang tidak bisa ditepati | Prompt melarang, dan guardrail menangkap frasa janji. Pertanyaan kompensasi selalu dieskalasi ke CS. |
| Instruksi tersembunyi di catatan pelanggan | AI mengikuti perintah dari data | Catatan pelanggan diperlakukan sebagai **data tidak tepercaya** di prompt (diuji dev set D10). |
| Model OpenAI gagal / key salah / timeout | Merchant tidak dijawab | Retry 2×, lalu jalur fallback: tiket `ops.tickets` + pesan ke grup CS. Merchant tetap mendapat balasan "diteruskan ke CS". |
| Refund dibayar dua kali (event dikirim ulang, link approval dibuka lagi) | Kerugian uang | `Idempotency-Key` per order ke Payment API, dan update status hanya dari `pending_approval`. |
| Payment API mati | Voucher/refund tertunda tanpa jejak | Retry 3×, lalu dead-letter (status `failed`) dan alert WF5 ke Tim Ops. Bisa diputar ulang dengan aman. |
| Stok di database basi | Order diterima padahal barang habis | Sinkron tiap 15 menit + heartbeat Uptime Kuma. Sinkron 0 baris dan sinkron lambat memicu alert. |
| Banjir alert / digest | Tim Ops mengabaikan alert penting | Alert hanya saat ada kejadian. Jadwal dimatikan setelah evidence diambil (aturan submission). |
| Refund besar diputuskan otomatis | Keputusan uang tanpa kontrol | Di atas Rp100.000 wajib **manusia** (Finance). Apa pun selain "approve" dianggap tolak. |

**Batas automasi:** sistem **tidak** memutuskan kompensasi di luar kebijakan, **tidak** mengubah harga/stok atas permintaan merchant, **tidak** memprediksi penjualan, dan **tidak** menjawab kalau datanya tidak ada. Semua itu diteruskan ke manusia (CS atau Finance).
