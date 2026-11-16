# Arsitektur Teknologi AI Berjenjang (Hexa-Cluster Cascading Fallback)
## Platform Ardena Playground — Scratch 3.0 AI Studio

> **STATUS DOKUMEN:** DOKUMENTASI TEKNIS RESMI (OFFICIAL TECHNICAL SPECIFICATION)  
> **OTORITAS ARSITEKTUR:** Yogi Ario (Lead Developer / Project Owner)  
> **FILOSOFI UTAMA:** *"Kere Hore Tanpa Modal"* (Maksimalisasi Kuota Gratis AI Multi-Vendor tanpa Biaya Server & Langganan API)  
> **TOTAL KAPASITAS:** 6 Cluster AI Vendor • 48 Model AI Terverifikasi Aktif • 100% Zero-Cost  

---

## 1. Latar Belakang & Filosofi "Kere Hore Tanpa Modal"

Dalam pengembangan platform pembuatan game edukasi berbasis AI **Ardena Playground**, salah satu tantangan terbesar adalah ketergantungan pada API kecerdasan buatan (*Large Language Models*). Vendor AI komersial umumnya memberlakukan:
1. **Batas Panggilan Ketat (*Rate Limits*):** Pembatasan *Request Per Minute* (RPM) dan *Request Per Day* (RPD) pada tier gratis (contoh: HTTP 429 Too Many Requests).
2. **Pemadaman Parsial (*Vendor Outage* / 5xx):** Server vendor yang kelebihan beban tiba-tiba menolak koneksi.
3. **Biaya Langganan Mahal:** Penggunaan API berbayar membutuhkan biaya operasional bulanan yang tidak diinginkan dalam pengujian lokal/mandiri.

Untuk mengatasi ketiga kendala tersebut, **Yogi Ario** merumuskan arsitektur ketahanan bertingkat bernama **Hexa-Cluster Cascading AI Manager** dengan prinsip **"Kere Hore Tanpa Modal"**:
* **100% Memanfaatkan Free-Tier:** Mengintegrasikan 6 penyedia AI kelas dunia yang menyediakan kuota gratis tanpa memotong saldo berbayar.
* **Hierarki Sekuensial Murni (*Pure Sequential, No Racing Calls*):** Dilarang keras melakukan pemanggilan paralel ke banyak vendor sekaligus (*racing calls*) karena hal tersebut menghamburkan kuota gratis yang terbatas.
* **Failover Otomatis Tanpa Jeda:** Jika model terbaik atau cluster pertama mengalami kendala (limit/error/timeout), sistem secara mulus (*seamless*) mengalihkan panggilan ke model berikutnya atau cluster di bawahnya tanpa disadari oleh pengguna.

---

## 2. Konsep Dua Tingkat Ketahanan (*Two-Level Cascading Architecture*)

Arsitektur ini beroperasi pada dua lapis proteksi:

