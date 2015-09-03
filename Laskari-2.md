Laskari 2

## 1. riippuvuuksien injektointi osa 3: Verkkokauppa

Repositorion [https://github.com/mluukkai/ohtu2015/](https://github.com/mluukkai/ohtu2015/) hakemistossa viikko2/Verkkokauppa1 on yksinkertaisen verkkokaupan ohjelmakoodi

* tutustu koodiin, piirrä luokkakaavio ohjelman rakenteesta
* ohjelman luokista <code>Pankki</code>, <code>Varasto</code>, <code>Viitegeneraattori</code> ja <code>Kirjanpito</code> ovat sellaisia, että niistä on tarkoitus olla olemassa vain yksi olio. Tälläisiä ainutkertaisia olioita sanotaan **singletoneiksi**. Koodissa singletonit ovat toteutettu "klassisella tavalla"
  * Singleton on [GoF-kirjan](http://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612/ref=pd_bxgy_b_text_y) yksi alkuperäisistä suunnittelumalleista, lue lisää singletoneista esim. [täältä](http://www.oodesign.com/singleton-pattern.html)
  * Singleton ei ole erinäisistä syistä enää oikein muodissa, ja korvaamme sen seuraavassa tehtävässä
    
* kuten huomaamme, on koodissa toivottoman paljon konkreettisia riippuvuuksia:
  * Varasto --> Kirjanpito
  * Pankki --> Kirjanpito
  * Kauppa --> Pankki
  * Kauppa --> Viitegeneraatori
  * Kauppa --> Varasto
* Pura luokan <code>Kauppa</code> konkreettiset riippuvuudet rajapintojen avulla
  * *HUOM:* NetBeansissa on automaattinen refaktorointiominaisuus, jonka avulla luokasta saa helposti generoitua rajapinnan, jolla on samat metodit kuin luokalla. Klikkaa luokan kohdalla hiiren oikeaa nappia, valitse refactor ja "extract interface"
  * muut riippuvuudet jätetään vielä
   
* Määrittele luokalle sopiva konstruktori, jotta voit injektoida riippuvuudet, konstruktorin parametrien tulee olla tyypiltään **rajapintoja**
* Muokkaa pääohjelmasi seuraavaan tyyliin:

``` java
Kauppa kauppa = new Kauppa(Varasto.getInstance(), Pankki.getInstance(), Viitegeneraattori.getInstance() );
```

##2

##3

##4 Git

##5 Git

##6 Git

##7 Git

##8

##9

##10

##11 Lisenssit 