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



WEB API consumer je robusniji od WEB APP-a (spyder).

WEB API bi nam trebao omogućuti CRUD operacije nad resursima. --> Svaki API nudi čitanje (READ) jednog ili više resursa s neke domene.

WEB SERVER vraća podatke formatirane u HTML-u što znači da na jednoj web stranici (jedan HTML dokument) moraju 
biti svi podatci, WEB APP (spyder) mora poslati GET HTTP zahtjev za navedeni HTML dokument.

WEB API je skalabilniji od WEB APP-a. --> kod WEB API-a, šaljemo samo jedan zahtjev ako WEB API ima metodu za dohvaćanje svih, npr., odgovora s neke web stranice.



# Broj zahtjeva

WEB API je skalabilniji u smislu broja podataka/zahtjevu od WEB APP-a (kod WEB APP-a možemo informacija/zahtjevu pretvoriti podataka/zahtjevu ovisno o tome koliko informacija se nalazi u HTML dokumentu) --> Želimo odstraniti sve što je s frontenda npr. buttone i kontejnere (div i span) 



Ako želimo informaciju, spojit ćemo se na WEB APP jer frontend servira informacije (nema smisla da servira podatke krajnjem korisniku).

Način na koji ćemo podatke koristiti kod WEB API consumera određuje informacije --> logičko povezivanje podataka (relacije između entiteta).



# Konačna odluka

Biramo WEB API zbog toga što servira podatke i sekundarno zbog robustnosti i skalabilnosti (broj podataka/zahtjevu). Robustnost možemo objasniti na način da nismo ovisni o HTML dokumentu i podatcima koji se mogu izvaditi iz HTML-a. Npr. ako dođe do promjene nekog podatka i ako se ta promjena nije odrazila u frontendu (recimo da se neki podatci u HTML-u ručno upisuju iz baze podataka, a ne izvlačenjem iz baze podataka preko, npr., PHP skripte), sigurno ćemo tu promjenu opaziti ako konzumiramo WEB API jer WEB API podatke izvlači iz baze podataka. Sumirano, odgovornost o ispravnosti podataka je prebačena na stranu koja održava WEB API jer WEB API servira podatke direktno iz baze podataka. Drugo, nismo ovisni o rasporedu HTML dokumenta (raspored tagova) jer jednom napisan parser za HTML nije upotrebljiv ako se izmijeni HTML. S druge strane, WEB API podatke servira formatirane u JSON-u ili XML-u koje je lakše parsirati.