```mermaid
flowchart TD
    User["Input Prompt Pengguna<br/>(Bahasa Alami)"] --> Gateway["API Gateway Express<br/>(backend/src/app.ts)"]
    Gateway --> ReqVal["Request Validator (Zod)<br/>(Sanitasi & Batas Karakter)"]
    ReqVal --> PM["Provider Manager<br/>(Total Timeout Budget: 45s)"]

    subgraph Level2["TINGKAT 2: INTER-CLUSTER PROVIDER FAILOVER"]
        subgraph C1["Cluster 1: Google Gemini (Utama)<br/>15 Model"]
            M1_1["gemini-4-argon"] --> M1_2["gemini-3.8-flash"] --> M1_3["..."] --> M1_15["Robotics ER 2"]
        end

        subgraph C2["Cluster 2: Groq Cloud (LPU Speed)<br/>4 Model"]
            M2_1["gpt-oss-120b"] --> M2_2["gpt-oss-20b"] --> M2_3["qwen3.8-27b"] --> M2_4["allam-2-7b"]
        end

        subgraph C3["Cluster 3: SambaNova Cloud (DataScale)<br/>4 Model"]
            M3_1["gpt-oss-120b"] --> M3_2["Llama-3.3-70B"] --> M3_3["MiniMax-M3.1"] --> M3_4["gemma-4-31B"]
        end

        subgraph C4["Cluster 4: NVIDIA NIM (Reasoning Titan)<br/>5 Model"]
            M4_1["nemotron-3-ultra-550b"] --> M4_2["nemotron-3.5-super-vl"] --> M4_3["..."] --> M4_5["nemotron-3.5-bolt"]
        end

        subgraph C5["Cluster 5: Cohere (Reasoning & Multilingual)<br/>7 Model"]
            M5_1["command-a-plus"] --> M5_2["command-a-reasoning"] --> M5_3["..."] --> M5_7["command-r7b"]
        end

        subgraph C6["Cluster 6: OpenRouter Free (Jaring Pengaman)<br/>13 Model Free Meta-Router"]
            M6_1["nemotron-free"] --> M6_2["north-mini-code"] --> M6_3["..."] --> M6_13["openrouter/free"]
        end
    end

    PM --> C1
    C1 -- "Semua 15 Model Limit/Gagal" --> C2
    C2 -- "Semua 4 Model Limit/Gagal" --> C3
    C3 -- "Semua 4 Model Limit/Gagal" --> C4
    C4 -- "Semua 5 Model Limit/Gagal" --> C5
    C5 -- "Semua 7 Model Limit/Gagal" --> C6

    C1 -->|Berhasil| Success["JSON Terstruktur Valid"]
    C2 -->|Berhasil| Success
    C3 -->|Berhasil| Success
    C4 -->|Berhasil| Success
    C5 -->|Berhasil| Success
    C6 -->|Berhasil| Success

    Success --> OutVal["Output Validator & Allowlist Gate<br/>(Validasi AST Scratch 3.0)"]
    OutVal --> Diff["Review Gate (Bento Box Diff)<br/>0 Overwrite Guarantee"]
    Diff --> Canvas["Scratch 3.0 Stage & SVG Canvas"]

    C6 -- "Seluruh 48 Model Habis" --> ErrSafe["HTTP 502 AI_PROVIDER_UNAVAILABLE<br/>(Saran Pemulihan Lokal & Retry 15s)"]
```

### Tingkat 1: *Intra-Cluster Model Cascading* (Internal Provider)
Di dalam satu adapter vendor (misalnya Google Gemini), sistem menyusun model dari yang paling pintar/terbaru hingga model yang paling ringan/hemat. Ketika model peringkat 1 menerima respons HTTP 429 atau error, adapter **tidak langsung menyerah**, melainkan mencoba model peringkat 2 di vendor yang sama secara instan.

### Tingkat 2: *Inter-Cluster Provider Failover* (Lintas Vendor)
Jika seluruh model di dalam Cluster 1 habis kuotanya atau vendor mengalami *total blackout*, kontrol dikembalikan ke `ProviderManager`. `ProviderManager` kemudian memindahkan beban kerja (*failover*) ke Cluster 2 (Groq), Cluster 3 (SambaNova), Cluster 4 (NVIDIA), Cluster 5 (Cohere), dan terakhir ke Cluster 6 (OpenRouter).

---

## 3. Matriks 6 Cluster Vendor AI & 48 Model Terintegrasi

