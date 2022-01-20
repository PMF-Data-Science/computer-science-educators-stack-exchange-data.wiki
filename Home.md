# Osnovna razlika WEB API-a i WEB APP-a (scrapper)

web API - za pružanje podataka (WEB API nudi podatke)

scrapper - za dohvaćanje informacija (na frontendu se nalaze informacije)



# Usporedba WEB API i scraper

**WEB API**                                                                  

Autentifikacija - 
 
dokumentacija - 

vrijeme +

LIMIT -


**WEB APP**

dokumentacija - 

učenje +/-

vrijeme + --> pretpostavka da znamo napraviti WEB APP

ovisi o našoj percepciji jer, npr., neku informaciju na frontendu možemo zanemariti ako ju ne vidimo 



WEB API consumer je robusniji od WEB APP-a (spyder).

WEB API bi nam trebao omogućuti CRUD operacije nad resursima. --> Svaki API nudi čitanje (READ) jednog ili više resursa s neke domene.

WEB SERVER vraća podatke formatirane u HTML-u što znači da na jednoj web stranici (jedan HTML dokument) moraju 
biti svi podatci, WEB APP (spyder) mora poslati GET HTTP zahtjev za navedeni HTML dokument.

WEB API je skalabilniji od WEB APP-a. --> kod WEB API-a, šaljemo samo jedan zahtjev ako WEB API ima metodu za dohvaćanje svih, npr., odgovora s neke web stranice --> Kao podatkovni znanstvenici, želimo ogromnu količinu podataka dobiti jednim requestom ili jednim queryem

Radije konzumiramo JSON iz body responsea HTTP odogvora na HTTP zahtjev prema WEB API-u nego UI jer nam određena informacija može promaknuti iz UI-a.



# Broj zahtjeva

WEB API je skalabilniji u smislu broja podataka/zahtjevu od WEB APP-a (kod WEB APP-a možemo informacija/zahtjevu pretvoriti podataka/zahtjevu ovisno o tome koliko informacija se nalazi u HTML dokumentu) --> Želimo odstraniti sve što je s frontenda npr. buttone i kontejnere (div i span) 



Ako želimo informaciju, spojit ćemo se na WEB APP jer frontend servira informacije (nema smisla da servira podatke krajnjem korisniku).

Izvučeni metapodatci koji služe za user experience nas ne zanimaju

Način na koji ćemo podatke koristiti kod WEB API consumera određuje informacije --> logičko povezivanje podataka (relacije između entiteta).



# Konačna odluka (korištenje WEB API-a ili WEB APP-a)

Biramo WEB API zbog toga što servira podatke i sekundarno zbog robustnosti i skalabilnosti (broj podataka/zahtjevu). Robustnost možemo objasniti na način da nismo ovisni o HTML dokumentu i podatcima koji se mogu izvaditi iz HTML-a. Npr. ako dođe do promjene nekog podatka i ako se ta promjena nije odrazila u frontendu (recimo da se neki podatci u HTML-u ručno upisuju iz baze podataka, a ne izvlačenjem iz baze podataka preko, npr., PHP skripte), sigurno ćemo tu promjenu opaziti ako konzumiramo WEB API jer WEB API podatke izvlači iz baze podataka. Sumirano, odgovornost o ispravnosti podataka je prebačena na stranu koja održava WEB API jer WEB API servira podatke direktno iz baze podataka. Drugo, nismo ovisni o rasporedu HTML dokumenta (raspored tagova) jer jednom napisan parser za HTML nije upotrebljiv ako se izmijeni HTML. S druge strane, WEB API podatke servira formatirane u JSON-u ili XML-u koje je lakše parsirati.



# Odluka za programski jezik

Koristimo Python programski jezik. Nadalje, koristi se virtualenv Python programski modul koji simulira development okolinu.



# Odabrati jedno od sljedećeg:

1 tablica 1 klasa

1 csv datoteka 1 klasa

1 JSON 1 klasa --> REST WEB API vraća JSON u bodyu HTTP odgovora (npr. 1 klasa 1 JSON dokument), različit format JSON-a za različite entitete



# ORM

ORM - frameworci koji omogućuju da s bazom podataka radimo na objektno-orijentirani način

ORM --> u Python programskom jeziku napišemo QUERY koji se šalje DMBS-u --> Ne želimo da se query u Pythonu dugo interpretira da bi dobili SQL 
query, zbog toga imamo sintaksu za SQL querye u Pythonu

Klasa je dobra kod mapiranja, kada prilikom učitavanja podataka žeimo održati odnose jedan na jedan, jedan na više itd. --> S klasama najlakše mapirao oblik podataka iz tablice u tip podataka u programskom jeziku. --> Npr. iz pandas DataFramea se ne vidi kako se podatci iz baze podataka mapiraju na razini struktura i tipova podataka programskog jezika

Elementi koji se ponavljaju se mogu izdvojiti u nadklasu te imamo nadklasu kao kontejner podataka koji se ponavaljaju --> učahurivanje podataka po unaprijed definiranim pravilima --> Roditeljska klasa možemo imati atribute npr. number of votes (DRY-ali smo podatke), možemo sve izračune koje radimo nad number of votes staviti u Votable klasu, ne moramo istu funkcionalnost implementirati na više mjesta (DRY-anje)

Mapirani su nativni podataka iz klasa u ORM-u u nativne tipove podataka koje podržava baza podataka

 

# Usporedba relacijskih i nerelacijskih baza podataka

**Nerelacijske baze podataka**

