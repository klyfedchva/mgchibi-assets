<p align="center">
  <img src="hola.gif" width="520" alt="hola">
</p>

# MGChibi

Kumpulan maskot chibi yang dipakai di [MGKOMIK](https://one.mgkomik.id), situs baca komik berbahasa Indonesia. Maskot ini muncul di beberapa bagian situs: saat pembaca bertemu halaman error, di kartu ajakan gabung komunitas, dan sebagai pemandu waktu pembaca baru pertama kali datang. Tujuannya sederhana, supaya situs terasa lebih hidup dan momen yang biasanya menyebalkan seperti halaman error jadi sedikit lebih ramah.

Semua gambar disimpan dalam format WebP dengan latar transparan, jadi bisa langsung ditempel di atas latar terang maupun gelap tanpa kotak putih di sekelilingnya. Ukuran filenya juga kecil, rata-rata sekitar 12 sampai 24 KB per gambar, sehingga tidak memperberat halaman.

Repo ini dibuka untuk dilihat dan dijadikan referensi. Gambarnya tidak untuk dipakai di proyek lain, penjelasan lengkapnya ada di bagian [Usage](#usage).

## How It's Made

Karakter, konsep, dan arah gayanya dirancang oleh MGKOMIK. Setelah itu gambarnya dipoles dengan bantuan AI, misalnya merapikan garis, menyamakan warna antar gambar, dan menambah detail kecil pada ekspresi, sebelum akhirnya dipakai di situs. Setiap gambar dicek ulang supaya gayanya tetap konsisten satu sama lain.

## Guide Tour

<img src="mascot/guide/guide.webp" width="200" alt="guide">

Maskot berkacamata dengan jas, dasi merah, tongkat penunjuk, dan buku ini muncul di pojok kanan layar saat pembaca baru membuka MGKOMIK untuk pertama kali. Dia menemani tur pengenalan situs: mulai dari tes kecepatan koneksi, mengenalkan halaman beranda, jelajah, dan library, menjelaskan pengaturan tampilan saat membaca, sampai mengajak menyalakan backup otomatis supaya bookmark dan riwayat baca tidak hilang.

File: `mascot/guide/guide.webp`

## Community

Empat maskot ini dipakai di kartu ajakan gabung komunitas yang ada di beranda. Di setiap gambar maskotnya memeluk logo platform yang bersangkutan, supaya pembaca langsung tahu kartu mana yang mengarah ke Discord, Telegram, WhatsApp, atau halaman donasi.

<table>
<tr><td align="center" width="25%"><img src="mascot/community/discord.webp" width="160" alt="Discord"><br>Discord</td><td align="center" width="25%"><img src="mascot/community/telegram.webp" width="160" alt="Telegram"><br>Telegram</td><td align="center" width="25%"><img src="mascot/community/whatsapp.webp" width="160" alt="WhatsApp"><br>WhatsApp</td><td align="center" width="25%"><img src="mascot/community/donasi.webp" width="160" alt="Donasi"><br>Donasi</td></tr>
</table>

## Error Pages

Setiap kode error HTTP punya maskot dengan ekspresi dan properti sendiri, dan setiap maskot memegang papan bertuliskan kode serta nama errornya. Misalnya maskot 404 tampak bingung dengan kaca pembesar dan tanda tanya karena halamannya tidak ketemu, sementara maskot 503 tertidur dengan jam di sebelahnya karena server sedang tidak bisa melayani. Nama file setiap gambar sama dengan kode errornya, jadi gampang dicocokkan saat dipasang.

### 4xx Client Errors

Error dari sisi pengunjung, misalnya halaman yang dicari tidak ada, akses yang ditolak, atau permintaan yang tidak bisa diproses.

<table>
<tr><td align="center" width="25%"><img src="mascot/error/400.webp" width="140" alt="400"><br><b>400</b><br><sub>Bad Request</sub></td><td align="center" width="25%"><img src="mascot/error/401.webp" width="140" alt="401"><br><b>401</b><br><sub>Unauthorized</sub></td><td align="center" width="25%"><img src="mascot/error/402.webp" width="140" alt="402"><br><b>402</b><br><sub>Payment Required</sub></td><td align="center" width="25%"><img src="mascot/error/403.webp" width="140" alt="403"><br><b>403</b><br><sub>Forbidden</sub></td></tr>
<tr><td align="center" width="25%"><img src="mascot/error/404.webp" width="140" alt="404"><br><b>404</b><br><sub>Not Found</sub></td><td align="center" width="25%"><img src="mascot/error/405.webp" width="140" alt="405"><br><b>405</b><br><sub>Method Not Allowed</sub></td><td align="center" width="25%"><img src="mascot/error/406.webp" width="140" alt="406"><br><b>406</b><br><sub>Not Acceptable</sub></td><td align="center" width="25%"><img src="mascot/error/408.webp" width="140" alt="408"><br><b>408</b><br><sub>Request Timeout</sub></td></tr>
<tr><td align="center" width="25%"><img src="mascot/error/409.webp" width="140" alt="409"><br><b>409</b><br><sub>Conflict</sub></td><td align="center" width="25%"><img src="mascot/error/410.webp" width="140" alt="410"><br><b>410</b><br><sub>Gone</sub></td><td align="center" width="25%"><img src="mascot/error/411.webp" width="140" alt="411"><br><b>411</b><br><sub>Length Required</sub></td><td align="center" width="25%"><img src="mascot/error/412.webp" width="140" alt="412"><br><b>412</b><br><sub>Precondition Failed</sub></td></tr>
<tr><td align="center" width="25%"><img src="mascot/error/413.webp" width="140" alt="413"><br><b>413</b><br><sub>Payload Too Large</sub></td><td align="center" width="25%"><img src="mascot/error/414.webp" width="140" alt="414"><br><b>414</b><br><sub>URI Too Long</sub></td><td align="center" width="25%"><img src="mascot/error/415.webp" width="140" alt="415"><br><b>415</b><br><sub>Unsupported Media Type</sub></td><td align="center" width="25%"><img src="mascot/error/416.webp" width="140" alt="416"><br><b>416</b><br><sub>Range Not Satisfiable</sub></td></tr>
<tr><td align="center" width="25%"><img src="mascot/error/417.webp" width="140" alt="417"><br><b>417</b><br><sub>Expectation Failed</sub></td><td align="center" width="25%"><img src="mascot/error/418.webp" width="140" alt="418"><br><b>418</b><br><sub>I'm a Teapot</sub></td><td align="center" width="25%"><img src="mascot/error/421.webp" width="140" alt="421"><br><b>421</b><br><sub>Misdirected Request</sub></td><td align="center" width="25%"><img src="mascot/error/422.webp" width="140" alt="422"><br><b>422</b><br><sub>Unprocessable Content</sub></td></tr>
<tr><td align="center" width="25%"><img src="mascot/error/423.webp" width="140" alt="423"><br><b>423</b><br><sub>Locked</sub></td><td align="center" width="25%"><img src="mascot/error/424.webp" width="140" alt="424"><br><b>424</b><br><sub>Failed Dependency</sub></td></tr>
</table>

### 5xx Server Errors

Error dari sisi server, misalnya server sedang bermasalah, sedang dalam perawatan, atau terlalu lama memberi jawaban.

<table>
<tr><td align="center" width="25%"><img src="mascot/error/500.webp" width="140" alt="500"><br><b>500</b><br><sub>Internal Server Error</sub></td><td align="center" width="25%"><img src="mascot/error/502.webp" width="140" alt="502"><br><b>502</b><br><sub>Bad Gateway</sub></td><td align="center" width="25%"><img src="mascot/error/503.webp" width="140" alt="503"><br><b>503</b><br><sub>Service Unavailable</sub></td><td align="center" width="25%"><img src="mascot/error/504.webp" width="140" alt="504"><br><b>504</b><br><sub>Gateway Timeout</sub></td></tr>
</table>

## Folder Structure

```text
mascot/
  guide/       maskot tur panduan (1 gambar)
  community/   maskot kartu komunitas (4 gambar)
  error/       maskot halaman error, nama file = kode HTTP (26 gambar)
```

Total ada 31 gambar. Semua memakai format WebP dengan latar transparan.

## Usage

Repo ini boleh dilihat dan dipelajari. Silakan perhatikan gaya gambar, pilihan warna, ekspresi, maupun cara maskot ini dipakai di berbagai bagian situs, lalu jadikan contoh atau inspirasi untuk membuat maskot orisinal milikmu sendiri.

Yang tidak boleh dilakukan tanpa izin tertulis dari MGKOMIK:

- memakai, menyalin, atau mengunggah ulang gambar-gambar ini di situs, aplikasi, bot, atau proyek lain;
- mengedit, menjiplak, atau membuat versi turunan yang masih jelas merupakan karakter MGChibi, lalu memakainya sebagai maskot atau identitas brand sendiri;
- memakai gambar ini untuk tujuan komersial apa pun, termasuk menjualnya.

Melakukan fork pada repo ini di GitHub tidak berarti mendapat izin untuk memakai gambarnya. Kalau kamu ingin memakai maskot ini untuk keperluan tertentu, hubungi MGKOMIK terlebih dahulu untuk meminta izin.
