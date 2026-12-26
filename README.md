# Catatan Fisika

Situs catatan kuliah, dibuat dengan [MkDocs](https://www.mkdocs.org/) dan terbit otomatis lewat GitHub Pages.

## Menambah halaman

1. Buat berkas `.md` di dalam `docs/`, misalnya `docs/fisika-bintang/politrop.md`.
2. Daftarkan di bagian `nav` pada `mkdocs.yml`:

   ```yaml
   - 'Fisika Bintang':
     - 'Politrop': 'fisika-bintang/politrop.md'
   ```

3. Klik **Commit changes**. Situs diperbarui dalam satu atau dua menit.

Jangan pakai Tab di `mkdocs.yml`. Pakai spasi.

## Cara menulis

| Yang diinginkan | Yang ditulis |
|---|---|
| Judul halaman, subjudul | `# Judul`, `## Subjudul` |
| Miring, tebal | `*miring*`, `**tebal**` |
| Tautan | `[teks](halaman-lain.md)` |
| Gambar | `![keterangan](gambar.png)` |
| Rumus dalam kalimat | `\(E = mc^2\)` |
| Catatan kaki | `teks[^1]` lalu di bawah: `[^1]: Isi catatan.` |

Rumus di baris sendiri, dengan baris kosong sebelum dan sesudahnya:

```
$$
\nabla^2 \phi = 4\pi G \rho
$$
```

Rumus bernomor memakai `\begin{equation} ... \label{eq:nama} \end{equation}` dan dirujuk dengan `\(\eqref{eq:nama}\)`.

Kotak catatan, dan kotak jawaban yang bisa dibuka-tutup (isinya menjorok empat spasi):

```
!!! note "Judul kotak"
    Isi catatan.

??? note "Jawaban"
    Isi jawaban.
```

## Melihat hasil di komputer sendiri (tidak wajib)

```
pip install -r requirements.txt
mkdocs serve
```

Lalu buka http://127.0.0.1:8000.
