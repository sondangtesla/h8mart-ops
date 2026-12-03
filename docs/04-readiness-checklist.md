# 04 · Governance & Readiness Checklist · H8Mart Quick-Commerce Ops

**Nama:**

Status: **Siap** = sudah diuji dan ada buktinya. **Belum** = baru bisa dibuktikan setelah deploy VPS (4 Des 2026); bukti yang direncanakan ditulis di kolom Bukti.

## 1. Credential & Akses

| Pemeriksaan | Status | Bukti |
| --- | --- | --- |
| Semua credential disimpan di n8n Credentials, bukan di node/Code/repo | Siap | Semua node memakai 6 credential bernama: `PG mcp_reader`, `PG ops_writer`, `Webhook H8Mart Token`, `Mock API Key`, `OpenAI`, `Telegram H8Mart Bot`. Di export, id-nya diganti placeholder `GANTI-ID-...` (cek `"credentials"` di `workflows/*.json`). Tidak ada key di Code node. |
| Role DB dipisah: `mcp_reader` (read-only) untuk WF2 dan membaca di WF3, `ops_writer` untuk menulis `ops.*` | Siap | WF2 hanya memakai `PG mcp_reader`. WF3 membaca lewat MCP (WF2) dan menulis tiket dengan `PG ops_writer`. WF1/WF4 menulis dengan `PG ops_writer`. Uji INSERT memakai `mcp_reader` ditolak: `evidence/wf2/02-insert-mcp-reader-ditolak.png`. |
| Webhook dilindungi Header Auth | Siap | `Webhook order.created` (WF1), `Terima Event` (WF4), `Terima Pertanyaan` (WF3), dan `MCP Server Trigger` (WF2) memakai credential `Webhook H8Mart Token`. Uji tanpa token → 403 (dry run 3 Des). Di VPS: `evidence/deploy/03-curl-dari-luar.png`. |
| `.env` tidak ada di repo; `.env.example` tanpa nilai nyata | Siap | `.gitignore` memuat `.env`, `.env.*` (kecuali `.env.example`), `credentials*.json`, `*.pem`, `*.key`. `git ls-files` hanya menampilkan `.env.example`. Di VPS, password dibuat baru dengan `openssl rand`. |
| Token push Uptime Kuma diganti `ISI_TOKEN_PUSH_KUMA` di JSON export sebelum commit | Siap | `workflows/wf1-stock-sync-order-intake.json`, node `Heartbeat Uptime Kuma`: URL `.../api/push/ISI_TOKEN_PUSH_KUMA?...`. |
| Token bot Telegram hanya di credential n8n (bukan repo, export, screenshot) | Siap | Hanya ada di credential `Telegram H8Mart Bot`. Sebelum setiap commit, export dan screenshot di-scan dengan pola token bot (`[0-9]{8,10}:[A-Za-z0-9_-]{35}`) dan key OpenAI (`sk-`): 0 temuan. |
| Chat Telegram dibatasi allowlist `chat_id` ke `merchant_id`; chat asing ditolak | Belum | Sudah dibangun di WF3b: `Cek Allowlist` (`ops.telegram_merchants`, credential `PG mcp_reader`), lalu `Chat Terdaftar?`, lalu `Balas Chat Asing`. Telegram Trigger butuh HTTPS, jadi uji di VPS. Bukti rencana: `evidence/wf3/15-17` (chat terdaftar dijawab, chat asing ditolak). |
| Akses ke instance n8n dibatasi (user/owner, port yang terbuka) | Belum | Rancangan sudah diuji di dry run 3 Des: `compose.vps.yaml` hanya membuka 80/443 lewat Caddy; service lain bind `127.0.0.1`; n8n tanpa port publik. `Caddyfile` memblokir `/mcp/*`, `/mcp-test/*`, `/mcp-server/*` (403). Owner account dibuat sesaat setelah n8n hidup. Security Group: 22 hanya My IP, 80/443 terbuka. Bukti rencana: `evidence/deploy/01-03`. |

## 2. Kesiapan Sistem Existing

