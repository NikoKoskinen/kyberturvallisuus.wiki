# Käytettävyyden ylläpito

## Varmuuskopiot
varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan; nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopioit tehdään, kuinka kauan varmistaminen kestää
-> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentaalivarmistus (differental backup): edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, mutta ei merkitä varmistetuksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi

Palauttaminen:
** Differentaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten  viimeinen differentaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää sillon kun varmistus ollaan ottamassa.

** Inkrementaalivarmistukssa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta myös palautusaika yleensä pidempi kuin viimeisen differentaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levy-alijärjestemillä -> [RAID](https://en.wikipedia.org/wiki/Standard_RAID_levels) (redundant Array of Inexpensive Disks),
esim peilaus (mirroring) tai kahdennus (duplexing)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallennetaan useampaan eri palvelimen muodostelmaan ryväkseen eli klusteriin. TIedoit voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen josta tiedot kopioidaan muihin palvelimiin (replikointi, replication)

3. Tapahtumakäsittelyä (Transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset(CUD,Create,Update,Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon ( transaction log) joka sijoitetaan erilliselle fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

** Palauttamista pitää säännöllisesti testata testiympäristössä **, varmistusmedian sisältö pitää myös verrata alkuperäseen mediaan -> verify