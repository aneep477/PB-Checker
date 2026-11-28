# Sistem Semakan Proses PB — IPGKDA

Alat semakan proses **Pentaksiran Berterusan (PB)** untuk IPG Kampus Darul Aman. Ia menyemak satu kursus terhadap **17 langkah Carta Alir Pelaksanaan PB** (Buku Panduan Pentaksiran IPG, Kemas Kini 2026 — Jadual 7.1, ms. 94–96) dan **15 peraturan automatik** yang diambil terus dari bab 4.5, 6.2–6.4 dan 7.2.

Fungsi utama: menunjukkan **apa yang belum selesai, apa yang tersekat, dan siapa/borang mana yang patut bertindak** — supaya tiada langkah atau borang tertinggal sebelum markah masuk ke e-BPBP.

---

## Fail

| Fail | Guna |
|---|---|
| `index.html` | Keseluruhan aplikasi (satu fail, tiada dependency, tiada build) |
| `Code.gs` | Backend Google Apps Script untuk simpan data & sync merentas peranti |
| `uji/uji-backend.js` | 18 ujian automatik untuk `Code.gs` (jalan luar talian) |
| `docs/PETA-PROSES-PB-IPGKDA.md` | Peta proses → borang → automasi (rujukan akademik) |

---

## Mod

| Mod | Bila | Data disimpan |
|---|---|---|
| **Demo** | `urlAPI` masih `GANTI_URL_EXEC_ANDA` | `localStorage` pelayar (satu peranti) |
| **Live** | `urlAPI` sudah ditampal | Google Sheets — sync semua peranti |

Badge di kanan atas menunjukkan mod semasa. Mod demo hilang sendiri sebaik URL `/exec` ditampal.

---

## Pemasangan (sekali sahaja)

1. Buka <https://script.google.com> → **New project** → tampal seluruh `Code.gs`.
2. **Run** fungsi `setupSistem()` → benarkan akses. Ia mencipta spreadsheet + sheet `Kursus` dan `Log`, lalu menyimpan ID dalam Script Properties.
3. *(Disyorkan)* **Run** `tunjukKunciData()` → salin nilai `kunci` ke `index.html`:
   ```js
   const KUNCI_DATA = 'xxxxxxxxxxxxxxxxxxxxxxxx';
   ```
   Selepas kunci diset, semua muat/simpan memerlukan kunci itu. Untuk membuka semula: run `buangKunciData()`.
4. **Deploy → New deployment → Web app** · Execute as **Me** · Who has access **Anyone with the link** → salin URL `/exec`.
5. Tampal URL itu ke `index.html`:
   ```js
   const urlAPI = 'https://script.google.com/macros/s/AKfy.../exec';
   ```
6. Hoskan `index.html` di GitHub Pages (atau buka terus dari fail) → **Ctrl+Shift+R**.

> Bila `Code.gs` dikemas kini kemudian: **Deploy → Manage deployments → Edit → New version**. URL `/exec` kekal sama.
> Gejala deploy lama: app memaparkan `Aksi tidak dikenali` atau `Ralat sambungan`.

---

## Struktur data

Satu kursus = satu baris dalam sheet `Kursus`:

| id | kod | nama | json | dikemaskini | oleh |
|---|---|---|---|---|---|

Keseluruhan rekod (tugasan, pelajar, markah, sampel, 17 langkah, bukti) disimpan sebagai JSON dalam lajur `json`. Ini bermakna **medan baharu tidak memerlukan migrasi lajur**.

Rekod kursus:

```
kod, nama, program, semester, pensyarah, sme, kja, pd
minggu, jppPB, wpb, wpep, pemeriksa, skala, jsu
tugasan[]   { nama, jenis(Individu|Kumpulan), cara(Individu|Kumpulan|Campuran), wajaran, jpp }
pelajar[]   { ag, nama, markah }
moderasi[]  { ag, kelompok(Tinggi|Sederhana|Rendah), p1, p2, p3 }
langkah{}   1..17 -> { status(belum|siap|na), tarikh, catatan }
bukti{}     hpk, objektif, bilTajuk, mukaDepan11, mukaDepan8,
            borang0404, sampelAudit9, maklumBalas
```