| Cluster | Nama Vendor | Protokol / SDK | Base URL Endpoint | Total Model | Peran & Karakteristik |
|---|---|---|---|:---:|---|
| **Cluster 1** | **Google Gemini** | `@google/genai` (Official SDK) | `https://generativelanguage.googleapis.com` | **15 Model** | **Provider Utama (Primary):** Pemahaman logika Scratch, format JSON presisi, dan penalaran struktural tertinggi. |
| **Cluster 2** | **Groq Cloud** | OpenAI Compatible (`fetch`) | `https://api.groq.com/openai/v1` | **4 Model** | **Fallback Tier 1:** Kecepatan inferensi ultra-tinggi berbasis chip LPU (*Language Processing Unit*), respons instan <1 detik. |
| **Cluster 3** | **SambaNova** | OpenAI Compatible (`fetch`) | `https://api.sambanova.ai/v1` | **4 Model** | **Fallback Tier 2:** Akselerator DataScale SN40L, spesialis model berbobot besar (*Large Open Weight Models*). |
| **Cluster 4** | **NVIDIA NIM** | OpenAI Compatible (`fetch`) | `https://integrate.api.nvidia.com/v1` | **5 Model** | **Fallback Tier 3:** Arsitektur model Nemotron penalaran raksasa hingga 550 Miliar parameter untuk logika kompleks. |
| **Cluster 5** | **Cohere** | Cohere v2 Chat API (`fetch`) | `https://api.cohere.com/v2` | **7 Model** | **Fallback Tier 4:** Seri Command A & R, kekuatan dalam kepatuhan instruksi (*instruction-following*) dan multi-bahasa. |
| **Cluster 6** | **OpenRouter Free** | OpenAI Compatible (`fetch`) | `https://openrouter.ai/api/v1` | **13 Model** | **Fallback Tier 5 (Jaring Pengaman Terakhir):** Agregator auto-routing ke puluhan model gratis komunitas global yang sedang aktif. |

---

## 4. Daftar Lengkap 48 Model AI Berdasarkan Hierarki Prioritas

### 4.1 Cluster 1: Google Gemini (15 Model — Provider Utama)
1. `gemini-4-argon` — Flagship next-gen reasoning model untuk arsitektur game tingkat lanjut.
2. `gemini-3.8-flash` — Model kecepatan tinggi dengan kapasitas penalaran logika solid.
3. `gemini-3.6-flash` — Model generasi JSON terstruktur berkecepatan tinggi.
4. `gemini-3.5-flash-lite` — Model hemat latensi rendah untuk respons instan.
5. `gemini-3.1-pro-preview` — Model penalaran algoritma kompleks.
6. `gemini-3.1-flash-lite` — Responder cepat format terstruktur.
7. `gemini-3-flash-preview` — General high-performance flash engine.
8. `gemini-2.5-pro` — Model stabil mature untuk sintesis kode Scratch.
9. `gemini-2.5-flash` — Model baseline paling stabil dan teruji.
10. `gemini-flash-latest` — Default production alias Gemini 2 Flash.
11. `gemini-2.5-flash-lite` — Varian lite generasi 2.5.
12. `gemma-4-31b-it` — Model open-weights 31B instruction-tuned dari Google.
13. `gemma-4-26b-a4b-it` — Model open-weights 26B hemat komputasi.
14. `gemini-2.5-computer-use-preview-10-2025` — Model spesialis kepatuhan skema dan alat (*tool-use*).
15. `gemini-robotics-er-2-preview` — Model penalaran spasial dan koordinat panggung (*X/Y coordinates*).

### 4.2 Cluster 2: Groq Cloud (4 Model — Fallback Tier 1)
1. `openai/gpt-oss-120b` — Model open-source 120 Miliar parameter pada Groq LPU.
2. `openai/gpt-oss-20b` — Model efisiensi tinggi berkecepatan ekstrem.
3. `qwen/qwen3.8-27b` — Model spesialis pemrograman dan logika matematika.
4. `allam-2-7b` — Model kompak 7B untuk fallback latensi minimal.

### 4.3 Cluster 3: SambaNova Cloud (4 Model — Fallback Tier 2)
1. `gpt-oss-120b` — Flagship 120B pada SambaNova DataScale SN40L.
2. `Meta-Llama-3.3-70B-Instruct` — Model open weight 70B kelas industri dari Meta.
3. `MiniMax-M3.1-Flash` — Model berkecepatan tinggi untuk instruksi multi-turn.
4. `gemma-4-31B-it` — Implementasi Google Gemma 4 31B pada SambaNova LDU.

