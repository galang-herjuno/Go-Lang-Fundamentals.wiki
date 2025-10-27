## Print
Print berfungsi untuk mencetak simbol, angka maupun karakter

Pada bahasa Go lang, print dapat dilakukan dengan :
> `fmt.Print("Hello World")`

Namun, jika saya lakukan 
> `fmt.Print("Hello World")`

sebanyak 2 kali, maka akan menjadi

> `Hello WorldHello World`


Oleh karena itu, diperlukan perintah untuk membuat baris baru dengan cara 
`fmt.Println("Hello World)` Karenda dengan adanya **Println** maka karakter atau angka selanjutnya akan dicetak di baris baru
terdapat alternatif, yaitu menggunakan **\n** pada akhir string, misalnya `fmt.Print("Hello World \n")  

Jika saya menggunakan `fmt.Println("Hello World)` sebanyak 2 kali, maka hasilnya akan menjadi 
> `Hello World`

> `Hello World`

Jadi, setelah mencetak karakter, maka akan otomatis dicetak dibawahnya

Untuk mencetak angka yang berada di dalam variable, kita perlu menggunakan `fmt.Printf("Hello World %d",Nama_Variable)`<br>
<br>Variable memiliki beberapa tipe data, diantaranya adalah **Bilangan Bulat, Bilangan desimal, Karakter dan True or False**
<br>Untuk menampilkan **string**, anda dapat menggunakan `%s`<br>
Untuk menampilkan **Bilangan Bulat**, anda dapat menggunakan `%d`<br>
Untuk menampilkan **Bilangan Desimal**, anda dapat menggunakan `%f` anda dapat membatasi berapa banyak di belakang koma, misalnya saya ingin membatasi hanya ada 2 angka dibelakang koma, maka saya dapat menulis `%.2f`.

***

## Scan  
Scan adalah perintah di dalam pemrograman untuk mengambil data yang di input oleh _user_, data yang di input oleh _user_ diantaranya adalah integer, float, boolean dan string<br>
test