
## Tehtävät 1-10 REST-api ja mikropalveluarkitehtuuri

Yksi viime aikoijen hypetermeistä ohjelmistokehityksessä on ollut _microservices_ eli suomeksi mikropalvelut. Wikipedian [määritelmä](https://en.wikipedia.org/wiki/Microservices):
> In computing, microservices is a software architecture style in which complex applications are composed of small, independent processes communicating with each other using language-agnostic APIs. These services are small, highly decoupled and focus on doing a small task, facilitating a modular approach to system-building.

Jos haluat tietää lisää mikropalveluista, lue [http://martinfowler.com/articles/microservices.html](http://martinfowler.com/articles/microservices.html) 

Teemme tässä tehtävässä ohjelman tai ohjelmiston, joka koostuu muutamasta pieneen asiaan keskittyvästä palvelusta, eli mikropalvelusta sekä näiden kanssa kommunikoivasta asiakasohjelmasta. Palvelut pyörivät webissä ja koomunikointi niiden kanssa tapahtuu HTTP-protokollaa käyttäen, seuraten RESTful-periaatteita. Palvelumme ovat siis REST-apeja.

Emme mene nyt sen tarkemmin siihen mitä kaikkea termi REST pitää sisällään (googlaa jos kiinnostaa), tarkastelemme ainoastaan yhtä tapaa tehdä HTTP REST-apeja. Apimme toimivat seuraavien periaatteiden mukaan
* tieto siirretään [json-muodossa](https://fi.wikipedia.org/wiki/JSON)
* jos apikutsu ei muuta palvelun tilaa, se tehdään HTTP:n pyyntötyypillä GET
* jos apikutsu muuttaa palvelun tilaa, esim. luo palveluun uuden resurssin, tehdään se HTTP:n pyyntötyypillä POST

Hieman yksinkertaistaen, kun mennään normaalisti katsomaan web-sivun sisältöä, tehdään GET-pyyntö johonkin urliin. Esim HTTP GET osoitteeseen https://ohtustats-s2015.herokuapp.com/submissions/public.json näyttää kurssin tehtävien palautukset json-muodossa. Selaimen linkkien klikkaus aiheuttaa GET-pyynnön. Myös POST-pyyntö kohdistuu tiettyyn url:iin. Pyynnön mukana lähtee viesti eli _body_, joka voi sisältää jollakin tavoin enkoodattua tietoa. Selain lähettää websivuilla olevien formien tiedot HTTP POST:illa. Lisää HTTP:n pyyntötyypeistä esim. osoitteessa [http://www.w3schools.com/tags/ref_httpmethods.asp](http://www.w3schools.com/tags/ref_httpmethods.asp)

### osa 1

* TEHTÄVÄ 1: tee sovellus ApiClient, joka
  * luo uuden käyttäjän 
  * hakee listan kaikista käyttäjistä

*huom* 
* lisää url josta näkee prosessi-id:n etc
* run.sh

* jotain selitystä mistä kyse + lue joku selitus
* kloonaa repo, jossa sovelluksen ensimmäinen palvelu Personel
  * periaatteita, mm http get ja post, token-autentikointi, mongo
* TEHTÄVÄ 1: tee sovellus ApiClient, joka
  * luo uuden käyttäjän 
  * hakee listan kaikista käyttäjistä
* TEHTÄVÄ 2: tee josn-apin tarjoava Warehouse-palvelu, joka autentikoi käyttäjät Personel-palvelun avulla
  * tuotteiden lista avoin kaikille, lisäys autentikoitu operaatio
  * tokenin validius kysytään aina
* TEHTÄVÄ 3: optimoi siten että palvelut voivat validoida tokenin itse
* TEHTÄVÄ 4: palvelu x