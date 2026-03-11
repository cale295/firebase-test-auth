# Firebase Authentication Testing with Postman

## 📱 Project Overview

Project ini bertujuan untuk melakukan pengujian proses autentikasi menggunakan **Firebase Authentication** melalui **REST API** dengan bantuan **Postman** sebelum diimplementasikan pada aplikasi mobile.

Pengujian ini dilakukan untuk memastikan bahwa proses autentikasi seperti **registrasi pengguna, verifikasi email, login, serta penggunaan token autentikasi** dapat berjalan dengan baik.

---

## 🛠 Technologies Used

* **Firebase Authentication**
* **Firebase Identity Toolkit REST API**
* **Postman**
* **Backend API**
* **Flutter** (untuk implementasi aplikasi mobile)

---

## 🎯 Objectives

Tujuan dari pengujian ini adalah:

1. Memastikan proses **registrasi pengguna** berjalan dengan benar.
2. Memastikan sistem dapat **mengirim email verifikasi** kepada pengguna.
3. Memastikan pengguna dapat **login setelah email terverifikasi**.
4. Memastikan **ID Token Firebase** dapat digunakan untuk mengakses endpoint backend yang membutuhkan autentikasi.

---

## 🔄 Authentication Flow

Alur proses autentikasi pada sistem ini adalah sebagai berikut:

1. User melakukan **registrasi akun** menggunakan Firebase Authentication API.
2. Firebase mengirimkan **email verification** kepada pengguna.
3. User melakukan **verifikasi email** melalui link yang dikirimkan.
4. User melakukan **login** menggunakan email dan password.
5. Firebase mengembalikan **ID Token**.
6. Token digunakan untuk mengakses **endpoint backend yang dilindungi**.

---

## 🧪 API Testing using Postman

### 1️⃣ Register User

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=API_KEY

Request Body

```json
{
  "email": "user@email.com",
  "password": "123456",
  "returnSecureToken": true
}
```

Response yang diterima antara lain:

* idToken
* refreshToken
* localId

---

### 2️⃣ Send Email Verification

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:sendOobCode

Request Body

```json
{
  "requestType": "VERIFY_EMAIL",
  "idToken": "USER_ID_TOKEN"
}
```

Firebase akan mengirimkan email verifikasi kepada pengguna.

---

### 3️⃣ Check Email Verification Status

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:lookup

Response penting

```
emailVerified: true / false
```

---

### 4️⃣ Login User

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword

Request Body

```json
{
  "email": "user@email.com",
  "password": "123456",
  "returnSecureToken": true
}
```

Jika berhasil, Firebase akan mengembalikan **ID Token** yang digunakan untuk autentikasi.

---

### 5️⃣ Access Protected Backend Endpoint

Header Authorization

```
Authorization: Bearer <ID_TOKEN>
```

Jika token valid maka request akan berhasil dan user dapat mengakses endpoint backend.

---

## 📷 Testing Screenshots

Tambahkan beberapa screenshot hasil pengujian dari Postman, seperti:

* Register Success Response
* Email Verification Request
* Login Success Response
* Access Protected Endpoint

---

## ✅ Testing Result

Berdasarkan pengujian yang dilakukan menggunakan Postman, seluruh endpoint authentication Firebase dapat berjalan dengan baik. Proses registrasi, verifikasi email, login, serta penggunaan token autentikasi berhasil dilakukan tanpa kendala.

---

## 📌 Conclusion

Pengujian menggunakan Postman membantu memastikan bahwa sistem autentikasi Firebase berjalan dengan baik sebelum diintegrasikan ke dalam aplikasi mobile. Dengan melakukan pengujian API terlebih dahulu, proses debugging menjadi lebih mudah dan risiko kesalahan pada aplikasi dapat diminimalkan.
