# Popis externí knihovny

***

* Na první řádku lze vidět klíč(String) - "TajnyklickmojiDB", převedený na 16 bitové pole a upravený algoritmy pro AES šifrování.
* Poté je potřeba vytvořit instanci Cipher.
* Poté můžu zašifrovat libovolný String, který se pomocí klíče a instance cipher změní na 16b zašifrované pole -2 řádek
* Toto pole pomocí Base64 encodéru převedu na string - 3.řádek

* Pokud chci zadané heslo dešifrovat je potřeba znát klíč, proto ho používám jako statickou proměnnou. 
* Prvně převedu String zpět pomocá Base 64 decodéru na 16b pole. - 4.řádek
* To pomocí metody decrypt převedu zpět na původní slovo (heslo) 5-řádek

![](https://github.com/JanPodavka/ALG2Semestral/blob/main/Photo/encryptionPNG.png)
