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

### Modifying Port
![](./images/image2.png)

Untuk mengubah port pada server, cukup mengubah port di `TcpListener` di fungsi `main` kemudian sesuaikan pesan printnya
```rs
    let listener = TcpListener::bind("127.0.0.1:8000").await?;
    println!("listening on port 8000");
```

Setelah itu, kita juga perlu mengubah port pada client agar sesuai dengan port server yang baru. Kita bisa melakukannya dengan mengubah port di `ClientBuilder` di fungsi `main`

```rs
    let (mut ws_stream, _) =
        ClientBuilder::from_uri(Uri::from_static("ws://127.0.0.1:8000"))
            .connect()
            .await?;
```

### Small changes, add IP and Port
![](./images/image3.png)

Disini kita perlu melakukan perubahan pada server. Pada server, kita perlu menambahkan kode untuk mencetak "From client ip 'message'". Untuk melakukannya, cukup mengubah broadcast format pada fungsi `handle_connection`

```rs
                        if let Some(text) = msg.as_text() {
                            println!("From client {addr:?} {text:?}");
                            bcast_tx.send(format!("{addr:?} {text:?}"))?;
```
Disini server pada awalnya sudah menyimpan data address dan text dari client yang mengirim messagenya, sehingga kita cukup mengubah broadcastnya agar juga mengirim informasi address dan text tersebut ke client sehingga bisa dicetak oleh client

