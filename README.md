# Albi Knowledge Base

Knowledge base untuk Robot Albi — berisi informasi Alfamind dalam format JSON chunks.

## Struktur

```
map.json          ← Index: keyword → chunk_id (di-bundle di Albi)
chunks/           ← Data lengkap per topik
  ├── alfamind-intro.json
  ├── cara-bergabung.json
  ├── kategori-produk.json
  └── ...
```

## Cara Kerja

1. Albi menyimpan `map.json` secara lokal (ringan, <10KB)
2. Saat user bertanya, Albi mencocokkan keyword dari pertanyaan dengan entries di map
3. Albi fetch chunk yang relevan dari GitHub raw URL
4. Chunk dimasukkan ke system prompt AI sebagai konteks
5. AI menjawab berdasarkan data yang akurat

## Format Chunk

```json
{
  "id": "unique-id",
  "title": "Judul Topik",
  "content": "Isi lengkap penjelasan...",
  "related": ["id-chunk-terkait"]
}
```

## Sumber Data

- 260508_INK_BOP_V001.pptx (Business Opportunity Plan)
- 260508_INK_ABC REKRUT_V001.pptx (ABC Rekrut)
- 260508_INK_ABC PENJUALAN_V001.pptx (ABC Penjualan)
- 260508_INK_ABC MENTORING_V001.pptx (ABC Mentoring)
- 260508_INK_NSOP_V001.pptx (New Store Owner Orientation)

## Menambah Data

1. Buat file JSON baru di `chunks/`
2. Tambahkan entry di `map.json`
3. Push ke repo
