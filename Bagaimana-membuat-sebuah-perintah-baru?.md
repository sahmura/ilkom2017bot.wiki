Dalam membuat sebuah perintah baru tentu kita harus punya bayangan mau perintah seperti apa dan bagaimana metodenya.
Metode yang paling umum adalah dengan mengambil data dari sebuah REST:API lalu diekstrak dan dikirimkan berupa file json.

Hal-hal yang perlu dipahami adalah

- Bagaimana mengambil data json.
- Array assosiatif.
- Struktur kode perintah.

#Mengambil data json
Karena ini menggunakan bahasa PHP, berikut cara mengambil data json.

```php
$datajson = file_get_contents('url json');
$dataarray = json_decode($datajson, true);
```
`file_get_content` berfungsi mengambil data json yang ada di web yang kita akan ambil datanya, lalu dimasukkan ke dalam variabel bernama $datajson.

`json_decode` berfungsi mengubah data json menjadi array assosiatif yang bisa kita gunakan kembali.

# Array asosiatif
Array atau larik adalah sekumpulan data yang kita ambil tadi. Misalkan ada data json seperti di bawah ini.

```json
{
    "status": "sukses",
    "Judul": "Belajar PHP dasar",
    "Data": {
               "Tanggal": "29 Januari 2019",
               "Konten": "Isi konten",
            },
    "Penulis": "Khoerul Umam",
}
```
Nah kita bisa mengambil data di atas jika kita sudah `file_get_contents` dan `json_decode`
Berikut caranya.

```php
$datajson = file_get_contents('url json');
$dataarray = json_decode($datajson, true);

//Anggap variabel $dataarray memiliki data seperti yang di atas

$status = $dataarray['status'];     //Mengambil nilai status
$Judul = $dataarray['judul'];       //Mengambil nilai judul (Belajar PHP)
$tanggal = $dataarray['data']['tanggal'];   //Mengambil data tanggal
$konten = $dataarray['data']['konten'];     //Mengambil konten
$Penulis = $dataarray['penulis'];   //Mengambil data penulis
```
Maka variabel di atas sudah terisi nilai dari data json nya.

#Kode perintah
Setelah itu buat file bernama perintah yang akan dibuat. Misalkan kita akan membuat perintah /feeds maka nama foldernya `FeedsCommand.php` (Huruf pertama kapital selebihnya huruf kecil lalu disambung kata Command dengan huruf C kapital)

Isi file itu dengan kode di bawah ini (berdasarkan aturan dari bot library nya)

```php
<?php

namespace Longman\TelegramBot\Commands\UserCommands;

use Longman\TelegramBot\Commands\UserCommand;
use Longman\TelegramBot\Request;

class FeedsCommand extends UserCommand             // Nama class harus sama persis dengan nama file
{
    protected $name = 'feeds';                      // Nama perintah
    protected $description = 'Untuk melihat feed'; // Deskripsi perintah
    protected $usage = '/feeds';                    // Penggunaan perintah
    protected $version = '1.0.0';                  // versi perintah

    public function execute()
    {
        $message = $this->getMessage();            // Mengambil objek pesan

        $chat_id = $message->getChat()->getId();   // Mengambil id dari pengirim yang menggunakan perintah

        // Letakan hasil variabel yang berisi data di sini


        $data = [                                  
            'chat_id' => $chat_id,                 // Set id target yang akan di kirim, biarkan seperti ini.
            'parse_mode' => 'HTML',                // JIka ingin menggunakan format Markdown ubah menjadi 'MARKDOWN'
            'text'    => 'Isi teks yang akan di kirim', // isi pesan yang akan dikirim
        ];

        return Request::sendMessage($data);        // fungsi kirim pesan!
    }
}
```

Begitulah cara untuk membuat perintah baru. See you.

