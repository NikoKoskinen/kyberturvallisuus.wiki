# Tietoturvan määritelmä

Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys(Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaaa, että näiden lisäksi on huolehdittava myös:
4. Pääsyn valvonnasta (Access control)
5. Kiistämättömyydestä (Non repudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä.
-> Käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään leitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä.
-> Lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (Authentication)

# Riskienhallinta
Tietoturvallisuuden ylläpito on osa riskienhallintaa. Sihhen kuuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi
(mitä vaikuttaa, jos vahinko tapahtuu) Sekä miten riskeihin reagoidaan. (counter measures)

## Riski kartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit, potentiaaliset riskit ja tulevaisuus eli uhkakuvat.

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanoimainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski    -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä / konkurssi

Luokitus voi olla moniportainen tai yksinkertaistetu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todenäköisesti realisoituu esim:
1. Äärimmäisen harvoin 1 pistettä
2. Noin 5 vuoden sisällä 2 piste
3. 1-2 vuoden välein 3 pistettä
4. Useammin kuin vuosittain 4 pistettä

![Uhkakaavio drawio](https://user-images.githubusercontent.com/111054049/187872523-ae8e4a20-f63a-407c-b4b4-918dad156ed2.png)

Organisaation ylinjohto määrittää hyväksyttävän riskin rajat, eli kuinka yleinen tai vaikutuksiltään suuri riski voidaan hyväksyä.

## Riskeihin varautuminen
Riskeihin voi ( ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla
* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimäisen harvinainen.
* Pienennetään riskiä, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# Raseko:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä polveen sijoitettuja tietojärjestelmiä. Raseko:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.

![Rasekon tietojärjestelmät](https://user-images.githubusercontent.com/111054049/187894821-76c26d75-fe72-45c5-a2a8-7b9e6ba5dff0.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä:
* Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?
* Mihin tietoturvallisuuden osa-alueeseen tai alueisiin se vaikuttaisi?

Kartoituksen apuvälineenä käytetään mind map, jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin