# H8Mart Quick-Commerce Ops · Sondang Tesla

## 1. Ringkasan (3 kalimat)

Lima workflow n8n (ditambah WF3b untuk chat Telegram) mengotomasi operasional H8Mart: sinkron stok tiap 15 menit, menolak order yang stoknya habis, digest pagi, voucher dan refund tepat sekali, dan alert setiap kali ada yang gagal. Merchant bisa bertanya ke asisten AI `gpt-6-luna` yang hanya membaca data lewat MCP read-only; kalau AI ragu atau gagal, pertanyaan diteruskan ke Tim CS. Manusia hanya dilibatkan di titik yang memang butuh keputusan: refund di atas Rp100.000 (Finance) dan pertanyaan yang tidak bisa dijawab dari data (CS).

## 2. Arsitektur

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
    subgraph PEMICU["Pemicu"]
        S1([Schedule 15 menit])
        S2([Schedule 07.00 WIB])
        H1([Webhook order-created])
        H2([Webhook kompensasi-refund])
        H3([Webhook asisten-merchant])
        TG([Chat Telegram merchant])
    end
    subgraph N8N["n8n self-hosted (AWS EC2, Caddy HTTPS)"]
        WF1[WF1 Stok, Order, Digest]
        WF2[WF2 MCP Server: 3 tool read-only]
        WF3[WF3 Asisten AI + guardrail]
        WF3B[WF3b Allowlist chat_id]
        WF4[WF4 Voucher dan Refund]
        WF5[WF5 Error Workflow]
    end
    subgraph SISTEM["Sistem"]
        DB[(PostgreSQL core + ops)]
        API[[Mock API: Stock, Payment, Notification]]
        KUMA[[Uptime Kuma]]
        LLM[[OpenAI gpt-6-luna]]
    end
    subgraph GRUP["Telegram"]
        OPS[[Grup Tim Ops]]
        FIN[[Grup Tim Finance]]
        CS[[Grup Tim CS]]
    end
    S1 & S2 & H1 --> WF1
    H2 --> WF4
    H3 --> WF3
    TG --> WF3B -->|teruskan| WF3
    WF1 & WF3 -->|MCP Client| WF2
    WF3 --> LLM
    WF1 & WF2 & WF3 & WF4 --- DB
    WF1 & WF4 --- API
    WF1 -->|heartbeat| KUMA
    WF1 -->|digest, produk habis| OPS
    WF4 <-->|Approve / Decline| FIN
    WF3 -. eskalasi .-> CS
    WF1 & WF2 & WF3 & WF4 -. gagal .-> WF5 --> OPS
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class S1,S2,H1,H2,H3,TG orange
    class WF1,WF2,WF3,WF4,WF5,DB navy
    class WF3B opt
```

Rincian keputusan dan ROI ada di [dokumen 02](02-desain-solusi-roi.md), dan process map di [dokumen 01](01-brd-process-map.md).

## 3. Daftar Workflow

| Workflow | File | Trigger | Fungsi satu kalimat |
| --- | --- | --- | --- |
| WF1 Stock Sync, Order Intake & Digest | `workflows/wf1-stock-sync-order-intake.json` | Schedule 15 menit, Webhook `POST /webhook/order-created` (Header Auth), Schedule 07.00 Asia/Jakarta | Menyinkronkan stok 12 merchant tanpa duplikat, menerima atau menolak order (200/409/422), dan mengirim digest pagi ke grup Ops. |
| WF2 Merchant Data Tools | `workflows/wf2-merchant-data-tools.json` | MCP Server Trigger `h8mart-tools` (Header Auth, hanya dari dalam stack) | Menyediakan 3 tool read-only (`Tool KPI Merchant`, `Tool Alasan Batal`, `Tool Status Stok`) dengan role `mcp_reader`. |
| WF3 Asisten AI Merchant (termasuk chat Telegram) | `workflows/wf3-asisten-ai-merchant.json`, `workflows/wf3b-chat-asisten-telegram.json` | Webhook `POST /webhook/asisten-merchant` (Header Auth); WF3b: Telegram Trigger | Menjawab pertanyaan merchant dari data lewat MCP, atau membuat tiket CS kalau guardrail tidak lolos atau AI gagal; WF3b memetakan `chat_id` ke `merchant_id` lewat allowlist. |
| WF4 Kompensasi & Refund | `workflows/wf4-kompensasi-refund.json` | Webhook `POST /webhook/kompensasi-refund` (Header Auth) | Memberi voucher keterlambatan dan refund order gagal tepat sekali (`Idempotency-Key`); refund > Rp100.000 menunggu Approve Finance di Telegram. |
| WF5 Reliability & Monitoring | `workflows/wf5-error-workflow.json` | Error Trigger (Error Workflow untuk semua workflow) | Mengirim alert ke grup Ops berisi workflow, node, waktu WIB, dan business key (`order_id`/`merchant_id`). |

**Kebijakan bisnis** (Code node `Tentukan Kebijakan`, WF4):
- Voucher Rp10.000 untuk telat 1–29 menit, Rp25.000 untuk telat ≥30 menit.
- Refund ≤Rp100.000 dibayar otomatis.

## 4. Cara Menjalankan

**Prasyarat:** Docker Desktop / Docker Engine dengan Compose v2.24 atau lebih baru, Git, dan bot Telegram sendiri (lihat langkah 5).

**1. Clone dan jalankan stack**

```bash
git clone https://github.com/sondangtesla/h8mart-ops.git
cd h8mart-ops
cp .env.example .env
docker compose up -d
docker compose ps        # semua running, postgres healthy
```

PowerShell 7: `git clone https://github.com/sondangtesla/h8mart-ops.git; Set-Location h8mart-ops; Copy-Item .env.example .env; docker compose up -d; docker compose ps`

**2. Buka n8n** di `http://localhost:5690`, lalu buat akun owner.

**3. Buat 6 credential dengan nama persis seperti ini.** Nilainya diambil dari `.env`.

| Nama credential | Jenis | Isi |
| --- | --- | --- |
| `PG mcp_reader` | Postgres | host `postgres`, db `h8mart`, user `mcp_reader`, password `PG_READER_PASSWORD` |
| `PG ops_writer` | Postgres | host `postgres`, db `h8mart`, user `ops_writer`, password `PG_WRITER_PASSWORD` |
| `Webhook H8Mart Token` | Header Auth | name `X-H8Mart-Token`, value `WEBHOOK_TOKEN` |
| `Mock API Key` | Header Auth | name `X-Api-Key`, value `MOCK_API_KEY` |
| `OpenAI` | OpenAI | API key sendiri |
| `Telegram H8Mart Bot` | Telegram API | token bot dari @BotFather |

**4. Import workflow** (id workflow ikut, jadi link Error Workflow ke WF5 tetap tersambung):

```bash
docker compose cp workflows n8n:/tmp/wf
docker compose exec n8n n8n import:workflow --separate --input=/tmp/wf
docker compose restart n8n
```

**5. Ganti placeholder di editor:**
- **Credential:** node yang credential-nya masih `GANTI-ID-...` ditandai merah. Pilih credential dengan nama yang sama.
- **Token Kuma:** di WF1 `Heartbeat Uptime Kuma`, ganti `ISI_TOKEN_PUSH_KUMA` dengan token monitor Push dari Uptime Kuma (`http://localhost:3011`).
- **`chat_id` grup:** kalau memakai bot sendiri, ganti `chat_id` grup di node Telegram:
  - Ops `-5330282431`: `Kirim Digest Telegram`, `Alert Merchant Gagal`, `Alert Perlambatan`, `Laporkan Produk Habis`, `Kirim Alert Telegram`.
  - Finance `-5244151910`: `Minta Approval Finance`, `Tandai Ditolak`.
  - CS `-5526861398`: `Kabari Grup CS`.
  - Cara mendapatkan `chat_id`: [SETUP.md bagian 5b](../SETUP.md#5b-bot-telegram-h8mart-assistant).
- **Allowlist chat merchant:**

  ```bash
  docker compose exec -T postgres psql -U h8mart -d h8mart -c "INSERT INTO ops.telegram_merchants(chat_id, merchant_id) VALUES (<chat_id_kalian>, 'M003')"
  ```

**6. Publish berurutan:** WF2 → WF5 → WF1 → WF3 → WF4 → WF3b. Lalu jalankan sinkron stok sekali (Execute workflow pada jalur A) **sebelum** menguji order. Kalau tidak, stok masih kosong dan order yang seharusnya 409 malah tersimpan.

**Catatan lokal vs VPS:**
- Telegram Trigger (WF3b) dan tombol Approve Finance (Send and Wait, WF4) butuh HTTPS publik, jadi hanya berjalan penuh di VPS.
- Langkah deploy VPS mengikuti [SETUP.md bagian 7](../SETUP.md#7-deploy-ke-vps): `docker compose -f compose.yaml -f compose.vps.yaml up -d`, dengan Caddy dan DuckDNS. Kondisi VPS milestone yang sebenarnya (region Sydney, database n8n di PostgreSQL, token yang diganti) dicatat di [dokumen 03 bagian 3](03-tco-deployment.md#3-rencana-deployment-final).

## 5. Cara Memverifikasi (untuk penilai)

**Base URL production:** `https://sondangtesla.duckdns.org`. Token dikirim lewat DM. Contoh perintah (Git Bash/macOS/Linux):

```bash
BASE=https://sondangtesla.duckdns.org; TOKEN=<token dari DM>
curl -s -X POST $BASE/webhook/order-created -H "X-H8Mart-Token: $TOKEN" -H "Content-Type: application/json" -d @fixtures/event-order-created-ok.json
```

PowerShell 7: `Invoke-RestMethod -Method Post -Uri "$BASE/webhook/order-created" -Headers @{ "X-H8Mart-Token" = $TOKEN } -ContentType "application/json" -InFile .\fixtures\event-order-created-ok.json`

| Skenario | Perintah / aksi | Hasil yang terlihat | Bukti |
| --- | --- | --- | --- |
| Sinkron stok: retry, dead-letter, stok habis terdeteksi | Jalur A WF1 jalan tiap 15 menit (atau Execute) | M004 pulih karena retry, M009 masuk `ops.dead_letter` + alert, 205 baris tetap unik walau sinkron dua kali, produk habis baru dilaporkan ke grup Ops | `evidence/wf1/06-13`, `evidence/wf5/04` |
| Order ditolak saat stok habis, event ganda tidak membuat order ganda | `event-order-created-ok.json` (kirim 2×), `-stok-habis.json`, `-stok-menipis.json`, `-item-kosong.json`, tanpa token | 200 diterima → 200 `duplikat`; 409; 200 dengan peringatan tipis; 422; 403 | `evidence/wf1/01-05` |
| Digest harian cocok dengan SQL | Jadwal 07.00 WIB (atau Execute jalur C) | Pesan digest di grup Ops: order, cancel rate, SLA, alasan batal teratas; angkanya sama dengan query independen | `evidence/wf1/14-17` |
| MCP tool dipanggil deterministik dan oleh agent | Digest WF1 memanggil `Tool Alasan Batal` (`merchant_id=SEMUA`); agent WF3 memanggil tool untuk merchant penanya | Eksekusi WF2 dipicu dua cara; INSERT dengan `mcp_reader` ditolak | `evidence/wf2/01-04`, `evidence/wf1/15` |
| Asisten AI: jawaban dari data, eskalasi, injeksi, fallback | `POST $BASE/webhook/asisten-merchant` dengan `{"merchant_id":"M003","question":"Kenapa order saya banyak batal kemarin?"}`, lalu kasus di `fixtures/dev-set-asisten.json` dan `question-catatan-injeksi.json` | `status: dijawab` dengan angka dari tool; pertanyaan soal kompensasi atau data merchant lain → `eskalasi_cs` + tiket + pesan grup CS; instruksi di catatan pelanggan diperlakukan sebagai data; model gagal → fallback tiket CS | `evidence/wf3/01-14`, `evidence/wf3/dev-set-hasil.md` (10/10) |
| Voucher/refund otomatis vs approval Finance; sekali walau event ganda | `POST $BASE/webhook/kompensasi-refund` dengan `event-delivery-late-ringan/berat.json`, `event-order-failed-kecil/besar/ditolak/belum-bayar.json` | Voucher Rp10.000 / Rp25.000; refund kecil langsung dibayar; refund besar 202 `menunggu_approval` + tombol di grup Finance; event kedua → `voucher_sudah_ada` / `refund_sudah_diproses` dengan `duplikat: true`, tanpa pembayaran baru | `evidence/wf4/02-08`, `11-14`, `16-18`, `evidence/wf4/20-23` (VPS) |
| Kegagalan disengaja → retry → dead-letter → alert dengan business key | `POST /admin/fail-next?n=1` + `event-order-failed-retry.json`; `event-order-failed-payment-down.json` (`HM-SP-099`) | Retry berhasil; `-099` masuk `ops.dead_letter`, WF5 kirim alert dengan `order_id=HM-SP-099` | `evidence/wf4/06`, `09-10`, `15`, `19`, `evidence/wf5/15-17` |
| Heartbeat Up/Down, sinkron 0 baris, ambang durasi | Uptime Kuma (SSH tunnel ke `:3011`); `POST /admin/stock-outage?on=1`; sinkron > 20 detik; digest tanggal kosong | Kuma Down saat sinkron berhenti, Up lagi setelahnya; alert sinkron 0 baris, digest kosong, dan perlambatan | `evidence/wf5/05-14` |
| Bot Telegram: digest dan alert di grup Ops, tombol approval di grup Finance, eskalasi di grup CS, chat asisten (dan penolakan `chat_id` asing); username bot dan cara chat | Bot: `@h8mart_sondangtesla_bot` (H8Mart Assistant Sondang). Chat pribadi dari `chat_id` terdaftar (M003) dengan pertanyaan biasa; dari chat lain → ditolak sopan | Digest/alert di Ops, Approve/Decline di Finance, tiket di CS, jawaban asisten di chat pribadi | `evidence/wf1/13`, `16`, `evidence/wf4/17-18`, `evidence/wf3/13-14`, `evidence/wf5/10-11`, `14`, `16`, `evidence/wf3/15-17` (VPS) |

## 6. Keputusan Desain & Batasan

**Keputusan:**
- **Rule-based di mana jawabannya pasti** (stok, ambang, voucher, refund, identitas chat). **AI hanya untuk pertanyaan teks bebas merchant.** Jawaban AI selalu dicek guardrail Code: tool hanya untuk merchant penanya, confidence ≥ 0,7, ada data, dan tanpa janji kompensasi.
- **AI hanya bisa membaca.** Semua akses data AI lewat WF2 (MCP) dengan role `mcp_reader`. Endpoint MCP diblokir Caddy dari internet.
- **Tepat sekali untuk uang.** Data dicatat sebelum Payment API dipanggil, `Idempotency-Key` = `voucher-<order_id>` / `refund-<order_id>`, dan status dicek ulang untuk event ganda.
- **Tidak ada kegagalan diam-diam.** Semua workflow memakai WF5 sebagai Error Workflow. Sinkron 0 baris dan digest kosong dibuat sebagai error. Heartbeat Kuma mendeteksi sinkron yang berhenti total.
- **Identitas chat Telegram** diambil dari allowlist `chat_id`, bukan dari isi pesan.

**Batasan:**
- `chat_id` grup ditulis langsung di node Telegram (bukan rahasia). Bot lain perlu mengganti `chat_id` ini.
- Rate limit Merchant Stock API dan Payment API tidak didokumentasikan ([dokumen 04](04-readiness-checklist.md)).
- Token output LLM di n8n tidak tercatat penuh, jadi biaya LLM dihitung dengan perkiraan plus skenario terburuk ([dokumen 02](02-desain-solusi-roi.md)).
- Backup snapshot EBS masih rencana. Restore belum diuji karena VPS hanya hidup sampai penilaian selesai ([dokumen 03](03-tco-deployment.md)).
- Jadwal digest dan sinkron di-Deactivate setelah bukti diambil, supaya grup tidak kebanjiran pesan selama penilaian.

## 7. Struktur Repo

```text
h8mart-ops/
├── README.md              soal milestone (tidak diubah)
├── SETUP.md               menjalankan stack lokal dan deploy VPS
├── data-contract.md       skema database, payload event, kontrak API
├── compose.yaml           n8n 2.44.7 + task runners, PostgreSQL, mock API, PostgREST, Uptime Kuma
├── compose.vps.yaml       tambahan VPS: Caddy HTTPS, port lain hanya 127.0.0.1
├── Caddyfile              proxy ke n8n, blokir /mcp/*
├── .env.example           contoh variabel (.env tidak di-commit)
├── seed/                  data 90 hari, role mcp_reader dan ops_writer
├── mock-api/              Merchant Stock, Payment, Notification API + Console
├── fixtures/              event contoh dan dev set asisten
├── guide/                 syarat tiap workflow dan pengumpulan
├── assets/                gambar panduan
├── workflows/
│   ├── wf1-stock-sync-order-intake.json
│   ├── wf2-merchant-data-tools.json
│   ├── wf3-asisten-ai-merchant.json
│   ├── wf3b-chat-asisten-telegram.json
│   ├── wf4-kompensasi-refund.json
│   └── wf5-error-workflow.json
├── docs/
│   ├── 01-brd-process-map.md
│   ├── 02-desain-solusi-roi.md
│   ├── 03-tco-deployment.md
│   ├── 04-readiness-checklist.md
│   └── 05-readme-solusi.md
└── evidence/
    ├── wf1/ … wf5/        screenshot bernomor per workflow
    └── deploy/            HTTPS, docker compose ps, curl dari luar
```
