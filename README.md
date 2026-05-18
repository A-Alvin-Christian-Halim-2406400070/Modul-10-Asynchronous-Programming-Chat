# Modul-10-Asynchronous-Programming-Chat

## Reflection

### Original Code and how it runs
![](./images/image1.png)

Untuk menjalankan server dan klien:
1. Buka 4 terminal terpisah
2. Pada terminal pertama jalankan `cargo run --bin server`
3. Pada 3 terminal lainnya jalankan `cargo run --bin client`
4. Untuk mencobanya bisa ketik sebuah pesan di salah satu client kemudian enter

Ketika sebuah pesan dikirim dari salah satu client, server akan menerima pesan tersebut lalu mencetaknya dan mengirimkan pesan itu ke semua client sehingga semua client akan menerima pesan tersebut dan mencetaknya ke terminal


