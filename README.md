# Flutter HTTP Demo

Contoh penggunaan HTTP di Flutter untuk mengambil data album dari API.

- `main.dart` berisi kode untuk tampilan demo.
- `helper/api_helper.dart` menangani permintaan HTTP.
- `model/Album.dart` mendefinisikan model data album.

## Contoh respons API

Demo mengirim `GET https://jsonplaceholder.typicode.com/albums/1`. Jika statusnya `200 OK`, responsnya berbentuk JSON seperti ini.

```json
{
  "userId": 1,
  "id": 1,
  "title": "quidem molestiae enim"
}
```

`Album.fromJson` membaca ketiga field tersebut, dan demo menampilkan `title`.

Jika API mengembalikan status selain `200 OK`, `fetchAlbum()` melempar exception `Gagal load album`, dan demo menampilkan pesan error.
