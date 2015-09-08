Laskari 3 

## 1. EasyB: Kirjautumisen testit

Lue seuraava [https://github.com/mluukkai/ohtu2015/blob/master/web/easyb.md](https://github.com/mluukkai/ohtu2015/blob/master/web/easyb.md)

tutustu linkin takana olevan ohjelman rakenteeseen ja aja siihen liittyvään testit.
* käynnistä ohjelma <code>mvn exec ...</code> -komennolla (ks. [viikon 1 laskarit](Laskari-1#5-maven))
* ohjelman tuntemat komennot ovat __login__ ja __new__

tee User storyn *User can log in with valid username/password-combination* kaikista testeistä ajettavia

## 2. Uuden käyttäjän rekisteröitymisen testit

tee User storyn *A new user account can be created if a proper unused username and a proper password are given* kaikista testeistä ajattavia.

* käyttäjätunnuksen on oltava merkeistä a-z koostuva vähintään 3 merkin pituinen merkkijono, joka ei ole vielä käytössä
* salasanan on oltava pituudeltaan vähintään 8 merkkiä ja sen tulee sisältää vähintään yksi numero tai erikoismerkki
* **Täydennä ohjelmaa siten että testit menevät läpi**

Testejä kannattaa tehdä yksi kerrallaan, laittaen samalla vastaava ominaisuus ohjelmasta kuntoon.

**HUOM** voit vähentää testikoodisi copypastea määrittelemällä testeille apumetodeja. Ohjeita metodien määrittelemiseen ym. [täällä](http://groovy-lang.org/documentation.html)

## 3. Spring jälleen kerran

Ennen kuin sovellus päästään käynnistämään, on se konfiguroitava:

``` java
public static void main(String[] args) {
    UserDao dao = new InMemoryUserDao();
    IO io = new ConsoleIO();
    AuthenticationService auth = new AuthenticationService(dao);
    new App(io, auth).run();
}
```

Muuta ohjelmaa siten, että sovelluksen konfigurointi hoidetaan Springin avulla (joko xml- tai annotaatioperustaisesti), ja main:iksi riittää:

``` java
public static void main(String[] args) {
    ApplicationContext ctx = new FileSystemXmlApplicationContext("src/main/resources/spring-context.xml");
 
    App application = ctx.getBean(App.class);
    application.run();
}
```

Ohjeita löytyy viikon 2 laskareiden [lisämateriaalista](https://github.com/mluukkai/ohtu2015/blob/master/web/riippuvuuksien_injektointi.md#dependency-injection-spring-sovelluskehyksess%C3%A4)

## . FileUserDAO

Laita ohjelma tallettamaan käyttäjätiedot tiedostoon. Hoida asia siten, että teet luokan <code>FileUserDAO</code>, joka toteuttaa rajapinnan <code>UserDAO</code>. Anna FileUserDAO:lle sen käyttämä tiedosto konstruktorin parametrina. Testatessa on edelleen mielekästä käyttää InMemoryUserDAO:a.

* Jos tiedostojen käsittely on päässyt unohtumaan, ohjeita esim. [Ohjelmoinnin jatkokurssin](https://www.cs.helsinki.fi/group/java/s2013-ohpe/ohja/) viikoilta 9 ja 11
  * jos salasanatiedosto sijaitsee projektihakemiston juuressa, sen luettavaksi avaaminen onnistuu komennolla <code>new Scanner(new File("salasanat.txt"));</code>
  * päätä itse mitä tapahtuu tilanteessa, jossa parametrina annettua tiedostoa ei ole olemassa

Jos teit edellisen tehtävän, muokkaa Spring-konfiguraatiosi ottamaan huomioon uusi tilanne. Huom: joutunet konfiguroimaan FileUserDAO:n xml:ssä, sillä merkkijonomuotoista konstruktoriparametria ei pysty injektoimaan @Autowired-annotaatiolla. Ohje String-tyyppisen arvon injektointiin xml-konfiguraatiossa [täällä](http://www.roseindia.net/tutorial/spring/spring3/ioc/springconstructorargs.html)

##4 Mockitus

##5 Mockitus

##6 Mockitus

##7 Wiremockitus