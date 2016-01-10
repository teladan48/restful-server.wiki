### Access Token

Setiap User yang berhasil registrasi/login, akan memiliki sebuah `access token`. Token ini digunakan untuk mengidentifikasi setiap request yang dilakukan dari klien ke server. Sehingga tidak ada lalu lintas `username/password` selain saat registrasi dan login.

Contoh user dan token yang bisa digunakan:

```
User Name: Test User
Email: test@teladan07.org
API Token: 123456
```

### Authorization Header

Untuk bisa mengakses URL resource tertentu, `access token` ini harus diikutkan ke dalam `Request Header`, dengan key & value berikut:

```
Authorization: Bearer $access_token / sebagai contoh `$access_token = 123456`
````
```
GET /users HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Authorization: Bearer 123456
Cache-Control: no-cache
```

### Content-Type & Cache Control

Pastikan selalu mengirim dan menerima menggunakan:
```
Content-Type: application/json
Cache-Control: no-cache
```