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

1 JSON 1 klasa --> REST WEB API vraća JSON u bodyu HTTP odgovora (npr. 1 klasa 1 JSON dokument)

# Usporedba relacijskih i nerelacijskih baza podataka



**Nerelacijske baze podataka**

Nerelacijske baze podataka daju manje sigurnosti.

Služe za spremanje velike količine podataka u bazu podataka. --> podatci se ne moraju oblikovati u entitete, odnosno ne moraju se parsirati sirovi podatci (na razini programskog jezika, koristimo programski jezik s konektorom na bazu podataka), cijeli dokument (npr. JSON dokument) se spremi u bazu podataka

