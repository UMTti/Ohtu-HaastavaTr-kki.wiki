## Miten viikon 1 tehtävät palautetaan?

GitHubin, Jenkinsin ja lopussa olevan "palautuslomakkeen" avulla! Eli teet kaiken mitä alla sanotaan, se riittää, kenellekään ei tarvitse näyttää mitään.

Tämän viikon tehtävät ovat lähes luennoista riippumattomia, luentomateriaalista ei tehtäviin ole apua, kaikki tarvittava materiaali on linkitettetty tehtävien yhteyteen

## Oletetut esitiedot git-tehtäviin
* Repositorion lisääminen gitiin
* Tiedostojen lisääminen staging -alueelle, committaus, pushaus, pullaus
* Monen kloonin käsittely (ei kuitenkaan vielä konfliktien mergeys)
* .gitignore -tiedoston toiminta ja sen käyttö
* Branchien perusteet 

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

branch githubiin:

* lisää tehtävien palauttamiseen käyttämäsi GitHub-reposition paikalliseen kopioon branchit haara1 ja haara2
* mene branchiin haara1, lisää sinne tiedosto haara1.txt ja committaa
* mene branchiin haara2, lisää sinne tiedosto haara2.txt ja committaa
* pushaa uudet branchit GitHubiin
* tarkastele GitHub-repositoria selaimella, varmista että branchit syntyvät ja niillä on haluttu sisältö

kloonaa GitHub-repositoriosta koneellesi toinen kopio

* kuten huomaat, eivät branchit tule kloonattuun kopioon
* tee paikalliseen kopioon branch joka "träkkää" GitHub:issa olevan projektisi branchia haara1 (ks. * http://git-scm.com/book/en/Git-Branching-Remote-Branches kohta Tracking Branches)
* lisää "träkkäävään" branchiin joku tiedosto, committaa ja pushaa branchi GitHubiin
* tarkastele GitHub-repositoria selaimella, varmista että branchi päivittyy

mene GitHub-repon alkuperäiseen paikalliseen kopioon

* mene branchiin haara1 ja pullaa muutokset GitHub:in vastaavasta branchista
huom: koska kyseessä ei ole "träkkäävä" branchi, joudut pullaamaan komennolla git pull origin haara1
* mene branchiin haara2, lisää sitten tiedosto, committaa ja pushaa branchi GitHubiin
* huom: koska kyseessä ei ole "träkkäävä" branchi, ei git push riitä vaan joudut määrittelemään branchin jonne push kohdistuu eli antamaan komennon git push origin haara2

mene jälleen toiseen kopioon

* suorita komento git remote show origin
* komento kertoo 'origin':issa eli githubissa olevien branchien ja paikallisten branchien suhteen
* tee sinne GitHub:issa olevan projektisi branchia haara2 träkkäävä branch
* suorita jälleen git remote show origin, mitä muutoksia huomaat?
* tee branchiin muutoksia ja pushaa ne githubiin
huom: koska kyseessä träkkäävä branch, riittää git push
* tarkastele GitHub-repositoria selaimella, varmista että branchi päivittyy

##4 epäajantasaisen kopion pushaaminen

Demonstroidaan usein esiintyvää tilannetta, jossa epäajantasaisen repositorion pushaaminen githubissa olevaan etärepositorioon epäonnistuu.

* mene alkuperäiseen repositorion alkuperäisen kopion __master__ haaraan, tee joku muutos, commitoi ja pushaa se githubiin
* mene toisen kopion __master__-haaraan ja  tee sinne joku muutos 
* commitoi ja pushaa muutos githubiin
* kaikki ei kuitenkaan mene hyvin, seurauksena on seuraavantyylinen virheilmoitus:

<pre>
mbp-18:ohtu-viikko1-2015 mluukkai$ git push
To git@github.com:mluukkai/ohtu-viikko1-2015.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:mluukkai/ohtu-viikko1-2015.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first merge the remote changes (e.g.,
hint: 'git pull') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
mbp-18:ohtu-viikko1-2015 mluukkai$ 
</pre>

Virheen syynä on se, että githubissa oleva __master__-haara oli edellä paikallisen repositorion __master__-haaraa. Mieti ja etsi tietoa miten korjaisit asian, ja korjaa se. 


##5 Maven

##6

##7

##8

##10

##11