### 4.4 Cluster 4: NVIDIA NIM (5 Model — Fallback Tier 3)
1. `nvidia/nemotron-3-ultra-550b-a55b` — Titan penalaran 550B parameter dengan komputasi masif.
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` — Model penalaran 120B konteks super luas.
3. `nvidia/nemotron-3.5-lightning-30b-a3b` — Model 30B instruksi cepat berlatensi rendah.
4. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` — Model spesialis penalaran logis kompak.
5. `nvidia/nemotron-3.5-bolt-e4b` — Model tier tercepat untuk output kilat.

### 4.5 Cluster 5: Cohere (7 Model — Fallback Tier 4)
1. `command-a-plus-05-2026` — Flagship model Cohere dengan jendela konteks 436k.
2. `command-a-reasoning-08-2025` — Spesialis penalaran logika dan kondisi percabangan (*if-then-else*).
3. `command-a-03-2025` — Model instruksi berkinerja tinggi.
4. `command-r-plus-08-2024` — Enterprise-grade generation Command R+.
5. `c4ai-aya-expanse-32b` — Model multibahasa 32B hasil riset Cohere For AI.
6. `command-r-08-2024` — Model Command R seimbang (*balanced*).
7. `command-r7b-12-2024` — Model tier ringan Command R 7B.

