![banner wiki AJMN](https://user-images.githubusercontent.com/94882999/169018270-e409af7c-8d8d-4111-8d9c-c7d45fc3982f.png)
> [◀️ Kembali Ke QG List Data](https://github.com/Yulimus/SMESSVideo/wiki/QG:-List-Data)

[![Cover Bonus Link](https://github.com/Yulimus/SMESSVideo/assets/95454629/8febca2d-0869-44b5-8707-cfca6c99fe29)](https://drive.google.com/file/d/121z63tyYCtlXif1ezOsS_L-s1bZBfG3v/view?usp=sharing)

## Bonus

- Form ini digunakan untuk menentukan bonus yang didapatkan oleh customer dengan beberapa syarat dan ketentuan ketika transaksi pada sistem POS. Bonus yang diberikan adalah produk yang tersedia sesuai dengan data yang dibuat pada form ini.
- Posisi form ini ada pada menu seperti pada gambar.

   ![image](https://user-images.githubusercontent.com/95454629/225489765-73254332-6aea-43b6-8773-1a7c8ef5ea4e.png)

- Klik pada menu `Master Data` → `POS` → `Bonus`, maka akan muncul tampilan form seperti pada gambar.

   ![image](https://user-images.githubusercontent.com/95454629/225490183-f829370f-dac7-4679-8033-0198c6ca1a72.png)

- Berikut ini contoh untuk membuat data bonus yang baru.

   ![image](https://user-images.githubusercontent.com/95454629/225498211-086f0846-1ffc-4538-9acc-023d690af491.png)

   - Klik `New`, kemudian isi `Code` dan Description`.
   - Ceklis `Applies Multiply` jika pemberian bonus berlaku kelipatan pada transaksi POS.
   - Isi `Start Date` dan `End Date` sesuai dengan periode tanggal yang ditentukan.
   - Isi `Max Claim Date` dengan tanggal atau berapa hari untuk klaim bonus setelah tanggal `End Date`.
   - Isi `Caption` berupa teks yang akan tertera pada struk hasil transaksi POS jika customer berhak klaim bonus.
   - Pada tab `Bonus Item`, Isi `Code` dari produk dan berapa `Qty` yang didapatkan untuk klaim bonus seperti gamabar berikut.

      ![image](https://user-images.githubusercontent.com/95454629/225504993-3a8e98f7-4056-4195-8b62-9e1ac0ff1d09.png)
 
   - Pada tab `Requirements` isi data persyaratan apa saja agar kalim bonus terpenuhi seperti gambar berikut.

      ![image](https://user-images.githubusercontent.com/95454629/225505365-a2b125a1-a947-41d8-8284-0549080f7375.png)

      - Terdapat 2 bagian, bagian kiri adalah syarat dan bagian kanan adalah kondisi dari syarat yang ada di sebelah kanan.
      - Pada bagian kiri, Isi `Description` pada tabel dengan deskripsi syarat yang dibuat. 
      - Pada bagian kanan, Isi `Conditions` pada tabel, terdapat 2 `Type` yaitu `Minimum Sales` dan `Minimum Qty`, dapat diisi lebih dari satu data pada `Conditions`. 
         - Untuk `Minimum Sales`, isi dengan kode produk dan berapa penjualan minimal untuk produk yang dibeli jika berhak mendapatkan bonus, bisa juga tanpa mengisi kode produk dan hanya mengisi berapa penjualan minimal agar berlaku secara general tanpa pembelian produk tertentu untuk mendapatkan bonus.
         - Untuk `Minimum Qty`, isi dengan kode produk dan berapa kuantitas produk yang dibeli jika berhak mendapatkan bonus.
      - Ulangi langkah isi `Description` pada tabel jika masih ada syarat lain yang ditambahkan.
      - Yang berlaku untuk klaim bonus hanya satu dari setiap `Descriptions` yang telah dibuat, dan dalam satu `Descriptions` semua `Conditions` harus terpenuhi agar `Descriptions` tersebut berlaku untuk klaim bonus.
   - Jika `Applies Multiply` diceklis maka berlaku kelipatan, misalkan syarat pembelian produk minimal 5 unit maka mendapatkan klaim bonus 1 unit, jika pembelian produk tersebut sebanyak 15 unit maka klaim bonus yang didapatkan sebanyak 3 unit.
   - Jika sudah, klik `OK` maka akan muncul pesan konfirmasi untuk simpan data.

      ![image](https://user-images.githubusercontent.com/95454629/225547349-71115853-88d1-4dde-b577-87703579c630.png)

   - Pilih `Yes`, maka data bonus baru sudah tersimpan.
   - Klik `Test Print` untuk melihat contoh cetakan struk jika berhak klaim bonus atas pembelian pada sistem POS, akan muncul simpan file format pdf untuk tes cetak struk.

      ![image](https://user-images.githubusercontent.com/95454629/225549444-b4cd3e0b-a3bf-42e0-89d6-eb012372b1d0.png)

   - Klik `Save`, kemudian buka file tersebut, berikut contohnya.

      ![image](https://user-images.githubusercontent.com/95454629/225549917-bbea6ce3-ab6a-4b48-97b1-8ca4c300755c.png)