| Sistem | Cara terhubung | Rate limit / SLA yang diketahui | Perilaku bila down | Siapa dihubungi |
| --- | --- | --- | --- | --- |
| Merchant Stock API | HTTP `http://mock-api:8080`, header `X-Api-Key` (credential `Mock API Key`), timeout 10 detik | Rate limit tidak didokumentasikan. Beban kita kecil: 12 panggilan per 15 menit. Perilaku yang diketahui (`data-contract.md`): M004 gagal sementara, M007 lambat ±2,5 detik, M009 selalu 500. | Retry On Fail 3×. Kalau tetap gagal → `ops.dead_letter` + alert Ops; merchant lain tetap jalan (`evidence/wf1/10`, `evidence/wf5/04`). Kalau API menjawab 200 tapi kosong → `Gagal: Sinkron 0 Baris` → alert (`evidence/wf5/05-06`). Kalau sinkron lambat > 20 detik → `Alert Perlambatan` (`evidence/wf5/09`). | Tim Ops, lalu tim IT merchant terkait |
| Payment API | HTTP `mock-api`, `X-Api-Key` + `Idempotency-Key` per tindakan (`voucher-<order_id>`, `refund-<order_id>`) | Rate limit tidak didokumentasikan. Key yang sama dijawab dengan hasil lama (`replayed: true`), jadi aman diulang. | 503 → Retry On Fail. Kalau tetap gagal → `ops.dead_letter` + `Gagal: Payment` → alert WF5 dengan `order_id` (`evidence/wf4/06`, `09-10`, `evidence/wf5/15-17`). Data dicatat sebelum membayar, jadi tidak hilang. | Tim Finance + vendor payment gateway |
| Notification (mock API) | HTTP `mock-api`, `X-Api-Key` | Tidak didokumentasikan | On Error Continue: gagal notifikasi tidak menggagalkan voucher/refund yang sudah dibayar. Alert utama tetap lewat Telegram. | Tim Ops |
| Telegram Bot API (digest, alert, approval, chat) | Credential `Telegram H8Mart Bot`; 3 grup tim + chat merchant | Batas Telegram sekitar 30 pesan/detik per bot dan 20 pesan/menit per grup (FAQ bot Telegram). Volume kita jauh di bawah itu. | Digest dan alert: Retry On Fail (jeda 2 detik). Pesan sampingan: On Error Continue. Kalau Telegram mati, alert tetap terlihat di Executions WF5 dan ikut dikirim lewat Notification API (`Kirim Alert Notification`). | Tim Ops |
| PostgreSQL | Nama service `postgres:5432`, dua role (`mcp_reader`, `ops_writer`) | Satu instance di VPS yang sama, tanpa SLA | Node gagal → Error Workflow WF5 → alert Ops. Upsert dan key unik (`idempotency_key`) membuat eksekusi ulang aman. Data di volume `postgres_data`. | Engineer (aku) |
| LLM provider | OpenAI `gpt-6-luna` lewat credential `OpenAI` | Mengikuti tier akun (key dari instruktur) | `Asisten Merchant` retry 2× (jeda 2 detik). Kalau tetap gagal → `Fallback: AI Gagal` → tiket CS + grup CS. Merchant tetap dapat balasan "diteruskan ke CS" (`evidence/wf3/07-08`, `14`). | Tim CS (menjawab manual), lalu pemilik key |

## 3. Pra-Production

| Pemeriksaan | Status | Bukti |
| --- | --- | --- |
| Error Workflow terpasang di semua workflow | Siap | `settings.errorWorkflow` = id WF5 di WF1, WF2, WF3, WF3b, WF4 (`workflows/*.json`). WF5 sendiri adalah Error Workflow. Contoh: `evidence/wf5/02-executions-wf5.png`. Di VPS, import CLI mempertahankan id ini (dry run 3 Des). |
| Retry dan dead-letter diuji dengan kegagalan disengaja | Siap | Merchant: M004 pulih karena retry, M009 masuk dead-letter (`evidence/wf1/10`, `evidence/wf5/04`). Payment: `/admin/fail-next` pulih karena retry (`evidence/wf4/06`), order `HM-SP-099` masuk dead-letter (`evidence/wf4/09`, `15`). |
| Heartbeat + deteksi sinkron 0 baris / digest kosong + ambang durasi | Siap | Kuma Down dan Up: `evidence/wf5/07-08`. Sinkron 0 baris: `evidence/wf5/05-06`, `11`. Digest kosong: `evidence/wf5/12-14`. Durasi > 20 detik: `evidence/wf5/09-10`. |
| Data pelanggan di log/alert tidak berlebihan (masking) | Siap | Alert WF5 hanya berisi workflow, node, waktu, business key (`order_id`/`merchant_id`), dan pesan error maks. 400 karakter (`Susun Pesan Alert`). Database tidak menyimpan nama/telepon pelanggan (`core.customers` hanya `customer_id`, `zone`). Tool MCP mengembalikan angka agregat per merchant. Catatan pelanggan diberi label `TIDAK_TEPERCAYA`, hanya untuk merchant yang bertanya, dan tidak ikut di digest `SEMUA`. |
| Rencana rollback / Unpublish | Siap | Satu workflow bermasalah → **Unpublish** di editor; workflow lain tetap jalan. Perubahan buruk → import ulang versi terakhir dari `workflows/*.json` (git) dengan `n8n import:workflow`; id tetap sama sehingga link Error Workflow tidak putus. Jadwal yang mengganggu cukup di-**Deactivate** node Schedule-nya. |
| Biaya token LLM dipantau | Siap | Token per eksekusi tercatat di node `OpenAI Chat Model` (Executions). Dari 16 eksekusi: ±1.227 token input dan ±99 token output per pertanyaan, ±US$0,06/bulan (dokumen 02 bagian 3). Pengendali biaya: retry dibatasi 2×, AI hanya dipanggil untuk pertanyaan yang valid dari merchant terdaftar. Batas: key milik instruktur, jadi alert budget di dashboard OpenAI tidak bisa aku pasang. |
