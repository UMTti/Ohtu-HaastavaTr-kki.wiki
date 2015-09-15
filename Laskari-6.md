
## Tehtävät 1-10 REST-api ja mikropalveluarkitehtuuri

> In computing, microservices is a software architecture style in which complex applications are composed of small, independent processes communicating with each other using language-agnostic APIs.[1] These services are small, highly decoupled and focus on doing a small task,[2] facilitating a modular approach to system-building.[3]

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