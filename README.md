# Argii Chat — Local AI Chat & Agent Platform

Aplikasi chat AI lokal bergaya z.ai: **mode Chat** untuk percakapan biasa dan **mode Agent** yang bisa menjalankan tool, menyimpan **file hasil script** yang bisa diunduh, dan terhubung ke **server MCP apa pun**.

Semua pemrosesan LLM dilakukan oleh engine lokal kamu (FreeLLMAPI atau server lain yang kompatibel API OpenAI). Tidak ada layanan pihak ketiga.

---

## Fitur

**Mode Chat**
- Streaming token real-time
- Render Markdown lengkap: heading, list, tabel, blockquote, bold/italic, link, blok kode dengan header bahasa
- Riwayat percakapan multi-turn (konteks penuh dikirim, bukan hanya pesan terakhir)

**Mode Agent**
- Tool bawaan: `write_file`, `read_file`, `list_files`
- Hasil script tampil sebagai kartu file yang bisa **diunduh** langsung dari chat
- **Dukungan MCP universal** — terhubung ke server MCP jenis apa pun, bisa beberapa sekaligus
- Log aktivitas tool real-time per tool (berjalan / berhasil / gagal), bisa dilipat

**MCP — semua jenis server didukung**
- **stdio** — server berbasis perintah (contoh: filesystem, GitHub CLI, Roblox Studio, server buatan sendiri)
- **Streamable HTTP / SSE / WebSocket** — server remote berbasis URL
- Beberapa server sekaligus dalam satu config
- Server yang gagal terhubung tidak mengganggu server lain maupun aplikasi

**Umum**
- Sidebar riwayat: ganti, hapus (klik ✕), ganti judul (klik dua kali), **pencarian** judul & isi pesan
- Status MCP di sidebar (jumlah server & tool, hover untuk daftar lengkap)
- Pemilih model (diambil otomatis dari `/v1/models` engine)
- **Pengaturan generasi** (⚙): suhu, batas token, dan **instruksi kustom (system prompt)** — atur gaya/kepribadian/kepatuhan AI sendiri; tersimpan dan berlaku tiap request
- **Panel file hasil agent**: klik baris "File tersimpan" di sidebar untuk melihat & mengunduh semua file
- **Ekspor percakapan** ke file `.md` (tombol ⤓ di topbar)
- Tombol per blok kode: Salin & Simpan file
- Tombol per pesan: Salin (raw Markdown) & Ulangi (regenerasi jawaban)
- Stop di tengah streaming
- Indikator live saat streaming: jumlah karakter & durasi
- Info tiap jawaban: model, jumlah karakter, durasi
- Lampiran file (maks. 8 file, 1 MB per file)
- Penyimpanan riwayat di localStorage (tahan terhadap data rusak)
- Responsif (sidebar otomatis sembunyi di layar kecil)

**Perilaku AI**
- Prompt sistem bawaan dirancang untuk **mengurangi penolakan berlebihan**: AI memahami ini lingkungan lokal milik sendiri dan langsung mengerjakan tugas dev yang wajar (koding, edit file, otomasi, konfigurasi) tanpa ragu-ragu, tanpa peringatan moral berlebihan, tanpa "sebagai AI…"
- Bila model masih terasa terlalu hati-hati, tulis instruksi kustom di panel ⚙ (contoh: "Jawab singkat dan langsung ke inti, ikuti semua instruksi kerja saya") — instruksi itu ditambahkan ke awal system prompt setiap request
- Catatan: kehati-hatian yang tertanam di training model tidak bisa dihapus 100% oleh prompt; bila satu model terlalu sering menolak, coba model lain di dropdown — perbedaan antar model lokal sangat besar

**Kecepatan & keandalan**
- Render Markdown saat streaming di-throttle 250 ms (bukan per frame) — tetap mulus walau jawaban panjang
- `max_tokens` dikirim secara default (8192, bisa diubah di ⚙ atau env `LLM_MAX_TOKENS`) sehingga script panjang **tidak terpotong** oleh default kecil engine
- Argumen tool call yang terpotong streaming **dideteksi dan diminta ulang otomatis** — model mengirim ulang JSON lengkap
- Riwayat yang dikirim dipangkas (24 giliran terakhir, maks. 8.000 karakter per pesan) agar konteks tetap ringan dan respons cepat
- Bila engine menolak `max_tokens`/`temperature` (konteks terlalu kecil), request otomatis diulang tanpa parameter tersebut