### 4.6 Cluster 6: OpenRouter Free (13 Model — Fallback Tier 5 / Safety Net)
1. `nvidia/nemotron-3-ultra-550b-a55b:free` — Nemotron 550B pada free-tier OpenRouter.
2. `nvidia/nemotron-3.5-super-vl:free` — Model konteks 1 Juta token gratis.
3. `nvidia/nemotron-3.5-lightning:free` — Model throughput tinggi gratis.
4. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` — Penalaran logis nano gratis.
5. `cohere/north-mini-code:free` — Model spesialis kode program gratis.
6. `google/gemma-4-31b-it:free` — Gemma 4 31B pada agregator OpenRouter.
7. `google/gemma-4-26b-a4b-it:free` — Gemma 4 26B gratis.
8. `xingchen-agi/xing4.0-29b-a4b:free` — Model XingChen 29B gratis.
9. `recursive/flint-v1.0:free` — Model Flint dengan konteks 262k gratis.
10. `stealth/crouton-alpha` — Model eksplorasi jendela konteks 1 Juta token.
11. `openrouter/free` — **Auto-Meta Router:** Mengarahkan panggilan otomatis ke model open-source gratis mana pun yang sedang memiliki kuota kosong dan online.
12. `liquid/lfm-2.5-2.6b:free` — Liquid AI model ultra-ringan 2.6B.
13. `dots-studio/dots-3-note-preview:free` — Model spesialis sintesis catatan terstruktur.

---

## 5. Mekanisme Proteksi & Disiplin Operasional

### 5.1 Alokasi Waktu & Timeout Guard (*Promise.race*)
* **Per-Request Timeout:** Setiap pemanggilan model ke API vendor dibatasi maksimal **`15.000 ms` (15 detik)** menggunakan mekanisme balapan `Promise.race` terhadap pewaktu NodeJS (`setTimeout`). Jika vendor menggantung (*hanging*), koneksi diputus paksa dan digantikan model berikutnya.
* **Total Cascade Budget:** Seluruh siklus percobaan melintasi ke-6 cluster memiliki batas akumulasi maksimal **`45.000 ms` (45 detik)**. Jika total waktu melampaui 45 detik, sistem menghentikan proses dan mengembalikan error HTTP 504 (*AI_TIMEOUT*), mencegah peramban menunggu tanpa kepastian.

### 5.2 Zero Secret Leakage (Perlindungan Kunci API)
* Kunci kredensial keenam vendor disimpan di `.env` lokal atau berkas rahasia `template/api` yang **100% terlindungi oleh `.gitignore`**.
* Seluruh log konsol, peringatan (*warning*), dan pesan error melewati fungsi sanitasi regex `sanitizeErrorMessage()` yang secara otomatis menyamarkan token vendor menjadi format aman (misalnya: `[REDACTED_GOOGLE_KEY]`, `[REDACTED_GROQ_KEY]`, `[REDACTED_NVIDIA_KEY]`, dsb.), sehingga tidak ada token rahasia yang pernah bocor ke terminal, riwayat obrolan, maupun antarmuka pengguna.

### 5.3 Validasi Skema & Capability Allowlist Gate
Model AI tidak diizinkan mengeksekusi kode arbitrer atau mengembalikan HTML sembarangan. Respons mentah diwajibkan berupa format **JSON murni**, yang kemudian diperiksa oleh:
1. **JSON Parser & Markdown Stripper:** Membuang pembungkus markdown (seperti ` ```json ` atau ` ``` `).
2. **Skema Zod Validation:** Memastikan struktur memiliki `schemaVersion`, `title`, array `sprites`, `variables`, dan `soundEffects`.
3. **Scratch 3.0 Opcode Allowlist:** Memverifikasi bahwa setiap aksi balok yang disarankan AI terdaftar dalam daftar opcode legal Scratch 3.0 (seperti `motion_movesteps`, `event_whenflagclicked`, dsb.). Script asing yang tidak dikenal otomatis ditolak dengan kode `VM_WHITELIST_VALIDATION_FAILED`.

### 5.4 Zero Overwrite Review Gate (Bento Box Diff)
Hasil game yang dihasilkan oleh AI tidak langsung menimpa kanvas pengguna. Sistem menampilkan modal pratinjau **Review Gate** dengan penghitung selisih (*diff counters*):
* `+Sprite Baru` (jumlah sprite yang ditambahkan)
* `+Balok Baru` (jumlah blok kode yang dirakit)
* `+Efek Suara` (aset suara yang disiapkan)
* `0 Overwrite` (jaminan bahwa balok buatan pengguna sebelumnya tidak terhapus)

Pengguna memegang kontrol 100% untuk menekan tombol **"Terapkan ke Editor"** atau **"Buat Ulang (Regenerate)"**.

---

## 6. Integrasi Frontend & Tampilan Status Real-Time

Di sisi frontend peramban:
* **Indikator Navbar:** Terdapat lencana status AI real-time:
  * **🟢 Hexa-Cluster AI Siap:** Titik hijau berkedip (*animate-pulse*) menandakan backend port 3001 online dan siap melayani permintaan melalui reverse proxy Vite port 3000 (`/api/v1`).
  * **🟡 AI Offline:** Titik kuning/oranye jika server backend lokal belum dinyalakan.
* **Pusat Bantuan & Pemulihan:** Jika seluruh 48 model mengalami gangguan internet lokal, muncul dialog bantuan yang memberikan opsi:
  * Mengedit teks prompt.
  * Mencoba kembali (*retry*).
  * Melanjutkan membuat game secara manual menggunakan 8 kategori palet balok Scratch SVG tanpa AI.

---

## 7. Status Verifikasi Pengujian Mutu (100% PASS)

Sistem AI Berjenjang ini telah diverifikasi penuh menggunakan automated test suites di lingkungan pengujian tanpa mengonsumsi kuota asli (*Zero-Quota Mock Testing*):

```text
Backend Test Suites:  9 passed, 9 total  (65/65 unit & integration tests)
Frontend Test Suites: 11 passed, 11 total (91/91 unit & UAT tests)
Total Pengujian:      156/156 tests passed (100% LULUS MUTLAK, 0 Error)
```

Skenario pengujian mencakup:
* Simulasi failover berurutan (Gemini limit 429 -> Groq menangani dengan sukses).
* Simulasi total timeout 45 detik.
* Uji sanitasi kebocoran kunci API pada pesan error.
* Uji parsing JSON rusak dari vendor AI ke struktur fallback yang aman.

---

## 8. Ringkasan & Kesimpulan

Teknologi AI Berjenjang (*Hexa-Cluster*) Ardena Playground membuktikan bahwa sebuah platform edukasi visual modern dapat dibangun dengan **daya tahan tinggi (*high availability*)**, **keamanan ketat (*zero leakage & zero overwrite*)**, dan **nol biaya API (*zero operational cost*)** melalui orkestrasi cerdas 48 model AI dari 6 penyedia teknologi global.
