## Print
Print berfungsi untuk mencetak simbol, angka maupun karakter

Pada bahasa Go lang, print dapat dilakukan dengan :
> `fmt.Print("Hello World")`

Namun, jika saya lakukan 
> `fmt.Print("Hello World")`

sebanyak 2 kali, maka akan menjadi

> `Hello WorldHello World`<br>

Oleh karena itu, diperlukan perintah untuk membuat baris baru dengan cara 
`fmt.Println("Hello World)` Karenda dengan adanya **Println** maka karakter atau angka selanjutnya akan dicetak di baris baru
terdapat alternatif, yaitu menggunakan **\n** pada akhir string, misalnya `fmt.Print("Hello World \n")  

Jika saya menggunakan `fmt.Println("Hello World)` sebanyak 2 kali, maka hasilnya akan menjadi 
> `Hello World`

> `Hello World`

Jadi, setelah mencetak karakter, maka akan otomatis dicetak dibawahnya

Untuk mencetak angka yang berada di dalam variable, kita perlu menggunakan `fmt.Printf("Hello World %d",Nama_Variable)`<br>
<br>Variable memiliki beberapa tipe data, diantaranya adalah **Bilangan Bulat, Bilangan desimal, Karakter dan True or False**<br>

***


### Jenis karakter untuk menampilkan tipe data
`%s` Untuk menampilkan tipe data **String**<br>
`%d` Untuk menampilkan tipe data **Integer**<br>
`%f` Untuk menampilkan tipe data **Float** (bilangan desimal)<br>
`%.2f` Untuk menampilkan tipe data **Float** dengan batas 2 digit dibelakang koma<br>
***

## Scan
Scan adalah perintah di dalam pemrograman untuk mengambil data yang di input oleh _user_, data yang di input oleh _user_ diantaranya adalah integer, float, boolean dan string<br>

Pada kasus ini, saya meminta inputan dari user
```Go
var a int
fmt.Scan(&a)
fmt.Print(a)