---

## API

| Aksi | Kaedah | Badan | Balasan |
|---|---|---|---|
| `versi` | GET | — | `{status, versi}` |
| `muat` | GET | — | `{status, versi, kursus:[...]}` |
| `simpan` | POST | `{kursus:[...]}` | `{status, bilangan}` |
| `padam` | POST | `{id}` | `{status, dipadam}` |

POST mesti `Content-Type: text/plain;charset=utf-8` (bukan `application/json`) — jika tidak, CORS preflight gagal dan pelayar melaporkan `Failed to fetch`.

---

## 15 peraturan yang disemak

| ID | Peraturan | Rujukan |
|---|---|---|
| R1 | Hari asas = (minggu ÷ 2) × 6; tempoh tugasan = bundar(JPP ÷ JPP PB × hari asas), min 1 | 4.5.2 |
| R2 | Kerja kumpulan ≤50% wajaran PB; pentaksiran kumpulan ≤30% | 4.5.4/4.5.5 |
| R3 | Jumlah wajaran semua tugasan = wajaran PB dalam MK (bukan 100%) | 4.5.3(vii) |
| R4 | JST: HPK, objektif (tidak mengulang HPK), ≥2 tajuk | 4.5.3 |
| R5 | JSU wajib jika ada ujian/kuiz | 4.6(ii) |
| R6 | Muka depan: 11 butiran 4.6(iii) + 8 butiran 7.1(c) | 4.6(iii), 7.1(c) |
| R7 | Semua markah 1 tempat perpuluhan | 6.2 |
| R8 | Sampel moderasi: ≥15 skrip → 9 (3+3+3); <15 → 3 (1+1+1); 1 pemeriksa → tiada moderasi | 6.3.2 |
| R9 | Beza <5% (atau 3 markah bagi /60) → kekal P1; ≥ → pusingan 2 → penyelarasan | 6.3.2(d–j), Lampiran 7 |
| R10 | Kes <50% disemak semula + LAM-PT-04-04 | 6.3.2(i–j) |
| R11 | Kes ≥90% disemak semula + LAM-PT-04-04 | 6.3.2(k) |
| R12 | Taburan: ≥3 gred merentasi ≥2 kategori; tidak terpencong (>80% satu gred) | 7.2 |
| R13 | e-BPBP hanya selepas verifikasi fasa selepas moderasi | 6.3.3 |
| R14 | 9 sampel diserah kepada Unit Peperiksaan untuk audit | 6.4(c) |
| R15 | Pengakuan pelajar terima maklum balas | 4.10 |

---

## Had semasa (belum diautomasikan)

- Tiada import MK (Maklumat Kursus) — kursus, tugasan dan wajaran ditaip sekali.
- Tiada penjanaan PDF borang LAM-PT-04-01/02/03/04 — butiran disemak di app, borang rasmi kekal diisi/dicetak dari templat i-TEMS.
- Tiada penulisan automatik ke e-BPBP/i-TEMS (tiada API rasmi).
- Tiada log masuk berperanan — satu pautan untuk satu kampus. Gunakan `KUNCI_DATA` + tetapan *Restricted* pada spreadsheet.
- Penilaian akademik (markah, justifikasi taburan) kekal keputusan manusia.

---

## Ujian

```bash
cd D:/projek/sistem-pb
node uji/uji-backend.js      # 18 ujian backend (stub Sheets, tiada deploy)
```

UI diuji dalam pelayar: lukisan 17 langkah, gate, 15 peraturan, kes tepi (1 pemeriksa, kelas ≥15, markah tidak sah, taburan terpencong), eksport CSV, cetak, persistens dan paparan 390px.

---

## Versi

- `v1.0.0` — semakan 17 langkah + 15 peraturan + moderasi + taburan + eksport/cetak + backend Sheets.
