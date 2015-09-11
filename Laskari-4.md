Laskari 4 

##1 Gradle

[Gradle](https://gradle.org/) on mavenille vaihtoehtoinen buildiautomaatiosysteemi. Muutetaan [Päivän Uutiset](https://github.com/hy-ohtu/PaivanUutiset) -rajapinnan repo käyttämään Gradlea. Käytä apuna Gradlen [Java-ohjetta](https://docs.gradle.org/current/userguide/tutorial_java_projects.html) . Tähän vielä jotai 

##2 Gradle 

Muutetaan Uutislukija käyttämään Gradlea jotenkin 

##3-10 (8 pistettä) Webissä toimiva uutislukija ja Continuous deployment pipeline

Tehtävänä on toteuttaa [Spark-sovelluskehysen](http://sparkjava.com/) avulla [uutislukijasta](https://github.com/hy-ohtu/UutisLukija) webissä toimiva versio. Ohjelma voi näyttää esimerkiksi seuraavalta https://spark-testi.herokuapp.com/

Ei haittaa vaikka et olisi tehnyt elämäsi aikana vielä yhtään web-sovellusta, Spark on hyvin yksinkertainen ja itse ohjelma ei vaadi kovin montaa riviä koodia.

Ohjelmoinnin sijaan pääpaino tehtävässä on konfiguroinnilla. Tehtävässä tulee toteuttaa _continuous deployment pipeline_, jonka avulla jokainen testit läpäisevä githubiin pushattu versio deployataan automaattisesti [herokuun](https://www.heroku.com/)

Automatisoidun testauksen tulee olla kattavaa, rivikattavuudeltaan mielellään vähintään 90%. Pelkkä automatisoitu yksikkötestaaminen ei riitä, ohjelmaa tulee testata myös selaimen tasolla. Ohjelman testiraportin pitää olla nähtävissä Coverallsissa. Travis- ja Coveralls-badget tulee olla näkyvillä projektin repositorion readmessa. Readmesta tulee myös löytyä linkki ohjelman herokuun deployattuun versioon.

Palauta tehtävä laittamalla palautelomakkeen kommenttiosaan linkki ohjelman repositoiroon. 