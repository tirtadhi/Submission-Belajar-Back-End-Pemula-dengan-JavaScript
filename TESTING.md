# Testing Documentation - Bookshelf API

## Cara Menjalankan Server

```bash
# Install dependencies terlebih dahulu
npm install

# Jalankan server
npm start
```

Server akan berjalan di `http://localhost:9000`

## Testing Endpoints

### 1. POST /books - Menambahkan Buku

**Request:**

```bash
curl -X POST http://localhost:9000/books \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Buku Test",
    "year": 2024,
    "author": "Penulis Test",
    "summary": "Ini adalah buku test",
    "publisher": "Penerbit Test",
    "pageCount": 100,
    "readPage": 25,
    "reading": false
  }'
```

**Response (201):**

```json
{
  "status": "success",
  "message": "Buku berhasil ditambahkan",
  "data": {
    "bookId": "VpaQT9HNETlMy2tV"
  }
}
```

**Validasi - Nama Kosong (400):**

```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. Mohon isi nama buku"
}
```

**Validasi - readPage > pageCount (400):**

```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. readPage tidak boleh lebih besar dari pageCount"
}
```

### 2. GET /books - Mendapatkan Semua Buku

**Request:**

```bash
curl -X GET http://localhost:9000/books
```

**Response (200):**

```json
{
  "status": "success",
  "data": {
    "books": [
      {
        "id": "VpaQT9HNETlMy2tV",
        "name": "Buku Test",
        "publisher": "Penerbit Test"
      }
    ]
  }
}
```

**Query Parameters:**

- `?name=buku` - Filter berdasarkan nama (case-insensitive)
- `?reading=1` - Filter buku yang sedang dibaca
- `?finished=1` - Filter buku yang sudah selesai dibaca

### 3. GET /books/{bookId} - Mendapatkan Detail Buku

**Request:**

```bash
curl -X GET http://localhost:9000/books/VpaQT9HNETlMy2tV
```

**Response (200):**

```json
{
  "status": "success",
  "data": {
    "book": {
      "id": "VpaQT9HNETlMy2tV",
      "name": "Buku Test",
      "year": 2024,
      "author": "Penulis Test",
      "summary": "Ini adalah buku test",
      "publisher": "Penerbit Test",
      "pageCount": 100,
      "readPage": 25,
      "finished": false,
      "reading": false,
      "insertedAt": "2026-01-02T05:20:46.439Z",
      "updatedAt": "2026-01-02T05:20:46.439Z"
    }
  }
}
```

**Response Buku Tidak Ditemukan (404):**

```json
{
  "status": "fail",
  "message": "Buku tidak ditemukan"
}
```

### 4. PUT /books/{bookId} - Memperbarui Buku

**Request:**

```bash
curl -X PUT http://localhost:9000/books/VpaQT9HNETlMy2tV \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Buku Test Updated",
    "year": 2024,
    "author": "Penulis Test",
    "summary": "Ini adalah buku test yang diupdate",
    "publisher": "Penerbit Test",
    "pageCount": 100,
    "readPage": 50,
    "reading": true
  }'
```

**Response (200):**

```json
{
  "status": "success",
  "message": "Buku berhasil diperbarui"
}
```

**Response ID Tidak Ditemukan (404):**

```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. Id tidak ditemukan"
}
```

### 5. DELETE /books/{bookId} - Menghapus Buku

**Request:**

```bash
curl -X DELETE http://localhost:9000/books/VpaQT9HNETlMy2tV
```

**Response (200):**

```json
{
  "status": "success",
  "message": "Buku berhasil dihapus"
}
```

**Response ID Tidak Ditemukan (404):**

```json
{
  "status": "fail",
  "message": "Buku gagal dihapus. Id tidak ditemukan"
}
```

## Checklist Submission ✅

- ✅ API dapat menyimpan buku
- ✅ API dapat menampilkan seluruh buku
- ✅ API dapat menampilkan detail buku
- ✅ API dapat mengubah data buku
- ✅ API dapat menghapus buku
- ✅ Project menggunakan port 9000
- ✅ Project memiliki runner script dengan nama start

## Catatan Penting

1. Pastikan menjalankan `npm install` terlebih dahulu sebelum `npm start`
2. Server berjalan di port 9000 sesuai requirement
3. Semua endpoint telah diuji dan bekerja dengan baik
4. Validasi input sudah sesuai dengan kriteria submission
5. Response format sudah sesuai dengan spesifikasi API

## Testing dengan Postman

Collection Postman resmi dari Dicoding dapat digunakan untuk testing otomatis semua endpoint. Import file JSON yang ada di folder `tes/BookshelfAPITestCollectionAndEnvironment/`.
