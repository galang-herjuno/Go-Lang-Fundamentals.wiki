## Print
Print berfungsi untuk mencetak simbol, angka maupun karakter

Pada bahasa Go lang, print dapat dilakukan dengan :
> `fmt.Print("Hello World")`

Namun, jika saya lakukan 
> `fmt.Print("Hello World")`

sebanyak 2 kali, maka akan menjadi

> `Hello WorldHello World`

Oleh karena itu, diperlukan perintah untuk membuat baris baru dengan cara :
`fmt.Println("Hello World)` Karenda dengan adanya **Println** maka karakter atau angka selanjutnya akan dicetak di baris baru

Jika saya ingin 