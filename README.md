# Firebase Authentication Testing with Postman

## Overview

Dokumen ini menjelaskan langkah-langkah pengujian **Firebase Authentication** menggunakan **Postman** melalui Firebase Identity Toolkit REST API.
Pengujian dilakukan untuk memahami alur autentikasi sebelum diimplementasikan pada aplikasi mobile.

Pengujian yang dilakukan meliputi:

* Registrasi pengguna
* Pengiriman email verifikasi
* Pengecekan status verifikasi email
* Login pengguna
* Penggunaan ID Token untuk autentikasi

---

# Step 1 — Register User

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=API_KEY

Method
POST

Body (JSON)

```json
{
  "email": "user@email.com",
  "password": "123456",
  "returnSecureToken": true
}
```

Response yang didapatkan antara lain:

* idToken
* refreshToken
* localId

Screenshot hasil request:

<img width="1440" height="900" alt="Register Response" src="https://github.com/user-attachments/assets/75e77085-2444-41da-ae96-64c207779f55"/>

---

# Step 2 — Send Email Verification

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:sendOobCode

Method
POST

Body (JSON)

```json
{
  "requestType": "VERIFY_EMAIL",
  "idToken": "USER_ID_TOKEN"
}
```

Firebase akan mengirimkan email verifikasi ke alamat email yang digunakan saat registrasi.

Screenshot pengiriman email verification:

<img width="1440" height="900" alt="Email Verification" src="https://github.com/user-attachments/assets/7854174f-9772-42d5-b415-a1cb56cd0c31"/>

<img width="1440" height="900" alt="Email Verification 2" src="https://github.com/user-attachments/assets/dec56056-4a33-43ae-a506-e1427075a846"/>

---

# Step 3 — Check Email Verification Status

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:lookup

Method
POST

Response penting yang diperiksa:

```
emailVerified: true / false
```

Jika nilai **true**, maka email sudah berhasil diverifikasi.

Screenshot hasil pengecekan:

<img width="1440" height="900" alt="Check Email Verification" src="https://github.com/user-attachments/assets/ef6df273-20da-4f99-a9e5-b2c0f657bd38"/>

---

# Step 4 — Login User

Endpoint

POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword

Method
POST

Body (JSON)

```json
{
  "email": "user@email.com",
  "password": "123456",
  "returnSecureToken": true
}
```

Jika login berhasil, Firebase akan mengembalikan **ID Token** yang nantinya digunakan untuk autentikasi ke backend.

Screenshot hasil login:

<img width="1440" height="900" alt="Login Response" src="https://github.com/user-attachments/assets/e5c97874-4483-40a9-af78-cbf8fa3bb83f"/>

---

# Authentication Flow Summary

Berikut alur autentikasi yang terjadi:

1. User melakukan registrasi akun.
2. Firebase membuat akun pengguna.
3. Firebase mengirim email verifikasi.
4. User melakukan verifikasi email.
5. User melakukan login.
6. Firebase memberikan **ID Token** yang dapat digunakan untuk autentikasi ke backend API.

---

# Conclusion

Dari hasil pengujian menggunakan Postman, seluruh proses autentikasi Firebase dapat berjalan dengan baik.
Proses registrasi, verifikasi email, serta login berhasil dilakukan dan menghasilkan **ID Token** yang dapat digunakan untuk proses autentikasi pada aplikasi mobile.
