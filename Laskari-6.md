
## mikropalveluarkkitehtuuri (voi tulla myös vkolle 6)

Tehtävät 1-10 REST-api ja Mikropalveluarkitehtuuri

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
