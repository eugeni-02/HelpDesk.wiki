# Analiza i specifikacija softverskih zahtjeva za softver Help Desk za Centar za informatičku podršku (CIP)

## 1. Uvod

### 1.1. Svrha
Ovaj SRS (Software Requirements Specification) dokument je formalni dokument koji sadrži specifikaciju softverskih zahtjeva za softver koji služi kao Help Desk Centru za informatičku podršku Fakulteta organizacije i informatike. SRS dokument jedan je od ključnih dokumenata u programskom inženjerstvu jer detaljno opisuje zahtjeve koji trebaju biti sadržani u programskom rješenju te ograničenja koja trebaju biti ispoštovana. Također, ovaj dokument predstavlja formalni ugovor između naručitelja CIP HelpDesk-a i razvojnog tima. Ovaj dokument je prvenstveno namijenjen projekt menadžerima koji će upravljati tokom izrade softvera. Projekt menadžeri su zaduženi za planiranje tijeka razvoja softvera, stoga je izvrsno poznavanje specifikacije softverskih zahtjeva nužno za uspješno provođenje razvoja bilo kojeg softvera. Dizajneri, programeri i testeri su također ciljane skupine ovog dokumenta, jer njihova upućenost u projekt i zahtjeve korisnika omogućava lakšu izradu softverskog rješenja. Struktura ovog dokumenta temelji se na međunarodnom standardu IEEE 830-1998.

### 1.2. Opseg
CIP HelpDesk je sustav koji bi značajno sistematizirao uslugu tehničke podrške na Fakultetu organizacije i informatike. Do sada su se zahtjevi slali putem e-maila ili su se usmeno prijavljivali, što znači da osoba koja je prijavila problem ili podnijela zahtjev za tehničkom podrškom nije u svakom trenutku informirana o statusu svog problema. Uvođenjem ovog programskog rješenja više ne će biti potrebe za mailovima ka CIP-u, već bi se sve rješavalo putem jednog sustava. Primjer upotrebe ovog programskog rješenja bi bilo kada bi jedan djelatnik fakulteta (nastavnik ili ne) uočio neki problem sa računalom ili bilo kojim drugim tehničkim uređajem, taj djelatnik bi na sustavu  podnio zahtjev. Kada status zahtjeva postane zaprimljen djelatnik koji je podnio zahtjev bude obaviješten o primitku njegovog zahtjeva putem e-maila. Nakon što je zahtjev zaprimljen jedan od zaposlenika u CIP-u ga preuzima. U nekim slučajevima zahtjev može preuzeti i grupa djelatnika, ako je to potrebno. Status zahtjeva se tada mijenja iz "zaprimljen" u "u postupku". Nakon preuzimanja zahtjeva djelatnik CIP-a dodjeljuje mu prioritet. Prikaz mogućih stupnjeva prioriteta i načina dodjeljivanja prioriteta vidljiv je u Tablici 1. Zaposlenik koji je preuzeo određeni zahtjev bi tijekom rješavanja problema bilježio napredak na sustavu, kako bi osoba koje je podnijela zahtjev bila ažurirana o statusu svog ticketa. Napredak bi se bilježio putem komentara koji bi sadržavali najnoviji status nekog ticketa. Nakon što je zahtjev riješen njegov status se mijenja iz "u postupku" u zatvoren. O ovoj promjeni statusa se podnositelj zahtjeva obavještava putem e-maila.  U posebnim slučajevima zahtjev može biti odbijen, stoga postoji i mogućnost da status zahtjeva bude "odbijen".  Softver ne će omogućavati ne autoriziranim osobama slanje ticketa, već samo zaposlenicima FOI-ja koji su se registrirali sa svojim LDAP korisničkim podacima. Ovo programsko rješenje je potpuno novo rješenje za problem. Korištenje ovog programskog rješenja u procesu rješavanja tehničkih problema na fakultetu bi značajno olakšalo komunikaciju sa CIP-om, samim time bi se efikasnost rada na fakultetu povećala.