Nerelacijske baze podataka daju manje sigurnosti. --> Na razini klase kada instanciramo objekt moramo raditi validaciju jer kod ORM-a u nerelacijsku bazu podataka se stavljaju nepouzdani podatci (DMBS ne provjerava vrijednosti podataka jer npr. možemo imati entiet s varijabilnim brojem atributa, neke vrijednosti mogu biti NULL), odnosno, argumente konstruktora inicijaliziramo na defaultne vrijednosti.

Služe za spremanje velike količine podataka u bazu podataka. --> podatci se ne moraju oblikovati u entitete, odnosno ne moraju se parsirati sirovi podatci (na razini programskog jezika, koristimo programski jezik s konektorom na bazu podataka), cijeli dokument (npr. JSON dokument) se spremi u bazu podataka, JSON je serijalizacija objekta u bazi podataka

Nećemo npr. answer i comment staviti u jednu klasu jer ne znamo kako će answer i comment skalirati nezavisno jedan od drugoga --> rješenje --> nerelacijske baze podataka, entitet s varijabilnim brojem atributa, razbijanje jednog entiteta na 2 entiteta

NoSQL baze podataka su skalabilnije s obzirom na povećanje broja značajki --> ako API za određene tablice u relacijskoj bazi podataka pocne vracati nove podatke (nove značajke) npr. za tablicu questions, mora se promijeniti cijela tablica i svi retci u tablici (mijenja se schema baze podataka) --> kod NoSQL baze podataka možemo imati varijabilni broj stupaca (značajki) --> na taj način možemo diferencirati stare i nove podatke



**Relacijske baze podataka**

Služe za smanjivanje redundancije podataka

Ne možemo reći da svi podatci iz nekog skupa imaju relaciju prema svim podacima iz drugog skupa --> ne možemo sve podatke modelirati preko entiteta i relacija

Kardinalnost relacije je važna za validaciju podataka, DMBS radi validaciju podataka prilikom unosa podataka u bazu podataka, ORM ne mora raditi validaciju podataka prilikom unosa podataka u bazu podataka --> prebacujemo odgovornost validacije podataka s ORM-a kojeg sami implementirmo (ORM je framework, ima defaultne module za npr. validaciju podataka, ako ti moduli ne pokrivaju naše zahtjeve u framework uključimo naš kod) na DBMS, poželjno jer ORM sami pišemo i error-prone je jer lako možemo napraviti logičku grešku, manje je testiran od DBMS-a, stoga je DMBS pouzdaniji



# Konačna odluka (odabir relacijske ili nerelacijske baze podataka)

Smanjivanje redundancije podataka nam nije važno jer možemo pretpostaviti da na raspolaganju imamo veliku količinu memorije besplatno ili po niskoj cijeni --> glavni cilj realcijkih baza podataka nam nije važan

Validacija --> ispravnost podataka nam je najvažnija

ORM za NoSQL baze podataka --> validacija podataka, povećamo sigurnost u kvalitetu podataka

Brzina nije najvažnija zbog GIGO (Garbage In Garbage Out) principa, odnosno nema smisla ubrzavati proces spremanja i dohvaćanja podataka, ako su ti podatci neispravni brzina neće kompenzirati njihovu lošu kvalitetu, ako koristimo podatke za treniranje algoritama strojnog učenja dobit ćemo loše modele jer su modeli dobri koliko su dobri podatci.

Iz navedenog bi bilo logično odabrati relacijske baze podataka --> Ne želimo dihotomiju --> ne želimo ni relacijske ni nerelacijske baze podataka, zbog toga imamo hibridne baze podataka 

Ako se poveća veličina i oblik podataka prilikom obrade podataka, nerelacijskim dijelom baze podataka riješimo navedeni problem (npr. entiteti s varijabilnim brojem atributa), problem validacije podataka obavlja DBMS



# Treba li nam baza podataka za spremanje podataka izvučenih s CSE API-ja?

Baza podataka nam treba ako ćemo iz atributa entiteta stvarati izvedene podatke --> ako s API-ja ne možemo izvući sve agregacijske podatke ili izvedene podatke koji nam trebaju, treba nam baza podataka jer kod datotečnog spremanja podataka ovisimo o formatu datoteke i rasporedu polja u datoteci --> ovisimo o formatu datoteke i o rasporedu polja u datoteci prilikom unošenja podataka u bazu podataka preko ORM-a --> ako koristimo ORM za spremanje podataka u bazu podataka samo ovisimo o formatu datoteke i rasporedu polja u datoteci kada podatke parsiramo iz datoteke i spremamo u objekte klase --> ovisimo o navedenome kada parsiramo datoteku i npr. kreiramo DataFrame --> uvijek ovisimo o formatu datoteke i rasporedu polja u datoteci kada parsiramo sadržaj datoteke --> parser ovisi o datoteci --> novi podatci bi se trebali direktno unositi u bazu podataka preko querya, a ne preko datoteka i parsiranja datoteka --> kada koristimo datoteku ili DataFrame, uvijek trebamo parsirati novu datoteku s novim podatcima kada unosimo nove podatke --> trebamo i kod ORM-a kada unosimo podatke u bazu podataka, treba isparsirati datoteku, ne možemo direktno podatke unositi iz datoteke u bazu podataka (trebaju se i validirati, ORM radi validaciju) --> DBMS podržava CRUD operacije nad podatcima --> soft brisanje podataka iz baze podataka, datoteku možemo slučajno prebrisati ili izbrisati, teže se izbriše baza podataka

Dakle, koristit ćemo bazu podataka zbog gore navedenih razloga


