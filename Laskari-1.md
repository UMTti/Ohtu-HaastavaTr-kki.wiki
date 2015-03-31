## Oletetut esitiedot git-tehtäviin
* Repositorion lisääminen gitiin
* Tiedostojen lisääminen staging -alueelle, committaus, pushaus, pullaus
* Monen kloonin käsittely (ei kuitenkaan vielä konfliktien mergeys)
* .gitignore -tiedoston toiminta ja sen käyttö
* Branchien perusteet, itsenäinen opiskelu jos ei ole 

##1 Gitin perusteet ja .gitignore kertaus
* Luo account githubiin, jos sinulla ei jo ole. Hae akateemista tunnusta https://github.com/edu , tämän viikon repositorion täytyy kuitenkin olla julkinen. 

* Luo paikalliselle koneellesi SSH -avain ja lisää se githubiin. SSH -avaimen luomisesta lisää täällä: http://www.cs.helsinki.fi/group/kuje/compfac/ssh_avain.html . 

* Konfiguroi nimesi ja emailisi gitiin, jos et ole jo sitä tehnyt. 

* Luo repositorio nimeltä ohtu-viikko1, ja kloonaa se koneellesi. 

* Tee .gitignore-tiedosto, jossa määrittelet että repositorion juurihakemistossa olevat tiedostot joiden pääte on xxx ja hakemisto jonka nimi on target ignoroidaan. Tee repositorioosi xxx -päätteinen tiedosto sekä target -hakemisto joka sisältää jotain. Varmista että gitignore toimii. 

##2 Konflikti brancheissa 
Jos et tiedä mitä branchit ovat, lue ja opettele niiden perusteet esimerkiksi täältä https://we.riseup.net/debian/git-development-howto . 

tee paikalliseen git-repoon seuraavat

* lisää master-branchiin tiedosto tarkea.txt, kirjota sinne muutama rivi tekstiä ja committaa
* tee uusi branchi toka, editoi tiedoston tarkea.txt loppua ja committaa
* mene takaisin master-branchiin, editoi tiedoston tarkea.txt alkua ja committaa
* mergeä branchin toka sisältö masteriin
* katso tiedoston tarkea.txt-sisältöä, sen pitäisi sisältää nyt molemmissa brancheissa tehdyt muutokset
* huom: jo tässä vaiheessa saattaa syntyä konflikti jos olet vahingossa muuttanut merkkejä väärästä kohtaa tiedostoa! Toimi tällöin ao. ohjeen mukaan.
* lisää jotain tiedoston loppuun ja committaa
* siirry branchiin toka
* lisää jotain tiedoston tarkea.txt loppuun ja committaa
* mergeä branchin master sisältö branchiin toka
* nyt pitäisi aiheutua konflikti
* ratkaise konflikti:
* editoi tiedoston tarkea.txt sisältö haluamaksesi
ja toimi em. artikkelien ohjeen mukaan eli lisää konfliktoinut tiedosto staging-alueelle ja committoi



##3 Träkkäävät branchit

Sivulla http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches on tietoa remote brancheista. 

##4

##5

##6

##7

##8

##10

##11