## 1. Hello Maven!

Selvitä itsellesi mitä Maven-pluginilla tarkoitetaan:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-programming-maven.html#writing-plugins-what-is-plugin

Tehtyäsi tämän tehtävän olet tehnyt yksinkertaisen Maven pluginin, joka tulostaa syöttämäsi merkkijonon info-lokiin. Tehtävä tarjoaa perustan myös paljon haastavamman pluginin kirjoitukseen.

Plugin Descriptor määrittelee mm. Maven pluginin Mojot, niiden käyttäytymisen ja paljon muuta. Emme kirjoita tässä tehtävässä omaa descriptoria vaan annamme Mavenin generoida descriptorin puolestamme. Tutustu silti päälipuolisesti seuraavan sivun sisältöön:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-plugin-descriptor.html

Maven plugin koostuu joukosta Mojoja, joista jokainen on oma javaluokkansa. Mojoa vastaava javaluokka sisältää joukon annotaatioita, jotka kertovat Mavenille kuinka pluginia vastaava descriptori luodaan.

Ennen kuin voimme aloittaa Mojojen koodauksen on luotava uusi Maven projekti. Maven Archetype pluginin generate goal luo tyhjän pluginille sopivan projektin:
```
mvn archetype:generate \
        -DgroupId=GROUPID \
        -DartifactId=PLUGININ_NIMI-maven-plugin \
        -DarchetypeGroupId=org.apache.maven.archetypes \
        -DarchetypeArtifactId=maven-archetype-mojo
```
Jos nimeämiskäytännöt ovat sinulle vielä epäselviä niin lue tämä:
https://maven.apache.org/guides/mini/guide-naming-conventions.html

Huom! ArtifactId on hyvä määritellä muodossa:
PLUGININ_NIMI-maven-plugin, tai maven-PLUGININ_NIMI-plugin

Uusi projektisi sisältää nyt POM:n ja esimekki-Mojon. Tärkeimpänä huomiona POM:n elementti &lt;packaging&gt;, joka määrittelee pakkauksen olevan muotoa maven-plugin. Elementti muuttaa Mavenin lifecycle:ä siten, että Plugin Descriptor luodaan automaattisesti ajamalla _mvn install_ projektin kansiossa. Lue lisää aiheesta täältä:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-creating-plugin-project

Kirjoitetaan seuraavaksi pluginimme ensimmäinen Mojo! Luo samaan kansioon esimerkki-Mojon kanssa luokka <code>ViestiMojo.java</code>:
```
public class ViestiMojo {
    //...
}
```

Jokaisen pluginin on toteutettava rajapinta <code>org.apache.maven.plugin.Mojo</code>.
Me toteutamme rajapinnan perimällä luokan <code>org.apache.maven.plugin.AbstractMojo</code>.

```
public class ViestiMojo extends AbstractMojo {
    //...
}
```

Selvitä itsellesi, mitkä tärkeät metodit AbstractMojo tarjoaa:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-simple-java-mojo

Ja ota selvää loggauksen eri tasoista:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-logging

Lisätään Mojoon attribuutti _viesti_ ja metodi jolla viesti lähetetään info-lokiin.

```
//...
private Object viesti = "Hello maven!;

public void execute() throws MojoExecutionException, MojoFailureException {
    getLog().info(viesti.toString());
}
//...
```

Mojostamme puuttuu vielä annotaatio, josta Maven generoi plugin descriptorin. MAven-pluginit annototoidaan hieman erikoisella tavalla kommenttien sisään. Tehdään annotaatiot jotka määrittelevät Mojollemme goal:in sekä sen, että goalin suoritus ei vaadi projektia:

```
//...
/**
 * Määritellään mojon goaliksi lahetys:
 *
 * @goal lahetys
 * @requiresProject false
 * 
 */
public class ViestiMojo //...
```

Mene plugin projektisi juureen ja aja:
```
$ mvn install
```

Plugin on nyt valmiina suoritettavaksi!

Voit nyt suorittaa pluginisi seuraavalla komennolla:
```
$ mvn GROUPID:ARTIFACTID:VERSIO:lahetys
```
Voimme suorittaa pluginin missä tahansa hakemistossa, myös sellaisissa joissa ei ole pom.xml-tiedostoa, koska määrittelimme, että lahetys goal ei tarvitse projektia toimiakseen.

Miksi plugin toimii nyt yhtäkkiä koneesi jokaisessa hakemistossa? Kun asennat pluginin komennolla _mvn install_ tallettuu pluginista generoitu jar-tiedosto koneesi hakemistossa _.m2_-sijaitsevaan lokaaliin maven-repositorioon. Kun suoritat pluginin, maven etsii pluginin koodia ensisijaisesti lokaalista repositoriosta.

## 2 Pluginin parametrit

Useat Maven pluginit vaativat käyttäjältä parametreja. Voimme määritellä annotaatioden avulla, että pluginimme goal _laheta_ ottaa parametrin nimeltään _viesti_, jonka oletusarvo on "Hello Mojo!". Huomaa että parametrillä on sama nimi kuin aiemmin määrittelemällämme attribuutilla.

```
public class ViestiMojo // 
  /**
  * Olio, joka tulostetaan logiin.
  *
  * @parameter 
  *      expression="${lahetys.viesti}" 
  *      default-value="I'm the default Hello maven"    
  */
  //...
}
```

Voit suorittaa parametrin ottavan maven goalin monella eri tavalla.

Parametrin arvo komentoriviltä määritellään seuraavasti:
```
$ mvn GROUPID:ARTIFACTID:1.0-SNAPSHOT:lahetys -Dlahetys.viesti="Hello Maven!"
```

Jos olet liittänyt pluginisi johonkin projektiisi voit muokata parametrin arvoa esimerkiksi seuraavilla tavoilla:

```
<project>
    ...
        <properties>
                <lahetys.viesti>Hello Maven</lahetys.viesti>
        </properties>
</project>
```

...tai määrittelemällä suoraan pluginin konfiguraation kautta:
```
<project>
    ...
        <build>
            <plugins>
                <plugin>
                    <groupId>GROUPID</groupId>
                    <artifactId>PLUGINISI_NIMI-maven-plugin</artifactId>
                    <version>1.0-SNAPSHOT</version>
                    <configuration>
                        <viesti>Hello Maven!</viesti>
                     </configuration>
                </plugin>
            </plugins>
        </build>
    ...
</project>
```

Selvitä kuinka voit lyhentää komennon muotoon: ```$ mvn PLUGININ_NIMI:lahetys``` 
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-plugin-prefix

Eli jos pluginisi artifactId on viesti-maven-plugin tulisi pluginin toimia komennolla:
```
$ mvn viesti:lahetys -Dlahetys.viesti="Hello Maven!"
```

*Laajenna* pluginiasi nyt siten, että sille voi antaa _kaksi_ parametria, joilla molemmilla on default-arvo. Laajennuksen jälkeen pluginisi tulisi toimia seuraavasti (epäoleellinen poistettu tulostuksesta):

```
mluukkai@melkki:~$ mvn viesti:lahetys
[INFO] Hello maven
mluukkai@melkki:~$ mvn viesti:lahetys -Dlahetys.tervehdys="Hei"
[INFO] Hei maven
mluukkai@melkki:~$ mvn viesti:lahetys -Dlahetys.tervehdys="Auf wiedersehen" -Dlahetys.viesti="plugin"
[INFO] Auf wiedersehen plugin
```

## 3 Omaplugin 1

## 4 Omaplugin 2

## 5 Hello gradle

## 6 "advanced" gradle