[![Tablica 1](https://user-images.githubusercontent.com/126573672/226637484-12ffd392-0f43-4675-ad00-4a854766f451.PNG)](https://user-images.githubusercontent.com/126573672/226637484-12ffd392-0f43-4675-ad00-4a854766f451.PNG)*Tablica 1*


### 1.3. Definicije, akronimi i skraćenice
**SRS** - skraćenica od Software Requirements Specification. SRS označava specifikacije softverskih zahtjeva.<br>
**Ticket** - zahtjev za otklanjanje problema k CIP-u <br>
**Help Desk** – sustav za slanje zahtjeva za pomoć <br>
**Softversko rješenje** – programsko rješenje koje za cilj ima rješavanje konkretnog problema <br>
**Use Case** – slučaj korištenja nekog proizvoda; mogući način korištenja neke usluge/proizvoda <br>
**LDAP** - ime je za aplikacijski protokol za čitanje i pisanje imenika preko IP mreže. Imenik je u LDAP-u datoteka ili skupina podataka koji su organizirani slično kao telefonski imenik, koji sadrže podatke o korisnicima, datotekama i aplikacijama, kao i njihove sigurnosne postavke. <br>
**CIP** - Centar za informatičku podršku Fakulteta organizacije i informatike<br>
**FOI** - Fakultet organizacije i informatike Sveučilišta u Zagrebu <br>
**GDPR** - uredba je Europske unije kojom se regulira zaštita podataka i privatnost osoba unutar Europske unije, a donosi i propise vezane za iznošenje podataka u treće zemlje. <br>
**Wireframe** - je dijagram ili skup dijagrama koji prikazuju osnovne mogućnosti i funkcije budućeg programskog rješenja <br>

### 1.4. Reference
* Analiza i specifikacija zahtjeva - [LINK](https://elf.foi.hr/pluginfile.php/202802/mod_resource/content/2/02%20Analiza%20i%20specifikacija%20zahtjeva.pdf)
* Korisnički zahtjevi - [LINK](https://elf.foi.hr/pluginfile.php/201855/mod_resource/content/7/Zadatak%20-%20Help%20Desk%20za%20CIP.pdf)
* Strukturiranje specifikacije zahtjeva - [LINK](https://elf.foi.hr/mod/resource/view.php?id=88312)
* “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. - [LINK](https://ieeexplore.ieee.org/document/720574)

### 1.5. Struktura dokumenta
Drugo poglavlje se bavi opisom perspektive i funkcija CIP HelpDeska. U ovom poglavlju još stavljamo CIP HelpDesk u odnos sa okolinom; sa budućim korisnicima, sa drugim softverom i sustavima te sa hardverom. <br>
U trećem poglavlju su definirani i detaljno opisani funkcionalni zahtjevi softverskog rješenja CIP HelpDesk. <br>
U četvrtom poglavlju definiramo i opisujemo nefunkcionalne zahtjeve kako bi dizajneri i programeri imali na umu određene zahtjeve i sigurnosne protokole pri izradi same arhitekture softvera. <br>
U petom poglavlju prikazujemo primjer izgleda samog softverskog rješenja, te način interakcija korisnika i softvera u obliku Wireframe dijagrama. <br>

## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
Softversko rješenje CIP HelpDesk bi predstavljalo novi način prijave problema CIP-u koji bi zamijenio dosadašnji način prijave problema putem mail-a ili usmeno. Korištenjem CIP HelpDeska, korisnici bi mogli lako i brzo prijaviti probleme CIP-u te pratiti napredak njihova rješavanja. To bi bilo samostalno softversko rješenje koje bi se integriralo u aplikaciju FOI Apps kako bi se olakšao pristup njegovim mogućnostima. Integracija CIP HelpDeska u FOI Apps bi omogućila jednostavniji pristup sustavu, što bi moglo povećati stopu korištenja sustava od strane zaposlenika FOI-ja. CIP HelpDesk ne bi bio funkcionalno povezan s drugim FOI aplikacijama, što znači da ne bi izravno dijelio podatke s drugim sustavima. <br>

Jedna od glavnih funkcija CIP HelpDeska bila bi da provjeri je li korisnik zaposlenik FOI-ja. Ova funkcija bi bila implementirana kako bi se osigurala sigurnost sustava i kako bi se spriječilo korištenje sustava od strane neovlaštenih osoba. Sustav će povlačiti i prikazivati osnovne informacije o korisniku iz FOI baze podataka, uključujući ime, prezime i radno mjesto zaposlenika. <br>

CIP HelpDesk ne zahtijeva specifične hardverske ili softverske zahtjeve, što znači da će raditi na svakom poznatom operacijskom sustavu sa bilo kojim hardverom. Ovo bi omogućilo lakšu implementaciju sustava u postojeće IT infrastrukturu FOI-ja, bez potrebe za velikim investicijama u nove sustave, jer to ovaj sustav ne zahtjeva. <br>


### 2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja CIP HelpDesk-a očekuju od softvera sljedeće mogućnosti:
* Mogućnost prijave u sustav pomoću LDAP korisničkog imena i lozinka.

Svaki zaposlenik FOI-ja posjeduje jedinstvene LDAP korisničke podatke, stoga su oni dobar način za autentificiranje korisnika pri pristupanju sustavu. U sustavu bi postojala baza podataka koja bi na temelju LDAP korisničkih podataka povlačila radno mjesto te ime i prezime korisnika.

<br>

* Mogućnost kreiranja novog zahtjeva.

Kreiranje zahtjeva je jedno od osnovnih funkcija koje sustav treba nuditi. Samo autentificirano nastavno i nenastavno osoblje FOI-ja može kreirati nove zahtjeve, dok su djelatnici CIP-a zaduženi za rješavanje tih zahtjeva.

<br>

* Mogućnost pregleda predanih zahtjeva.

Autentificirani korisnik može vidjeti sve svoje prije podnesene zahtjeve te detalje o istim zahtjevima, kao na primjer je li zahtjev u postupku obrade ili je zatvoren. Zaposlenici CIP-a pak imaju uvid u sve predane zahtjeve od svih ostalih korisnika.

<br>

* Mogućnost dodjele prioriteta od strane zaposlenika CIP-a.

Zaposlenik CIP-a nakon preuzimanja zahtjeva mora tom istom zahtjevu odrediti prioritet. Prioritet može biti visok, srednji ili nizak, ovisno o tome kakav je zahtjev.

<br>

* Mogućnost promjene statusa zahtjeva.

Zaposlenik CIP-a nakon preuzimanja zahtjeva može tom zahtjevu promijeniti status. Status može biti zaprimljen, u postupku, zatvoren ili odbijen. O tome da je status zahtjeva zatvoren (to jest riješen) korisnik se obavještava putem mail-a.

<br>

* Mogućnost vođenja komentara.

Tijekom obrade zahtjeva zaposlenik CIP-a može voditi komentare koji su vidljivi podnositelju zahtjeva. Komentari također mogu služiti kao komunikacijski kanal za više djelatnika CIP-a, ako njih više radi na istom zahtjevu.

<br>

* Mogućnost izrade analitike i statistike.

Nakon obrade nekoliko zahtjeva moguće je iz sustava izvući analitiku i statistiku koja bi bila korisna zaposlenicima u CIP-u, jer pomoću nje mogu pronaći probleme u svom način radu, te ih popraviti. Zaposlenici CIP-a su također dužni dostaviti analitiku i statistiku Upravi fakulteta na uvid u radnu efikasnost.

<br>

* Mogućnost izrade izvještaja.

Nakon što se neki zahtjev obradi moguće je na temelju tog zahtjeva izraditi izvještaj. Izvještaj služi zaposlenicima CIP-a kako bi odredili uspješnost obrade nekog zahtjeva.


### 2.3. Karakteristike korisnika
Korisnici ovog softvera bi bili zaposlenici na FOI-ju; profesori, nenastavno osoblje te zaposlenici u CIP-u. Administrator, profesor, asistent, nastavnik, čistačica i domar su konkretne osobe koje bi koristile ovaj softver.
Softversko rješenje bi trebalo biti jednostavno za koristiti svim navedenim korisnicima. Za korištenje ovog softvera potrebno je poznavanje osnova informatičke pismenosti (znanje korištenja preglednika i navigiranja po računalu). Svaka osoba bi za maksimalno 10 minuta imala kreiran zahtjev na CIP HelpDesku.<br>

Administrator bi imao ovlasti administratora, koje bi mu omogućavale pristup svim podacima i funkcijama softvera. Administrator bi trebao poznavati sve mogućnosti ovog softvera, samu programsku logiku, kao i sve moguće „use case-ove“ softvera. Administrator je ujedno i djelatnik CIP-a.<br>

Zaposlenici CIP-a su dužni preuzimati zahtjeve, određivati prioritet zahtjeva, određivati status, rješavati problem te bilježiti statistiku.<br>

Svi ostali navedeni korisnici bi imali ulogu dojavljivača problema; oni bi uočili kvar/nedostatak, te bi taj problem prijavili na sustavu u obliku ticketa. <br>

### 2.4. Ograničenja
Sustav bi bio namijenjen za interno korištenja na FOI-ju, ali i dalje treba poštivati Opće uredbe o zaštiti podataka (GDPR). GDPR je europska regulativa koja se odnosi na zaštitu osobnih podataka. Sustav koji se pridržava GDPR-a osigurava da se svi osobni podaci koje prikuplja, obrađuje i pohranjuje, obrađuju u skladu s odredbama GDPR-a. To znači da sustav treba imati jasno definirane procedure i politike koje se odnose na obradu i upravljanje osobnim podacima, kao i tehničke i organizacijske mjere koje osiguravaju sigurnost osobnih podataka. Također, sustav treba omogućiti pojedincima čiji su osobni podaci pohranjeni u sustavu, da imaju pravo pristupa svojim podacima, kao i pravo na brisanje tih podataka. <br>
U sustavu CIP HelpDesk osobe koje prijavljuju novi zahtjev mogu vidjeti jedino svoje zahtjeve, nikako ne smiju vidjeti zahtjeve od drugih osoba. Dok zaposlenik CIP-a može vidjeti zahtjeve od svih osoba koje su podnijele zahtjev na sustavu.

### 2.5. Pretpostavke i ovisnost
Sustav je ovisan o FOI bazi zaposlenika i internetskoj vezi. FOI baza zaposlenika je osnovni izvor podataka koji se koriste u sustavu kako bi se korisnik autentificirao, a aktivna internetska veza omogućuje prijenos tih podataka i njihovu obradu. <br>

Ako dođe do prekida rada bilo koje od ovih komponenti, to bi značilo prekid rada samog sustava. Na primjer, ako se FOI baza zaposlenika sruši ili dođe do fatalne greške, sustav više neće biti u mogućnosti dobiti potrebne podatke za autentifikaciju zaposlenika, što će rezultirati prekidom rada. Slično tome, ako dođe do prekida aktivne internetske veze, sustav neće moći dobiti i obraditi podatke u stvarnom vremenu, što će također dovesti do prekida rada. <br>

Stoga je vrlo važno održavati stabilnu i pouzdanu FOI bazu zaposlenika i aktivnu internetsku vezu kako bi se osigurala kontinuirana funkcionalnost sustava. Ako dođe do prekida rada, važno je što prije identificirati uzrok problema i riješiti ga kako bi se omogućio nastavak rada sustava. <br>

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Specifični funkcionalni zahtjevi

### FZ-1

|Identifikator|FZ-1|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti pristup samo autentificiranim korisnicima.|
|**Obrazloženje**|CIP HelpDesk je sustav kojemu mogu pristupiti isključivo zaposlenici FOI-ja. Pod zaposlenike FOI-ja ubrajamo i nastavno i nenastavno osoblje, stoga svaki zaposlenik mora imati svoje jedinstveno LDAP korisničko ime i lozinku. Nakon pristupanja programskom sustavu korisnik je dužan unijeti svoje LDAP korisničko ime i lozinku, kako bi ga sustav autentificirao. Uspješnim autentificiranjem korisnik može nesmetano pristupiti svim mogućnostima sustava. Ako je osoba koja se autentificirala djelatnik CIP-a on može vidjeti zahtjeve od svih osoba koje su poslale zahtjev, dok bilo koji drugi djelatnik nakon uspješne autentifikacije vidi jedino svoje zahtjeve. Neuspješnim autentificiranjem korisnika sustav šalje poruku da autentifikacija nije uspjela, te se korisniku ne dopušta daljnji rad sa sustavom.|
|**Način provjere**|Upis ispravnih korisničkih podataka rezultira uspješnom autentifikacijom korisnika i omogućava daljnji neometani pristup sustavu. U slučaju unosa neispravnih korisničkih podataka sustav treba zabraniti daljnji rad korisnika u sustavu.|
|**Prioritet**|1|
|**Izvor**|Nastavnici na kolegiju|

[![FZ-1](https://user-images.githubusercontent.com/126573672/226181147-78d07aba-704f-49f9-90f1-c25f081d2982.JPG)](https://user-images.githubusercontent.com/126573672/226181147-78d07aba-704f-49f9-90f1-c25f081d2982.JPG) 

### FZ-2

|Identifikator|FZ-2|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti prikaz aktivnih i neaktivnih zahtjeva.|
|**Obrazloženje**|Nakon uspješne autentifikacije korisnika sustav će korisniku prikazati sve zahtjeve koje je korisnik kreirao u prošlosti. Zahtjevi mogu biti aktivni ili neaktivni. Aktivni zahtjevi su zahtjevi koji su u obradi od strane CIP-a, dok su neaktivni oni zahtjevi koje je CIP obradio. Prikaz aktivnih zahtjeva korisnika informira o statusu njihovog zahtjeva: je li u obradi ili je obrađen, te je li uspješno otklonjen problem. Prikaz neaktivnih, to jest obrađenih, zahtjeva korisniku daje pregled povijesti. Povijest zahtjeva može pomoći korisniku u kreiranju novog zahtjeva. Korisnik može vidjeti kad je predao koji zahtjev, te je li zahtjev uspješno obrađen ili odbačen. |
|**Način provjere**|Nakon autentifikacije, sustav je korisniku prikazao sve njegove trenutne i prijašnje zahtjeve.|
|**Prioritet**|1|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 2](https://user-images.githubusercontent.com/126573672/226181208-89efd23f-b8b4-4e07-874b-8560790f5ce2.JPG)](https://user-images.githubusercontent.com/126573672/226181208-89efd23f-b8b4-4e07-874b-8560790f5ce2.JPG)

### FZ-3

|Identifikator|FZ-3|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti kreiranje novog zahtjeva za pomoć.|
|**Obrazloženje**|Sustav je dizajniran kako bi omogućio korisnicima da kreiraju nove zahtjeve na jednostavan i intuitivan način. Korisniku je dostupno sučelje sustava koje mu omogućuje da unese informacije o novom zahtjevu. Korisnik je dužan unijeti opis zahtjeva, ostale podatke sustav povlači na temelju LDAP korisničkog imena te sistemskog vremena računala sa kojeg se zahtjev podnosi. Nakon što korisnik unese željene podatke, sustav će tražiti od korisnika da potvrdi kreiranje zahtjeva. Nakon potvrde, sustav će generirati novi zahtjev i obavijestiti korisnika o uspješno kreiranom zahtjevu. Uspješno generiran zahtjev šalje se u CIP kako bi se mogao obraditi.|
|**Način provjere**|Nakon autentifikacije korisniku je omogućeno kreiranje novog zahtjeva. Korisnikovim pritiskom na opciju kreiranja zahtjeva sustav treba omogućiti kreiranje zahtjeva. Nakon korisnikovog opisa problema sustav bi uspješno trebao spremiti zahtjev.|
|**Prioritet**|1|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 3](https://user-images.githubusercontent.com/126573672/226181221-ee944806-b65f-43d4-8aab-f14c88291fe9.JPG)](https://user-images.githubusercontent.com/126573672/226181221-ee944806-b65f-43d4-8aab-f14c88291fe9.JPG)
<br>
[![FZ 3 1](https://user-images.githubusercontent.com/126573672/226181334-9d94e030-48de-441d-be26-806793e320a5.JPG)](https://user-images.githubusercontent.com/126573672/226181334-9d94e030-48de-441d-be26-806793e320a5.JPG)

### FZ-4

|Identifikator|FZ-4|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti dodjeljivanje stupnja prioriteta zahtjevu.|
|**Obrazloženje**|Nakon što je korisnik uspješno kreirao zahtjev, zaposlenik u CIP-u pregledava zahtjev te odlučuje treba li prihvatiti zahtjev ili ne. Prihvaćeni zahtjevi dodjeljuju se jednom ili više zaposlenika, ovisno o količini posla potrebnog za rješavanje tog zahtjeva. Neprihvaćeni zahtjevi postaju neaktivni zahtjevi, te ih nitko više ne obrađuje, ali i dalje ostaju vidljivi korisnicima. Prihvaćenim zahtjevima je potrebno pridružiti prioritet. Klikom na promjeni prioritet sustav omogućava promjenu prioriteta zahtjevima uz pomoć padajućeg izbornika. Zahtjevi mogu imati visok, srednji ili nizak prioritet. Visok prioritet znači da se na zahtjev treba reagirati unutar 24 sata. Srednji prioritet znači da se zahtjevu pristupa unutar 48 sati, a nizak stupanj prioriteta znači da se zahtjevu pristupa unutar 7 dana od prijave.|
|**Način provjere**|Sustav omogućava djelatniku CIP-a da svim prihvaćenim zahtjevima za pomoć može odrediti stupanj prioriteta, koji su unaprijed definirani u sustavu.|
|**Prioritet**|2|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 4](https://user-images.githubusercontent.com/126573672/226181362-11a51342-018f-4077-9f1a-1b503df9e677.JPG)](https://user-images.githubusercontent.com/126573672/226181362-11a51342-018f-4077-9f1a-1b503df9e677.JPG)

[![PRIORITET](https://user-images.githubusercontent.com/126573672/226190552-9399a961-cae3-4fd7-a5fe-b187a40396d8.PNG)](https://user-images.githubusercontent.com/126573672/226190552-9399a961-cae3-4fd7-a5fe-b187a40396d8.PNG)


### FZ-5

|Identifikator|FZ-5|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti vođenje komentara za svaki zahtjev.|
|**Obrazloženje**|Vođenja komentara za svaki zahtjev u sustavu važno je jer omogućuje bolju komunikaciju između podnositelja zahtjeva i zaposlenika u CIP-u. Komentari pomažu podnositelju da ostane informiran o svome zahtjevu. Zaposlenik CIP-a tijekom otklanjanja poteškoće vodi bilješke o obavljenom poslu, koje se podnositelju vidljive u obliku komentara kraj svoga zahtjeva. Upotreba komentara može pomoći u procesu rješavanja kompleksnijih zahtjeva, gdje komentari mogu služiti kao komunikacijski kanal između više izvršitelja zahtjeva. Sustav za komentiranje također može pomoći i u humanizaciji interakcije između podnositelja zahtjeva i izvršitelja.|
|**Način provjere**|Nakon što je prihvaćenom zahtjevu određen prioritet, zaposlenici CIP-a mogu u sekciji komentari voditi bilješke o statusu podnesenog zahtjeva. Nakon svakog odrađenog dijela zahtjeva zaposlenik bi o uspješnosti obavijestio podnositelja. |
|**Prioritet**|2|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 5](https://user-images.githubusercontent.com/126573672/226181374-5bc55ad8-d79a-45d8-bbec-8b3d3e8791a4.JPG)](https://user-images.githubusercontent.com/126573672/226181374-5bc55ad8-d79a-45d8-bbec-8b3d3e8791a4.JPG)

[![Komentar](https://user-images.githubusercontent.com/126573672/226663643-2984c2e0-47d7-406a-bc6b-59050168f736.PNG)](https://user-images.githubusercontent.com/126573672/226663643-2984c2e0-47d7-406a-bc6b-59050168f736.PNG)


### FZ-6

|Identifikator|FZ-6|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti prikaz analitike i statistike.|
|**Obrazloženje**|Kada se obradi nekoliko zahtjeva sustav će omogućiti mogućnost izrade statistike. Sustav bi na temelju obrađenih zahtjeva dao mogućnost grupiranja  zahtjeva po nekom kriteriju, kao što su: ime zaposlenika, odbijeni statusi ili prihvaćeni statusi. Sustav će podatke prikazati u obliku grafikona, dijagrama ili tablice, ovisno o ulaznim podacima. Analitika bi bila korisna zaposlenicima CIP-a, jer bi im omogućila praćenje performansi radnika te dublju analizu obrađenih zahtjeva. Analitika i statistika bi također služila kao informacija o uspješnosti rada CIP-a koja bi se slala na uvid u Upravu fakulteta.|
|**Način provjere**|Nakon nekoliko obrađenih zahtjeva sustav će omogućiti mogućnost prikaza analitike i statistike. Sustav će također moći vizualizirati ulazne podatke u obliku grafikona, tablica ili dijagrama.|
|**Prioritet**|4|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 6](https://user-images.githubusercontent.com/126573672/226181383-1badce46-9ca4-4d38-810e-ed3f2d5b568c.JPG)](https://user-images.githubusercontent.com/126573672/226181383-1badce46-9ca4-4d38-810e-ed3f2d5b568c.JPG)

[![FZ 6 1](https://user-images.githubusercontent.com/126573672/226181394-6a4303da-6cea-4c94-8dad-37887130549a.JPG)](https://user-images.githubusercontent.com/126573672/226181394-6a4303da-6cea-4c94-8dad-37887130549a.JPG)

### FZ-7

|Identifikator|FZ-7|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti izradu izvještaja o obrađenom zahtjevu.|
|**Obrazloženje**|Nakon obrade zahtjeva sustav će omogućiti mogućnost izrade izvještaja na temelju obrađenog zahtjeva. Izvještaj se može raditi na zahtjevu koji je odbijen ili uspješno obavljen. Izvještaji o obrađenom zahtjevu mogu uključivati informacije o vremenskom razdoblju u kojem je zahtjev obrađen, odgovornoj osobi koja ga je obrađivala, datumu i vremenu podnošenja zahtjeva te o uspješnosti rješavanja zahtjeva. Funkcija stvaranja izvještaja pomaže djelatnicima CIP-a da steknu uvid u učinkovitost procesa obrađivanja zahtjeva. Izvještaji o obrađenom zahtjevu su korisni za internu upotrebu, jer pomažu voditeljima timova da prate rad svog tima i identificiraju područja koja treba poboljšati.|
|**Način provjere**|Nakon svakog obrađenog zahtjeva sustav otvara mogućnost izrade izvještaja za taj zahtjev. Korisnici će na izvještaju moći vidjeti informacije kao što su vrijeme obrade zahtjeva, odgovorna osoba za obradu zahtjeva, datum i vrijeme podnošenja zahtjeva, te o krajnjem statusu zahtjeva. Ovi podaci su pohranjeni u sustavu koji će omogućiti generiranje izvještaja u željenom formatu. Na primjer, korisnici će moći generirati izvještaj u obliku PDF-a za željeni zahtjev.|
|**Prioritet**|4|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 7df](https://user-images.githubusercontent.com/126573672/226181424-846426ac-379a-45c8-801f-c19f41c7ccf7.PNG)](https://user-images.githubusercontent.com/126573672/226181424-846426ac-379a-45c8-801f-c19f41c7ccf7.PNG)

[![FZ neki izvještaj](https://user-images.githubusercontent.com/126573672/226181435-c74304e4-0e81-49d3-8204-f04bcf2b4ac3.PNG)](https://user-images.githubusercontent.com/126573672/226181435-c74304e4-0e81-49d3-8204-f04bcf2b4ac3.PNG)

### FZ-8

|Identifikator|FZ-8|
|:---:|:---|
|**Zahtjev**|Sustav će omogućiti promjenu statusa zahtjeva.|
|**Obrazloženje**|Kada korisnik pošalje zahtjev, zaposlenik CIP-a dodjeljuje mu određeni status, koji može biti "zaprimljen" ili "odbijen", ovisno o prirodi zahtjeva. Ako je status zahtjeva "zaprimljen", podnositelj zahtjeva biva obavješten putem mail-a da je zahtjev zaprimljen od strane CIP-a.  Klikom na promjeni status sustav omogućava promjenu statusa zahtjeva putem padajućeg izbornika. Tijekom obrade zahtjeva status se može promijeniti iz ''zaprimljen'' u "u postupku" ili "zatvoren". Promjena statusa zahtjeva tijekom njegove obrade informira krajnjeg korisnika o statusu njegovog zahtjeva. Kada se status korisnikova zahtjeva naposljetku promjeni u "zatvoren", to jest kada se zahtjev u potpunosti riješi, sustav o promjeni statusa zahtjeva obavještava korisnika putem mail-a.|
|**Način provjere**|Nakon što je zahtjev zaprimljen sustav omogućava djelatniku CIP-a promjenu statusa u ''zaprimljen'', ''u postupku'', ''zatvoren'' ili ''odbijen''.|
|**Prioritet**|1|
|**Izvor**|Nastavnici na kolegiju|

[![FZ 8](https://user-images.githubusercontent.com/126573672/226181441-aef28f6b-9d1d-49c1-a13f-6e65e2fd06bf.PNG)](https://user-images.githubusercontent.com/126573672/226181441-aef28f6b-9d1d-49c1-a13f-6e65e2fd06bf.PNG)

[![FZ 8 1](https://user-images.githubusercontent.com/126573672/226181470-b80441cc-a58a-4a14-8024-2982ad090f59.PNG)](https://user-images.githubusercontent.com/126573672/226181470-b80441cc-a58a-4a14-8024-2982ad090f59.PNG)

[![Status](https://user-images.githubusercontent.com/126573672/226190490-6f46b599-74e3-49f6-9b8c-c665ff6c1991.PNG)](https://user-images.githubusercontent.com/126573672/226190490-6f46b599-74e3-49f6-9b8c-c665ff6c1991.PNG)


### 3.1. Dinamika realizacija zahtjeva
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:
* FZ-1 Sustav će omogućiti pristup samo autentificiranim korisnicima.
* FZ-2 Sustav će omogućiti prikaz aktivnih i neaktivnih zahtjeva.
* FZ-3 Sustav će omogućiti kreiranje novog zahtjeva za pomoć.
* FZ-8 Sustav će omogućiti promjenu statusa zahtjeva.

U narednim verzijama planirana je realizacija ostalih zahtjeva:
* FZ-4 Sustav će omogućiti dodjeljivanje stupnja prioriteta zahtjevu.
* FZ-5 Sustav će omogućiti vođenje komentara za svaki zahtjev.
* FZ-6 Sustav će omogućiti prikaz analitike i statistike.
* FZ-7 Sustav će omogućiti izradu izvještaja o obrađenom zahtjevu.

## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

* NFZ-1 Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja.

Sustav će biti dizajniran s grafičkim sučeljem. Grafičko sučelje će omogućiti korisniku rad sa sustavom i vizualizaciju interakcije sa sustavom. Takav rad sa sustavom daleko olakšava interakciju sa sustavom. Korisnikovo zadovoljstvo grafičkim sučeljem možemo provjeriti pomoću ankete gdje korisnik na skali od 1 do 5 (1 znači katastrofalno, a 5 izvrsno) ocjenjuje grafičko sučelje. 

### 4.2. Sigurnost i privatnost

* NFZ-2 Sustav će samo zaposlenicima CIP-a omogućiti vođenje statistike i analitike.

Prikaz analitike i statistike bi bio koristan jedino zaposlenicima CIP-a, stoga tu mogućnost trebaju imati samo zaposlenici CIP-a. Način testiranja bi bio takav da se logiramo sa LDAP-om od nekog zaposlenika FOI-ja koji nije djelatnik CIP-a i provjerimo je li ta mogućnost dostupna ili ne. 

## 5. Skice zaslona i Wireframe

<br>

[![WIRFERMA](https://user-images.githubusercontent.com/126573672/226665204-163075cd-2fab-4b32-a974-ff280494658c.png)](https://user-images.githubusercontent.com/126573672/226665204-163075cd-2fab-4b32-a974-ff280494658c.png)




























































































































































































































































































































































































































































































































