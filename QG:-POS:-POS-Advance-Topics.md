![banner wiki AJMN](https://user-images.githubusercontent.com/94882999/169018270-e409af7c-8d8d-4111-8d9c-c7d45fc3982f.png)
> [◀️ Kembali Ke QG POS: Home](https://github.com/Yulimus/Quick.Guide.SMESS/wiki/QG:-POS:-Home)

## POS Advance Topics

### Allow User to Cancel Item
- Mengizinkan user untuk membatalkan item pada saat transaksi POS berlangsung, yang dibatalkan adalah seluruh qty item atau sebagian qty item.
- Misalkan terdapat transaksi POS seperti berikut.

   ![image](https://user-images.githubusercontent.com/95454629/227833864-5c4b83fe-824e-409e-afcb-41a3b17db51c.png)

- Qty yang diinput ada 5 tetapi ingin diubah hanya 3 saja yang dibeli, maka 2 unit harus dibatalkan.
- Untuk membatalkan, klik baris item yang dipilih lalu tekan `Delete` pada keyboard, kemudian akan muncul konfirmasi password.

   ![image](https://user-images.githubusercontent.com/95454629/227834979-6ac7157d-9d30-4ea1-b89b-50b2575ec923.png)

- Input password, tekan `Enter` atau klik `OK` maka akan muncul form pembatalan qty seperti berikut.

   ![image](https://user-images.githubusercontent.com/95454629/227835213-bf74f98b-6c74-4168-863e-04fe6dc77bbd.png)

- Input `Quantity` dan `Reason`, tekan `Enter` atau klik `OK` maka akan muncul konfirmasi edit data, pilih `Yes`.

   ![image](https://user-images.githubusercontent.com/95454629/227835463-2a6e5df5-d456-4ba1-bdb8-cf9540fcf15e.png)

- Nilai `Qty` berubah yang asalnya 5 menjadi 3.

   ![image](https://user-images.githubusercontent.com/95454629/227835685-0e746edd-9e7b-4205-9703-d768dbb05984.png)

### Allow User to Cancel Whole Transaction
- Mengizinkan user untuk membatalkan transaksi POS yang sedang berlangsung.
- Tekan `F6` atau klik `Void` pada POS untuk membatalkan transaksi yang sedang berlangsung.

### Allow User to Modify Unit Price and Discount
- Mengizinkan user untuk modifikasi harga unit dan discount pada saat transaksi POS berlangsung.

### Allow User to Re-print Receipt
- Mengizinkan user untuk mencetak ulang struk transaksi POS.

### Allow POS Return
- Mengizinkan untuk melakukan transaksi retur pada sistem POS.

### Global Setting - POS
- Limit input methods to barcodes only.
   - Jika ceklis maka input produk pada sistem POS hanya menggunakan scan barcode saja.
- Allow Session Recap In POS.
   - Jika ceklis maka user diizinkan untuk membuat rekapitulasi session langsung dari POS.

### Variable Price Goods
- Untuk produk yang bisa berubah-ubah nominal harganya isi kode barang pada form berikut.

   ![image](https://github.com/Yulimus/SMESSVideo/assets/95454629/9b251429-6024-4081-9088-c5e1ef08722a)

### POS Service Sales
- Untuk penjualan jasa melalui transaksi POS.
