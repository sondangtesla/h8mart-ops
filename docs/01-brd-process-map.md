# 01 · BRD Ringkas + Process Map As-Is / To-Be · H8Mart Quick-Commerce Ops

**Nama: Sondang Tesla**

Angka di dokumen ini diambil dari data seed: 90 hari (30 Agu–27 Nov 2026), 12 merchant, 12.540 order. Kode keputusan D1–D7 sama dengan tabel keputusan di [dokumen 02](02-desain-solusi-roi.md#2-keputusan-pendekatan-per-titik-keputusan-rule-based-vs-ai-driven).

## 1. BRD Ringkas

| Item | Isi | Sumber |
| --- | --- | --- |
| Masalah bisnis | **M1 Stok tidak sinkron.** Pelanggan memesan barang yang ternyata habis.<br>**M2 SLA 30 menit terlewat.** Voucher diberikan manual lewat spreadsheet.<br>**M3 Refund manual,** kadang dibayar dua kali.<br>**M4 Merchant bertanya ke CS,** lalu CS menarik data manual.<br>**M5 Tidak ada yang tahu** kalau laporan atau sinkron stok berhenti. | Skenario README bagian 1, poin 1–5. Data seed: 152 order batal karena `stok_habis`; 1.195 dari 11.715 pengantaran (10,2%) melewati janji waktu; 629 order batal sudah dibayar sehingga perlu refund; 6 order gagal masih `captured`. |
| Tujuan & ukuran keberhasilan | 1. Order dengan stok habis ditolak di depan (409), sehingga 0 order baru batal karena stok yang salah.<br>2. Stok paling lama 15 menit tertinggal.<br>3. 100% pengantaran telat dapat voucher dalam 1 menit, tepat sekali.<br>4. Refund dibayar tepat sekali (0 dobel); refund > Rp100.000 lewat Finance.<br>5. Sekitar 60% pertanyaan merchant dijawab AI tanpa CS.<br>6. Gagal atau berhenti diketahui Tim Ops dalam ≤15 menit. | Target ditetapkan di dokumen ini. Angka 60% dari dev set WF3 (6 dari 10 dijawab). |
| Stakeholder & actor | Tim Ops (stok, digest, alert), Tim Finance (approval refund), Tim CS (eskalasi merchant), merchant (12, tiga zona), pelanggan, kurir. Sistem: Merchant Stock API, Payment API, Notification API, bot Telegram H8Mart Assistant. | Skenario README, tabel "Satu hari di H8Mart". |
| Volume & frekuensi | Per bulan: ±4.180 order, ±398 pengantaran telat, ±212 refund (±104 di atas Rp100.000), ±360 pertanyaan merchant (asumsi). Sinkron stok tiap 15 menit untuk 12 merchant; digest 1× sehari 07.00 WIB. | Data seed (rumus di dokumen 02 bagian 3). |
| Aturan bisnis BR1 | Order hanya diterima kalau stok setiap item **cukup**. Kalau ada yang kurang, order ditolak 409 "stok habis". | Skenario README: order diterima (200) atau ditolak (409). |
| Aturan bisnis BR2 | Telat 1–29 menit: voucher Rp10.000. Telat ≥30 menit: voucher Rp25.000. Satu voucher per order. | Kebijakan yang aku tetapkan (README: "sesuai kebijakan yang kalian tetapkan"). |
| Aturan bisnis BR3 | Refund ≤ Rp100.000 dibayar otomatis. Refund > Rp100.000 menunggu **Approve** Finance. Setiap pembayaran memakai `Idempotency-Key`, jadi tidak bisa dobel. | Kebijakan yang aku tetapkan. Skenario README: refund Rp296.000 menunggu approval. |
| Dalam scope automasi | Sinkron stok, order masuk, digest pagi, voucher, refund (termasuk meminta approval), asisten AI merchant (Webhook dan Telegram), alert kegagalan dan heartbeat. | WF1–WF5 + WF3b. |
| Di luar scope (saat ini) | Mengubah data merchant atau stok dari AI (AI hanya baca), memutuskan refund besar tanpa manusia, menjawab keluhan pelanggan langsung, kompensasi untuk merchant, dashboard BI. | Lihat bagian 5. |

## 2. Process Map As-Is (proses manual hari ini)

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    START([START: pelanggan checkout]) --> P1[P1: order masuk, stok dicek dari data yang bisa sudah basi]
    P1 --> D1{D1: stok di data cukup?}
    D1 -- Ya --> P2[P2: order dikirim ke merchant]
    D1 -. Tidak .-> E0[order ditolak]
    P2 --> D2{barang benar-benar ada?}
    D2 -. Tidak .-> E1[E1: order batal di merchant, pelanggan kecewa, Finance refund manual]
    D2 -- Ya --> P3[P3: kurir antar]
    P3 --> D3{D3: telat dari janji waktu?}
    D3 -- Ya --> P4[P4: Ops catat di spreadsheet, input voucher manual]
    D3 -- Tidak --> END([END: order selesai])
    P4 --> END
    E1 --> P5[P5: Finance cek spreadsheet lalu bayar refund, kadang dua kali]
    P5 --> END
    E0 --> END
    M0([Merchant tanya ke CS]) --> P6[P6: CS tarik data manual, jawab berjam-jam kemudian]
    O0([Pagi hari]) --> P7[P7: Ops susun laporan manual]
    P7 --> D5{sinkron atau laporan berhenti?}
    D5 -. tidak ada yang tahu .-> E2[E2: masalah baru ketahuan dari keluhan]
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class START,END,M0,O0 orange
    class P1,P2,P3,P4,P5,P6,P7,D1,D2,D3,D5 navy
    class E0,E1,E2 opt
```

Jeda dan masalah utama:
- **P1 → E1:** stok basi, jadi order lolos lalu batal di merchant (M1).
- **P4 dan P5:** voucher dan refund menunggu orang membuka spreadsheet. Tidak ada kunci anti-dobel (M2, M3).
- **P6:** merchant menunggu CS menarik data (M4).
- **E2:** tidak ada alert. Masalah baru ketahuan dari keluhan (M5).

## 3. Process Map To-Be (rancangan automasi)

Oranye = pemicu, biru = otomatis, **garis putus oranye = titik manusia (H) atau AI**.

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    subgraph A["WF1: stok, order, digest"]
        T1([T1: tiap 15 menit]) --> A1[A1: ambil stok per merchant, retry 3x]
        A1 --> A2[A2: normalisasi + gabung katalog + upsert]
        A1 -. gagal 3x .-> X1[X1: dead-letter + alert Ops]
        A2 --> A3[A3: catat sync run + heartbeat Kuma]
        T2([T2: Webhook order.created]) --> D1{D1: stok cukup?}
        D1 -- Ya --> B1[B1: catat order, balas 200]
        D1 -- Tidak --> B2[B2: balas 409 stok habis]
        T3([T3: 07.00 WIB]) --> C1[C1: hitung KPI kemarin + alasan batal via MCP]
        C1 --> D2{D2: data kosong?}
        D2 -- Tidak --> C2[C2: digest ke grup Ops]
        D2 -. Ya .-> X2[X2: error, alert Ops]
    end
    subgraph K["WF4: voucher dan refund"]
        T4([T4: Webhook delivery.late / order.failed]) --> D3{D3: voucher atau refund? besar?}
        D3 -- voucher / refund ≤ Rp100rb --> K1[K1: Payment API + Idempotency-Key, notifikasi pelanggan]
        D3 -- refund > Rp100rb --> H1[/H1: Finance Approve atau Decline di Telegram/]
        H1 -- Approve --> K1
        K1 -. Payment gagal .-> X3[X3: dead-letter]
    end
    subgraph Q["WF3 + WF3b + WF2: asisten merchant"]
        T5([T5: pertanyaan merchant, Webhook atau Telegram]) --> D6{D6: chat_id terdaftar?}
        D6 -. Tidak .-> Q0[tolak sopan]
        D6 -- Ya --> AI1[/D4 AI: agent gpt-6-luna baca data lewat MCP read-only/]
        AI1 --> D5{D5: lolos guardrail?}
        D5 -- Ya --> Q1[Q1: jawab merchant]
        D5 -. Tidak / AI gagal .-> H2[/H2: tiket + eskalasi grup CS/]
    end
    T6([T6: workflow mana pun gagal]) --> D7{D7: Error Workflow WF5}
    D7 --> X4[X4: alert Ops dengan workflow, node, order_id/merchant_id]
    X1 & X2 & X3 --> X4
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class T1,T2,T3,T4,T5,T6 orange
    class A1,A2,A3,B1,B2,C1,C2,K1,Q0,Q1,D1,D2,D3,D5,D6,D7,X1,X2,X3,X4 navy
    class H1,H2,AI1 opt
```

Beda utama dengan as-is:
- Stok dicek dari data **≤15 menit**, jadi order dengan stok habis ditolak **sebelum** diterima.
- Voucher dan refund dibayar oleh sistem, dengan **kunci anti-dobel**.
- Manusia hanya di dua titik: **H1** refund besar (Finance) dan **H2** pertanyaan yang AI tidak yakin (CS).
- Setiap kegagalan berakhir di **X4**, alert ke Tim Ops. Kalau sinkron berhenti total, **Uptime Kuma** yang memberi tahu.

## 4. Tabel Translasi ke Automation Flow

| Kode | Langkah manual (as-is) | Elemen automation flow (n8n) | Nama node / workflow | Alasan |
| --- | --- | --- | --- | --- |
| T1, A1 | Ops minta stok ke merchant kalau ingat | Schedule 15 menit + HTTP Request per merchant, Retry On Fail 3× | `Jadwal Sinkron 15 Menit`, `Loop Per Merchant`, `Ambil Stok Merchant API` (WF1) | 15 menit cukup sering agar stok tidak basi, tapi tidak membebani API merchant. Loop per merchant supaya satu merchant gagal tidak menghentikan yang lain. |
| X1 | Merchant gagal tidak diketahui | Insert dead-letter + Telegram | `Catat Dead-Letter`, `Alert Merchant Gagal` (WF1) | Kegagalan tersimpan untuk diproses ulang, dan Ops langsung tahu merchant mana. |
| A2 | Stok disalin manual ke spreadsheet | Code (normalisasi) + Merge katalog + upsert Postgres | `Normalisasi Stok`, `Ambil Katalog Produk`, `Gabungkan Katalog`, `Upsert Stok` (WF1) | Format API merchant berbeda-beda. Merge membuang produk yang tidak ada di katalog. Upsert membuat sinkron ulang tidak menimbulkan duplikat. |
| A3 | Tidak ada catatan sinkron | Insert sync run, If durasi > 20 detik, ping Kuma | `Catat Sync Run`, `Terlalu Lambat?`, `Alert Perlambatan`, `Heartbeat Uptime Kuma` (WF1) | Ada jejak tiap sinkron. Perlambatan diberi alert sebelum jadi gagal. Kalau heartbeat berhenti, Kuma menandai Down tanpa bergantung pada n8n. |
| T2, D1 | Order lolos walau stok basi | Webhook Header Auth + query stok + Switch | `Webhook order.created`, `Event Valid?`, `Cek Stok Order`, `Routing Stok` (WF1) | Keputusan stok berupa angka pasti, jadi cukup rule-based (D1). Header Auth menolak pengirim tanpa token. |
| B1, B2 | Merchant membatalkan setelah order diterima | Insert order + Respond 200 / 409 | `Catat Order`, `Respon 200 Diterima`, `Respon 409 Stok Habis` (WF1) | Aplikasi langsung tahu hasilnya dan bisa menampilkan "stok habis" ke pelanggan. |
| T3, C1, D2, C2 | Ops menyusun laporan pagi manual | Schedule 07.00 Asia/Jakarta + SQL KPI + MCP Client + Telegram | `Jadwal Digest 07.00 WIB`, `Hitung KPI Harian`, `Alasan Batal Teratas`, `Digest Kosong?`, `Kirim Digest Telegram` (WF1) | Angka dihitung SQL agar konsisten. Alasan batal diambil lewat MCP (WF2), sumber yang sama dengan AI. Digest kosong dianggap error (D2) supaya data yang hilang tidak terlihat seperti "hari tenang". |
| T4, D3 | Ops buka spreadsheet telat, tentukan voucher | Webhook + Code kebijakan + Switch | `Terima Event`, `Ambil Order`, `Tentukan Kebijakan`, `Jenis Event?` (WF4) | Kebijakan BR2/BR3 ada di satu Code node, jadi mudah dibaca dan diubah. |
| K1 | Finance bayar voucher/refund manual, kadang dobel | Insert dulu, lalu HTTP Payment API dengan `Idempotency-Key` | `Catat Voucher`, `Panggil Payment Voucher`, `Catat Usulan Refund`, `Panggil Payment Refund`, `Catat Refund Selesai` (WF4) | Data dicatat sebelum membayar, dan key sama untuk order yang sama. Kalau event datang dua kali, Payment API tidak membayar lagi (M3). |
| H1 | Finance memutuskan lewat chat dan spreadsheet | If > Rp100.000 + Telegram Send and Wait (Approve/Decline) | `Perlu Approval?`, `Minta Approval Finance`, `Catat Keputusan Finance`, `Disetujui?` (WF4) | Uang besar tetap diputuskan manusia, tapi cukup satu ketukan tombol di grup Finance. Keputusan tercatat. |
| X3 | Pembayaran gagal tidak tercatat | Dead-letter + Stop and Error | `Catat Dead-Letter`, `Gagal: Payment` (WF4) | Gagal bayar tidak hilang. Error memicu WF5 untuk alert. |
| T5, D6 | Merchant chat CS | Telegram Trigger + query allowlist + If | `Telegram Trigger`, `Cek Allowlist`, `Chat Terdaftar?`, `Tanya Asisten WF3` (WF3b) | Identitas merchant diambil dari `chat_id` yang terdaftar, bukan dari isi pesan (D6). |
| D4 | CS menarik data manual | AI Agent + Structured Output Parser + MCP Client Tool ke WF2 | `Terima Pertanyaan`, `Asisten Merchant`, `OpenAI Chat Model`, `Format Jawaban`, `Tools H8Mart` (WF3); `Tool KPI Merchant`, `Tool Alasan Batal`, `Tool Status Stok` (WF2) | Pertanyaan berupa teks bebas, jadi butuh AI (D4). AI hanya bisa membaca lewat 3 tool read-only (`mcp_reader`), tidak bisa mengubah data. |
| D5, H2 | CS menjawab semua pertanyaan | Code guardrail + If; kalau gagal, tiket + Telegram CS | `Periksa Guardrail`, `Lolos Guardrail?`, `Fallback: AI Gagal`, `Buat Tiket CS`, `Kabari Grup CS` (WF3) | Jawaban AI dicek aturan pasti (merchant sama, confidence ≥ 0,7, ada data, tanpa janji kompensasi). Yang tidak lolos dan AI yang error pindah ke CS, jadi merchant tidak pernah dapat jawaban tebakan. |
| T6, D7, X4 | Kegagalan ketahuan dari keluhan | Error Trigger + Code + Telegram | `Error Trigger`, `Susun Pesan Alert`, `Kirim Alert Telegram` (WF5) | Satu Error Workflow untuk semua workflow. Pesan memuat workflow, node, waktu WIB, dan `order_id`/`merchant_id` supaya Ops bisa langsung bertindak. |

## 5. Langkah yang Sengaja Tidak Diautomasi

| Langkah | Kenapa tetap manusia | Bentuknya di workflow |
| --- | --- | --- |
| Approval refund > Rp100.000 | Uangnya besar dan sulit ditarik kembali. Butuh penilaian Finance (misalnya curiga penipuan). | Tombol Approve/Decline di grup Tim Finance (`Minta Approval Finance`, WF4). Decline dicatat dan tidak dibayar. |
| Menjawab pertanyaan yang AI ragu atau di luar data | Jawaban yang salah merusak kepercayaan merchant. AI tidak boleh menjanjikan kompensasi. | Tiket di `ops.tickets` + pesan ke grup Tim CS (`Buat Tiket CS`, `Kabari Grup CS`, WF3). |
| Memproses ulang dead-letter | Penyebabnya perlu dicek dulu (API merchant mati, data rusak). Retry buta bisa menggandakan masalah. | Baris di `ops.dead_letter` + alert Ops. Ops memutuskan kapan diulang. |
| Mendaftarkan `chat_id` merchant baru | Ini keputusan keamanan: siapa boleh melihat data merchant mana. | Insert manual ke `ops.telegram_merchants` oleh admin. |
| Menindaklanjuti alert dan Kuma Down | Sistem hanya bisa memberi tahu. Perbaikan butuh orang. | Alert di grup Tim Ops (WF5) dan status di Uptime Kuma. |

## 6. Asumsi & pertanyaan terbuka

- **Asumsi:** ambang refund Rp100.000 dan besaran voucher Rp10.000/Rp25.000. Perlu dikonfirmasi ke Finance.
- **Asumsi:** 1 pertanyaan merchant per merchant per hari (360/bulan). Belum ada data volume chat CS.
- **Asumsi:** stok yang tertinggal paling lama 15 menit dianggap cukup baru untuk quick-commerce.
- **Asumsi:** pengantaran telat dihitung dari `actual_minutes > promised_minutes` di data seed.
- **Pertanyaan:** apakah voucher juga diberikan kalau telat karena pelanggan (misalnya alamat salah)?
- **Pertanyaan:** siapa pemilik allowlist Telegram merchant, dan bagaimana proses saat merchant ganti nomor?
- **Pertanyaan:** berapa lama dead-letter boleh menunggu sebelum harus diproses?
