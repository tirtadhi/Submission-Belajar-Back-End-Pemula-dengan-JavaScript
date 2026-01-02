# Bookshelf API

Proyek Bookshelf API untuk submission Dicoding - Backend Pemula.

## Fitur

- ✅ Menyimpan buku (POST /books)
- ✅ Menampilkan seluruh buku (GET /books)
- ✅ Menampilkan detail buku (GET /books/{bookId})
- ✅ Mengubah data buku (PUT /books/{bookId})
- ✅ Menghapus buku (DELETE /books/{bookId})
- ✅ Query parameters: name, reading, finished
- ✅ ESLint dengan Airbnb style guide

## Instalasi

```bash
npm install
```

## Menjalankan Server

### Mode Production

```bash
npm run start
```

### Mode Development (dengan nodemon)

```bash
npm run start-dev
```

Server akan berjalan di `http://localhost:9000`

## Testing dengan Postman

1. Unduh collection dan environment dari:
   https://github.com/dicodingacademy/a261-backend-pemula-labs/raw/099-shared-files/BookshelfAPITestCollectionAndEnvironment.zip

2. Import kedua file JSON ke Postman

3. Jalankan collection untuk menguji semua endpoint

## ESLint

Untuk menjalankan linting:

```bash
npm run lint
```

## Struktur Proyek

```
bookshelf-api/
├── src/
│   ├── handlers.js    # Handler untuk setiap endpoint
│   ├── routes.js      # Definisi routing
│   ├── server.js      # Inisialisasi server
│   └── store.js       # In-memory storage
├── .eslintrc.json     # Konfigurasi ESLint
├── .gitignore
├── package.json
└── README.md
```

## Teknologi

- Node.js
- Hapi Framework
- nanoid v3
- ESLint dengan Airbnb style guide