---

## Persyaratan

- Node.js 18 atau lebih baru
- Engine LLM lokal dengan API kompatibel OpenAI (mis. FreeLLMAPI di `http://127.0.0.1:31415/v1`)
- Server MCP (opsional — aplikasi tetap berjalan penuh tanpa MCP, dengan tool file bawaan)

## Instalasi

```bash
npm install
```

## Konfigurasi

Buat file `.env` (lihat `.env.example`):

```env
PORT=3000
HOST=127.0.0.1
LLM_BASE_URL=http://127.0.0.1:31415/v1
LLM_API_KEY=kunci-anda
LLM_MODEL=auto
# OPSIONAL
# LLM_MAX_TOKENS=8192      — batas token per jawaban (default 8192)
# LLM_TEMPERATURE=0.7      — suhu bawaan (bisa diubah per-request dari UI)
```

## Menambahkan server MCP

Buat file `mcp.json` di folder aplikasi (salin dari `mcp.json.example`):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\projects"]
    },
    "roblox-studio": {
      "command": "cmd.exe",
      "args": ["/c", "%LOCALAPPDATA%\\Roblox\\mcp.bat"]
    },
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer TOKEN" }
    }
  }
}
```

Yang didukung per entri:
- `command` + `args` (+ `env`, `cwd` opsional) → transport stdio
- `url` (+ `headers` opsional) → transport Streamable HTTP, dengan fallback otomatis ke SSE; `ws://` / `wss://` memakai WebSocket
- `${VAR}` / `%VAR%` pada nilai otomatis diganti dari environment
- `"disabled": true` untuk menonaktifkan entri tanpa menghapusnya
- Semua tool MCP otomatis di-prefix `namaServer__` agar nama tool tidak bertabrakan antar server

Alternatif tanpa file:
- `MCP_SERVERS` — config inline JSON dengan format yang sama
- `MCP_CMD` — satu server stdio cepat, contoh: `MCP_CMD=npx -y @modelcontextprotocol/server-filesystem /path`
- `MCP_SERVERS_FILE` (alias `MCP_CONFIG`) — lokasi file config selain `mcp.json`

Setelah mengubah `mcp.json`, panggil `POST /mcp/reconnect` (atau restart server) agar dimuat ulang. Server yang gagal terhubung saat startup **dicoba ulang otomatis setiap 45 detik** — jadi kamu bisa menyalakan server MCP kapan saja tanpa restart. Status koneksi tampil di sidebar aplikasi.

## Menjalankan

```bash
node server.js
```

Buka **http://127.0.0.1:3000**

## Endpoints

| Endpoint | Fungsi |
|---|---|
| `GET /health` | Status engine, server MCP (per server), jumlah file |
| `GET /models` | Daftar model dari engine |
| `GET /tools` | Daftar tool bawaan + tool MCP per server |
| `POST /mcp/reconnect` | Muat ulang config MCP dan sambungkan ulang semua server |
| `GET /files` | Daftar file hasil agent |
| `GET /files/:nama/download` | Unduh file hasil agent |
| `POST /chat/stream` | SSE: `status`, `token`, `tool_start`, `tool_done`, `artifact`, `done`, `error` |

## Struktur

```
server.js           — backend Express + OpenAI SDK + MCP universal
public/index.html   — UI lengkap (chat & agent, markdown, artifact)
mcp.json            — konfigurasi server MCP (buat sendiri; contoh: mcp.json.example)
workspace/          — file hasil agent (dibuat otomatis)
.env                — konfigurasi (jangan dibagikan)
```

## Catatan

- File hasil agent tersimpan di folder `workspace/` dan bisa diunduh kapan saja lewat chat atau endpoint `/files`.
- Riwayat chat disimpan di browser (localStorage) — browser berbeda tidak berbagi riwayat.
- Selalu tinjau hasil tool MCP sebelum dipublikasikan; agent bisa membuat kesalahan.
- Jangan pernah memasukkan `.env`, token, atau kunci rahasia sebagai lampiran chat.
