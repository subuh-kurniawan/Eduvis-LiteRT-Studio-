# EduVis LiteRT Studio

> **Language / Bahasa:** [Indonesia](#bahasa-indonesia) · [English](#english)
> **Documentation:** [GitHub Pages](./docs/index.html) · [Panduan Indonesia](./docs/id/index.html) · [English guide](./docs/en/index.html)

---

## Bahasa Indonesia

### Ringkasan

EduVis LiteRT Studio adalah workspace AI lokal untuk macOS dan web. Antarmukanya dibangun dengan Next.js dan React; runtime model lokal berkomunikasi melalui API OpenAI-compatible LiteRT-LM. Data workspace—thread, dokumen, memori, bookmark, dan Mini-App—disimpan di SQLite lokal. Fitur opsional yang memakai layanan eksternal, seperti Gemini Live, memerlukan jaringan dan kredensial penyedia terkait.

### Fitur

- **Chat, GenUI, Agent, dan Tim Agen:** gunakan percakapan biasa, buat UI interaktif berbasis OpenUI, jalankan alat lokal, atau minta pipeline perencana–eksekutor–peninjau.
- **Model lokal:** koneksikan LiteRT-LM yang berjalan pada mesin ini. Status runtime dan model yang tersedia dapat diperiksa dari workspace.
- **Dokumen dan RAG lokal:** unggah dokumen untuk pencarian dan konteks percakapan; indeks workspace disimpan dalam basis data lokal.
- **Renderer visual:** diagram Mermaid, grafik Chart.js, rumus KaTeX, HTML sandbox, SVG, Markdown, serta blok kode. Aset renderer yang digunakan aplikasi berada di `public/vendor/`.
- **Workspace persisten:** riwayat percakapan, folder, pencarian, bookmark, memori, ekspor, fork, dan sinkronisasi real-time melalui SSE.
- **Antarmuka bilingual:** pilih Bahasa Indonesia atau English dari tombol ID/EN di header; pilihan disimpan di browser ini.
- **Audio, gambar, dan dokumen:** fitur kamera/mikrofon, input gambar, ekstraksi dokumen, dan TTS/ASR lokal tersedia sesuai dukungan runtime dan izin sistem.
- **Aplikasi macOS:** shell Swift berbasis WebKit menyediakan akses native seperti pemilih berkas dan integrasi aplikasi.
- **Opsional:** Gemini Live membutuhkan internet dan API key Gemini. Fitur ini bukan inferensi lokal.

### Persyaratan

- macOS untuk membangun atau menjalankan aplikasi native.
- Node.js yang kompatibel dengan `package-lock.json` dan npm.
- LiteRT-LM yang berjalan lokal untuk inferensi model lokal.
- Python 3.11 dan dependensi TTS lokal hanya jika fitur TTS/ASR lokal diperlukan.
- Xcode Command Line Tools untuk mengompilasi aplikasi native.

Versi Python tambahan mungkin diperlukan untuk proses packaging macOS. Lihat pesan dan pemeriksaan pada `macos/package_macos.py` sebelum membuat paket distribusi.

### Mulai cepat: aplikasi web

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Jalankan LiteRT-LM secara terpisah, lalu sesuaikan `.env.local`:

```dotenv
LITERTLM_BASE_URL=http://127.0.0.1:1235/v1
# Opsional:
# LITERTLM_MODEL=nama-model
# LITERTLM_API_KEY=local
```

`npm run dev:local` menjalankan helper lokal untuk aplikasi dan berbagi jaringan. Gunakan hanya pada jaringan yang Anda percaya dan tinjau opsi script sebelum membuka akses jaringan.

### Menyiapkan TTS lokal

```bash
python3.11 scripts/setup_local_tts.py
```

Script ini menyiapkan environment Python terpisah pada `tts_engine/.venv_tts/`, tetapi tidak mengunduh source TTS maupun bobot model. Source TTS-Indonesia-Gratis dan aset model tidak disertakan dalam repository karena merupakan dependensi pihak ketiga dengan ketentuan penggunaan tersendiri. Ikuti petunjuk di [repository upstream](https://github.com/drat/TTS-Indonesia-Gratis), tempatkan source dan aset yang diperlukan pada path yang diperiksa script, lalu jalankan setup. README upstream menyatakan model tidak boleh digunakan untuk tujuan komersial; tinjau seluruh lisensi sebelum menggunakan atau mendistribusikan aset. Fitur TTS bersifat opsional.

### Pengembangan dan validasi

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

Untuk perubahan perilaku aplikasi yang menyentuh streaming, state, rendering, API, atau alur server, validasi seluruh ekosistem:

```bash
npm run build:all
```

Perintah tersebut membangun web Next.js dan aplikasi native macOS. Untuk membuat paket DMG pengujian:

```bash
npm run package:macos
```

Paket macOS yang dihasilkan dapat memerlukan konfigurasi signing/notarization sebelum distribusi publik. Jangan menganggap build pengujian unsigned sebagai rilis siap edar.

### Privasi dan keamanan

- `.env.local`, basis data lokal, model, environment Python, hasil build, dan arsip backup tidak seharusnya dipublikasikan.
- Template konfigurasi yang aman untuk dibagikan tersedia di `.env.example`.
- Jangan menaruh API key atau kredensial nyata di source, README, issue, atau riwayat commit.
- Model lokal dijalankan pada mesin pengguna; integrasi layanan cloud tetap mengirim permintaan ke penyedia tersebut.
- Periksa lisensi aset pihak ketiga di `public/vendor/licenses/` dan [repository TTS upstream](https://github.com/drat/TTS-Indonesia-Gratis).
- Aplikasi ini tidak menjanjikan bahwa semua sumber data atau semua fitur eksternal sepenuhnya offline.

### Struktur proyek

| Path | Kegunaan |
| --- | --- |
| `src/app/` | Route Next.js, API routes, metadata, dan stylesheet global |
| `src/components/` | Workspace, renderer, modal, sidebar, dan komponen UI |
| `src/lib/` | Integrasi runtime, persistence, pemrosesan dokumen, dan helper |
| `public/vendor/` | Aset renderer JavaScript, font, dan notifikasi lisensi |
| `macos/` | Shell native Swift dan script build/package macOS |
| `scripts/` | Helper pengembangan, backup, dan setup TTS lokal |
| `tests/` | Tes regresi berbasis Node.js |
| `docs/` | Dokumentasi statis bilingual untuk GitHub Pages |

### Dokumentasi, kontribusi, dan lisensi

Panduan yang lebih lengkap tersedia pada [dokumentasi Indonesia](./docs/id/index.html) dan [English documentation](./docs/en/index.html). Dokumentasi situs dapat dipublikasikan melalui GitHub Pages menggunakan workflow di `.github/workflows/pages.yml`; pada repository, pilih **Settings → Pages → Build and deployment → GitHub Actions**.

Sebelum mengirim perubahan, jalankan tes, lint, dan typecheck yang relevan. Hindari memasukkan data runtime, kredensial, model berukuran besar, atau file hasil build. Lisensi proyek utama perlu ditentukan oleh pemilik repository; komponen pihak ketiga tetap tunduk pada lisensi masing-masing.

---

## English

### Overview

EduVis LiteRT Studio is a local AI workspace for macOS and the web. Its interface is built with Next.js and React; local models connect through the OpenAI-compatible LiteRT-LM API. Workspace data—threads, documents, memories, bookmarks, and Mini-Apps—is stored in a local SQLite database. Optional integrations that use external services, such as Gemini Live, require network access and the relevant provider credentials.

### Features

- **Chat, GenUI, Agent, and Agent Council:** use standard conversations, create interactive OpenUI experiences, run local tools, or use a planner–executor–reviewer pipeline.
- **Local models:** connect to a LiteRT-LM server running on this machine. Inspect runtime status and available models from the workspace.
- **Local documents and RAG:** upload documents for search and conversation context; the workspace index is stored in the local database.
- **Visual renderers:** Mermaid diagrams, Chart.js charts, KaTeX formulas, sandboxed HTML, SVG, Markdown, and code blocks. Renderer assets used by the app are stored in `public/vendor/`.
- **Persistent workspace:** conversation history, folders, search, bookmarks, memories, exports, forks, and real-time SSE synchronization.
- **Bilingual interface:** choose Bahasa Indonesia or English from the ID/EN selector in the header; the selection is saved in this browser.
- **Audio, images, and documents:** camera/microphone input, image attachments, document extraction, and local TTS/ASR are available subject to runtime support and system permissions.
- **macOS app:** a Swift/WebKit shell provides native integrations such as file pickers and application-level behavior.
- **Optional cloud integration:** Gemini Live requires internet access and a Gemini API key. It is not local inference.

### Requirements

- macOS to build or run the native app.
- Node.js compatible with `package-lock.json` and npm.
- A local LiteRT-LM server for local model inference.
- Python 3.11 and local TTS dependencies only when local TTS/ASR is needed.
- Xcode Command Line Tools to compile the native app.

Additional Python versions may be required for macOS packaging. Check the validations and messages in `macos/package_macos.py` before creating a distribution package.

### Quick start: web app

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Run LiteRT-LM separately, then configure `.env.local`:

```dotenv
LITERTLM_BASE_URL=http://127.0.0.1:1235/v1
# Optional:
# LITERTLM_MODEL=model-name
# LITERTLM_API_KEY=local
```

`npm run dev:local` starts the local helper for the app and network sharing. Use it only on a trusted network and review the script options before exposing network access.

### Set up local TTS

```bash
python3.11 scripts/setup_local_tts.py
```

This script creates an isolated Python environment at `tts_engine/.venv_tts/`, but it does not download the TTS source or model weights. TTS-Indonesia-Gratis source and model assets are not included in this repository because they are third-party dependencies with their own terms. Follow the [upstream repository instructions](https://github.com/drat/TTS-Indonesia-Gratis), place the required source and assets at the paths checked by the setup script, then run setup. The upstream README states that its model must not be used commercially; review all licenses before using or redistributing these assets. TTS is optional.

### Development and validation

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

For application behavior changes involving streaming, state, rendering, APIs, or server flows, validate the full ecosystem:

```bash
npm run build:all
```

This builds the Next.js web app and the native macOS app. To create a test DMG:

```bash
npm run package:macos
```

The resulting macOS package may require signing and notarization before public distribution. Do not treat an unsigned test build as a release-ready package.

### Privacy and security

- `.env.local`, the local database, model files, Python environments, build output, and backup archives should not be published.
- `.env.example` contains a shareable configuration template.
- Never put real API keys or credentials in source code, the README, issues, or commit history.
- Local models run on the user's machine; cloud integrations still send requests to their providers.
- Review third-party asset licenses in `public/vendor/licenses/` and the [upstream TTS repository](https://github.com/drat/TTS-Indonesia-Gratis).
- The project does not claim that every data source or every external integration is fully offline.

### Project structure

| Path | Purpose |
| --- | --- |
| `src/app/` | Next.js routes, API routes, metadata, and global styles |
| `src/components/` | Workspace, renderers, modals, sidebar, and UI components |
| `src/lib/` | Runtime integration, persistence, document processing, and helpers |
| `public/vendor/` | Renderer JavaScript assets, fonts, and license notices |
| `macos/` | Native Swift shell and macOS build/package scripts |
| `scripts/` | Development, backup, and local TTS setup helpers |
| `tests/` | Node.js regression tests |
| `docs/` | Bilingual static documentation for GitHub Pages |

### Documentation, contributions, and licensing

Read the [Indonesian guide](./docs/id/index.html) or the [English documentation](./docs/en/index.html). The static site can be published with GitHub Pages using `.github/workflows/pages.yml`; in the repository, select **Settings → Pages → Build and deployment → GitHub Actions**.

Run relevant tests, lint, and type checks before submitting changes. Do not include runtime data, credentials, large model files, or build output. The repository owner should decide the main project's license; third-party components remain subject to their own licenses.
