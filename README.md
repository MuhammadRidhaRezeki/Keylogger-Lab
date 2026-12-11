# Keylogger-Lab

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![UI](https://img.shields.io/badge/UI-Tkinter-8A2BE2)](https://docs.python.org/3/library/tkinter.html)
[![Dependency](https://img.shields.io/badge/Dependency-stdlib%20only-2f7a5a)](#jalankan)
[![Output](https://img.shields.io/badge/Output-CSV-217346)](#format-log)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Lab keamanan kecil berbasis Tkinter: aplikasi merekam karakter yang diketik di dalam kolom teksnya sendiri dan menuliskannya ke `logs/keystrokes.csv` dengan timestamp. Dibuat untuk mempelajari cara kerja event keyboard dan pencatatan input dari sisi defensif/edukasi.

> Perekaman terikat pada event `<KeyPress>` widget `Text` di jendela aplikasi ini. Tidak ada hook global, tidak ada koneksi jaringan, tidak ada dependency di luar Python stdlib.

> ⚠️ **Penggunaan yang diizinkan:** proyek ini adalah lab edukasi. Jalankan hanya di perangkat milikmu sendiri, dan hanya untuk teks pengujian yang kamu ketik sendiri. Jangan gunakan untuk merekam ketikan orang lain atau di sistem yang bukan milikmu / tanpa izin eksplisit pemiliknya.

---

## Daftar isi

- [Fitur](#fitur)
- [Tech stack](#tech-stack)
- [Jalankan](#jalankan)
- [Alur](#alur)
- [Format log](#format-log)
- [Struktur kode](#struktur-kode)
- [Perilaku tombol](#perilaku-tombol)
- [Struktur folder](#struktur-folder)
- [Sebelum push](#sebelum-push)
- [Lisensi](#lisensi)

---

## Fitur

- Rekam karakter tercetak yang diketik di kolom teks aplikasi, lengkap dengan timestamp per karakter.
- Kontrol manual **START** / **STOP** / **CLEAR** dengan indikator status berwarna (merah `STOPPED`, hijau `RECORDING`).
- Umpan balik langsung: setiap karakter yang terekam muncul di `Listbox` sebagai `timestamp | 'karakter'`.
- Log CSV mode append — baris lama tidak ditimpa saat aplikasi ditutup lalu dibuka lagi.
- Tombol kontrol dan karakter non-tercetak otomatis diabaikan oleh filter `capture_key`.

## Tech stack

| Bagian | Teknologi |
|---|---|
| Bahasa | Python 3 (stdlib saja) |
| GUI | Tkinter / ttk (`Text`, `Listbox`, `Label`, `Button`) |
| Output | CSV via modul `csv`, encoding UTF-8 |
| Dependency eksternal | Tidak ada |

---

## Jalankan

```powershell
cd Keylogger-Lab
python main.py
```

Membutuhkan Python 3 dengan modul `tkinter` tersedia. Tidak ada `pip install`, tidak ada virtual environment, tidak ada file konfigurasi.

Jendela berukuran `650x480`, tidak dapat di-resize, dengan judul **Python Keylogger Lab**. Klik **START**, ketik teks pengujian di kolom teks, lalu klik **STOP** untuk berhenti; hasil rekaman ada di `logs/keystrokes.csv`.

---

## Alur

```mermaid
flowchart LR
    START[Tombol START] --> REC[recording = True]
    REC --> STATUS[Status: RECORDING]
    UI[Kolom Text] -->|KeyPress| CAP[capture_key]
    CAP --> FILTER{char satu karakter tercetak?}
    FILTER -->|ya| WRITE[Append CSV]
    FILTER -->|tidak| SKIP[Abaikan]
    WRITE --> LIST[Listbox]
    STOP[Tombol STOP] --> IDLE[recording = False]
```

`capture_key` mengabaikan tombol kontrol dan apa pun yang bukan satu karakter tercetak. Setiap karakter yang lolos filter ditulis segera dengan `csv.writer`, lalu barisnya muncul di `Listbox`.

---

## Format log

Lokasi: `logs/keystrokes.csv`. Folder `logs/` dibuat otomatis saat modul diimpor.

```csv
2026-11-27 10:14:02,h
2026-11-27 10:14:02,e
2026-11-27 10:14:03,l
2026-11-27 10:14:03,l
2026-11-27 10:14:04,o
```

| Kolom | Contoh | Keterangan |
|---|---|---|
| `timestamp` | `2026-11-27 10:14:02` | `datetime.now()` dengan format `%Y-%m-%d %H:%M:%S` |
| `karakter` | `h` | `event.char`, satu karakter tercetak |

File dibuka dengan mode append, `newline=""`, dan encoding `utf-8`. Baris lama tidak ditimpa saat aplikasi ditutup lalu dibuka lagi.

---

## Struktur kode

| Bagian | Detail |
|---|---|
| `LOG_DIR`, `LOG_FILE` | `logs/`, `logs/keystrokes.csv`; `os.makedirs(..., exist_ok=True)` |
| `KeyloggerLab.__init__` | Inisialisasi `recording = False`, ukuran jendela, judul |
| `create_ui()` | Label judul `KEYLOGGER LAB`, label status, `Text` 9x65, frame tombol, `Listbox` 8x75 |
| `start_recording()` | Set `recording = True`, status hijau `RECORDING`, tulis notifikasi ke Listbox |
| `stop_recording()` | Set `recording = False`, status merah `STOPPED`, tulis notifikasi ke Listbox |
| `capture_key(event)` | Filter `event.char`, tulis CSV, tampilkan `f"{timestamp} | {event.char!r}"` |
| `clear_input()` | `delete("1.0", tk.END)` pada `Text`, tidak menghapus log |

Binding yang dipakai: `self.input_box.bind("<KeyPress>", self.capture_key)`.

---

## Perilaku tombol

| Tombol | Efek |
|---|---|
| **START** | Mulai merekam; status berubah dari merah ke hijau |
| **STOP** | Menghentikan perekaman; status kembali merah |
| **CLEAR** | Mengosongkan isi kolom teks; CSV tetap utuh |

Status awal adalah `● STOPPED` dengan warna merah. Teks pengujian diketik di kolom `Text` yang memakai font `Consolas 11`.

---

## Struktur folder

```text
Keylogger-Lab/
├── .gitignore
├── LICENSE
├── README.md
├── main.py
└── logs/               # dibuat saat runtime, diabaikan git
    └── keystrokes.csv
```

`logs/keystrokes.csv` dibuat saat runtime dan sudah tercakup `.gitignore` (`logs/`, `*.csv`), jadi hasil sesi uji tidak ikut ter-commit.

---

## Sebelum push

`.gitignore` sudah mengabaikan `logs/`, `*.csv`, `__pycache__/`, dan `*.py[cod]`. Yang tetap perlu dicek manual:

| Item | Lokasi | Tindakan |
|---|---|---|
| Path absolut | tidak ada | modul memakai path relatif terhadap working directory |

Jalankan dari folder `Keylogger-Lab` agar `logs/` dibuat di tempat yang diharapkan. Bila dijalankan dari folder lain, `LOG_DIR` mengikuti `current working directory`, bukan lokasi `main.py`.

---

## Lisensi

[MIT](LICENSE) © 2026 Muhammad Ridha Rezeki
