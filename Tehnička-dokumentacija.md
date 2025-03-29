# 1. Specifikacija korisničkih/softverskih zahtjeva
## 1.1. Uvod
### 1.1.1. Svrha
Autor: Karlo Mišić<br>
<br>
Svrha ovog dokumenta je pružiti detaljan opis zahtjeva, funkcionalnosti i tehničkih specifikacija aplikacije Quizify. Dokument je namijenjen razvojnom timu u proces razvoja, održavanja i testiranja aplikacije. Dokument je pisan tako da bude razumljiv ne samo razvojnom timu već i krajnjim korisnicima, kao što su ljubitelji kvizova koji će koristiti softver za kreiranje i sudjelovanje u kvizovima. Cilj je omogućiti jasno razumijevanje svih aspekata aplikacije kako bi se osiguralo da krajnji proizvod ispunjava očekivanja korisnika i poslovne zahtjeve.

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.<sup>1</sup>
### 1.1.2. Opseg
Autor: Andrej Pavešić<br>
<br>
Softver koji se razvija je iz domene zabave za korisnike i potpuno je novo rješenje odnosno nije nadogradnja na nešto već postojeće. Naziv softvera je Quizify i služi za edukaciju i zabavu korisnika kroz odgovaranje na pitanja koja se postavljaju. Softver povlači pitanja iz API-a koji će se koristiti kao baza podataka za pitanja na koje će korisnici softvera moći odgovarati. Korisnici odgovaraju na pitanja prema vlastitom odabiru odnosno mogu birati na koju će kategoriju pitanja odgovarati (povijest, glazba, književnost, opća kultura...) i mogu birati način igre (klasično ili vremenski ograničeno). Kod klasičnog načina broj pitanja je količinski ali ne i vremenski ograničen te se onda boduje na temelju danog broja pitanja broj točnih odgovora. Kod vremenskog ograničenja broj pitanja je neograničen ali se uzima broj točnih odgovora unutar jedne minute. Uspjesi se vrednuju na temelju bodova koji se postižu ili gube davanjem točnih odnosno netočnih odgovora. 
### 1.1.3. Definicije, akronimi i skraćenice
Autor: Patrik Klarić<br>
U ovom dokumentu koriste se sljedeće definicije, akronimi i skraćenice:

* SRS (Software Requirements Specification) – Dokumentacija zahtjeva softverskog rješenja koja opisuje funkcionalnosti, ograničenja i tehničke specifikacije.
* API (Application Programming Interface) – Sučelje koje omogućuje aplikaciji da komunicira s vanjskim sustavima, u ovom slučaju za dohvaćanje pitanja iz baze podataka (Open Trivia Database).
* DBMS (Database Management System) – Sustav za upravljanje bazama podataka koji pohranjuje informacije o korisnicima, pitanjima i rezultatima (SQL Server Management Studio).
* GDPR (General Data Protection Regulation) – Opća uredba o zaštiti podataka koja definira pravila za obradu i zaštitu osobnih podataka korisnika.
* Leaderboard – Tablica uspješnosti koja prikazuje najbolje rezultate igrača temeljem osvojenih bodova.
* Quizify – Naziv softverskog rješenja za igranje edukativnih kvizova.
* JSON (JavaScript Object Notation) – Standardni format za razmjenu podataka između aplikacije i vanjskih sustava (npr. API-ja).
* XP (Experience Points) – Iskustveni bodovi koje korisnici stječu ili gube tijekom igranja kvizova, ovisno o točnosti odgovora.<ve>
### 1.1.4. Reference
Autor: Karlo Mišić<br>
<br>
<b>1.</b> "830-1998 - IEEE Recommended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841<br>
<b>2.</b> API baza pitanja - https://opentdb.com/api_config.php<br>
<b>3.</b> GitHub za projekt - https://elf.foi.hr/pluginfile.php/194061/mod_resource/content/1/Upravljanje%20projektima%20na%20GitHubu.pdf <br>
<b>4.</b> GitHub Wiki - https://elf.foi.hr/pluginfile.php/195417/mod_resource/content/2/GitHub%20Wiki.pdf<br>
<b>5.</b> Verzija baze podataka - interna baza kreirana od strane profesora<br>
<b>6.</b> SQL Server Management Studio (SSMS) - https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16<br>

### 1.1.5. Struktura dokumenta
Autor: Andrej Pavešić <br>
<br>
Ostatak ovog dokumenta organiziran je na sljedeći način: <br>
* Pod potpoglavljem 1.2. su opisi perspektive i funkcija proizvoda, karakteristike softverskih korisnika, ograničenja softvera i pretpostavke i ovisnosti uz neke dodatne opise po potrebi <br>
* Pod potpoglavljem 1.3. nalaze se funkcionalni zahtjevi <br>
* Pod potpoglavljem 1.4. nalaze se nefunkcionalni zahtjevi odnosno izgled softvera, upotrebljivost, performanse, izvođenje te sigurnost i privatnost <br>
* Potpoglavlje 1.5. sadrži skice zaslona izrađene u online alatu Figma <br>
* Poglavlje 2. sadrži sve vezano za dizajn softverskog sustava<br>
* Poglavlje 3. sadrži podatke o testiranju softvera<br>
* Poglavlje 4. sadrži sve vezano za podešavanje razvojne okoline <br>
* Poglavlje 5. sadrži sve vezano za uvođenje programa u rad<br>
* Poglavlje 6. sadrži korisničku dokumentaciju<br>

## 1.2. Općeniti opis
### 1.2.1. Perspektiva proizvoda
Autor: Patrik Klarić<br>
Softversko rješenje Quizify osmišljeno je kao samostalna desktop aplikacija za Windows platformu, namijenjena edukativnoj i zabavnoj interakciji korisnika kroz kvizove. Aplikacija nije dio većeg sustava, već predstavlja potpuno novo, neovisno rješenje.

Vanjski sustavi s kojima aplikacija komunicira uključuju Open Trivia Database API koji omogućuje dohvaćanje pitanja za kvizove (F09). API osigurava fleksibilnost i raznolikost sadržaja, dok aplikacija dodatno omogućuje ručni unos pitanja od strane korisnika (F02) kako bi proširila bazu podataka. Aplikacija koristi lokalnu bazu podataka za pohranu korisničkih informacija, rezultata i povijesti kvizova. DBMS korišten u razvoju aplikacije je SQL Server Management Studio.

Podaci između aplikacije i API-ja razmjenjuju se putem standardnog HTTP(S) protokola u JSON formatu. Komunikacija je osmišljena kao pouzdana i sigurna, s naglaskom na zaštitu podataka. Hardverski zahtjevi za aplikaciju su minimalni, a kompatibilnost je osigurana s Windows 10 i novijim operacijskim sustavima.

Quizify pruža korisnicima značajne mogućnosti, uključujući kreiranje prilagođenih kvizova (F03), praćenje uspjeha (F04), prikaz tablice uspješnosti (F05), sudjelovanje u kvizovima (F07) te sustav nagrada za postignuća (F08). Ove funkcionalnosti omogućuju personalizirano i interaktivno iskustvo za korisnike svih razina računalne pismenosti.
### 1.2.2. Funkcije proizvoda
Autor: Karlo Mišić<br>
1. Registracija i prijava korisnika.<br>
2. Ručni unos pitanja u bazu podataka.<br>
3. Kreiranje prilagođenih kvizova.<br>
4. Praćenje uspjeha korisnika.<br>
5. Prikaz tablice uspješnosti (Leaderboard).<br>
6. Prikaz statistike uspjeha po kategorijama.<br>
7. Sudjelovanje u kvizovima.<br>
8. Nagrade za postignuća (sustav iskustvenih bodova).<br>
9. Kreiranje baze pitanja putem vanjskog API-ja.<br>
### 1.2.3. Karakteristike korisnika
Autor: Andrej Pavešić <br>
<br>
Za ovaj softver predviđeno je 2 vrste korisnika:
Osoba | Opis
--- | ---
Igrač | Korisnik koji je registriran i prijavljen te koji ima pristup igranju kviza i može s natjecati sa drugim igračima. Nije potrebna zavidna računalna pismenost jer je igranje kviza putem Quizify aplikacije zamišljeno da bude što jednostavnije krajnjim korisnicima. Osim što može igrati kviz igrač može predložiti svoja pitanja kako bi se ona dodala u bazu s pitanjima. |
Gost | Neprijavljeni i neregistrirani korisnik aplikacije. Može igrati kviz ali njegova postignuća ne ostaju zabilježena i ne može se natjecati s drugim igračima niti dodavati nova pitanja u aplikaciju. |

### 1.2.4. Ograničenja
Autor: Patrik Klarić<br>
Razvoj i implementacija softverskog rješenja Quizify suočavaju se s nekoliko ograničenja koja je potrebno uzeti u obzir. Prvo, aplikacija mora biti u potpunosti usklađena s GDPR regulativom, što uključuje zaštitu osobnih podataka korisnika tijekom registracije, prijave i praćenja uspjeha. Nadalje, aplikacija je dizajnirana za rad na Windows platformi i zahtijeva minimalne resurse, ali na starijim ili slabijim računalima performanse mogu biti ograničene, posebno prilikom učitavanja grafičkih prikaza uspjeha. Ovisnost o vanjskim sustavima, poput Open Trivia Database API-ja, također predstavlja izazov, jer eventualna nedostupnost API-ja ili nestabilna internetska veza mogu značajno utjecati na funkcionalnost aplikacije. Sigurnost je još jedno ključno područje. Kako aplikacija upravlja osjetljivim podacima korisnika, implementirane su mjere zaštite poput enkripcije podataka tijekom prijenosa, no potencijalni nedostaci u sigurnosnim sustavima mogli bi ugroziti privatnost korisnika. Na kraju, iako su funkcionalnosti detaljno definirane, moguće su poteškoće u prilagodbi dodatnih korisničkih zahtjeva koji bi se mogli pojaviti nakon inicijalne implementacije.

### 1.2.5. Pretpostavke i ovisnosti
Autor: Karlo Mišić<br>
<br>
1. <b>Dostupnost API-ja za pitanja</b> - aplikacija se oslanja na API Open Trivia Database za generiranje pitanja. Pretpostavlja se da će API ostati dostupan i funkcionalan tijekom trajanja projekta. Bilo kakve promjene ili gašenje API-ja mogu utjecati na funkcionalnosti aplikacije.<br>
2. <b>Stabilnost tehnologija</b> - pretpostavlja se da .NET Framework i WPF tehnologije, na kojima se aplikacija temelji, neće biti značajno izmijenjene ili ukinute tijekom razvoja i održavanja.<br>
3. <b>Pristup bazi podataka</b> - projekt se oslanja na bazu podataka koju su osigurali nastavnici. Pretpostavlja se da će baza ostati dostupna i stabilna, te da neće zahtijevati značajne promjene koje bi mogle utjecati na arhitekturu aplikacije.<br>
4. <b>Internet veza korisnika</b> - aplikacija zahtijeva stabilnu internetsku vezu za preuzimanje pitanja putem API-ja i za sinkronizaciju podataka. Pretpostavlja se da korisnici imaju pristup internetu tijekom korištenja aplikacije.<br>
5. <b>Pravni i sigurnosni zahtjevi</b> - pretpostavlja se da nema trenutnih ili nadolazećih zakonskih regulativa koje bi zahtijevale prilagodbu funkcionalnosti (npr. zaštita podataka, regulativa za sadržaj koji se generira).<br>
6. <b>Kompatibilnost operativnog sustava</b> - aplikacija je dizajnirana za Windows operacijski sustav. Pretpostavlja se da će korisnici imati pristup kompatibilnim verzijama sustava koji podržavaju .NET Framework i WPF.<br>
7. <b>Korisnici i njihove potrebe</b> - pretpostavlja se da su potrebe i očekivanja korisnika jasno definirani i neće se značajno mijenjati tijekom razvoja. Međutim, moguće su izmjene zahtjeva na temelju povratnih informacija korisnika nakon inicijalnog izdanja aplikacije.<br>
### 1.2.6. Ostalo
Autor: Andrej Pavešić <br>
<br>
Nema nikakvih posebnih aspekata problemske domene i budućeg softverskog rješenja koje bi trebalo napomenuti, a da nije opisan u dijelu općenitog opisa softvera.

## 1.3. Funkcionalni zahtjevi
Autor: Andrej Pavešić <br>
Identifikator | FZ01
--- | ---
Zahtjev | Sustav će korisnicima omogućiti registraciju i prijavu | 
Obrazloženje | Registracija i prijava omogućavaju korisnicima više opcija kao što su dodavanje novih pitanja, mogućnost pojavljivanja u tablici uspješnosti ("leaderboardu") i bilježenja njihovih postignuća pri igranju. |
Način provjere | Korisnici koji se registriraju moraju se registrirati sa korisničkim imenom i e-mailom koji ne postoje u bazi podataka. Prijava nije moguća ako je korisnik neregistriran. Ukoliko dođe do pokušaja registracije sa već postojećim korisničkim imenom onda se takvi pokušaji blokiraju i ispisuje se poruka. |
Prioritet [1-5] | 1
Izvor | Specifikacija projekta i zahtjevi korisnika


Autor: Karlo Mišić<br>
Identifikator | FZ02 |
--- | --- |
Zahtjev | Sustav će omogućiti korisnicima ručni unos pitanja u bazu podataka te odabir kategorije u koju se pitanje pohranjuje. |
Obrazloženje | Ručni unos omogućava korisnicima da dodaju prilagođena pitanja prema vlastitim potrebama, čime se proširuje baza sadržaja. |
Način provjere | Testirati unos novih pitanja, provjeriti njihovu pohranu u bazu te dostupnost unesenih pitanja u kvizovima |
Prioritet [1-5] | 4 |
Izvor/Porijeklo [1-5] | Specifikacija projekta i zahtjevi korisnika. |


Autor: Patrik Klarić<br>
Identifikator | FZ03 |
--- | --- |
Zahtjev | Sustav će omogućiti kreiranje kviza prema kategorijama pitanja, načinu igre i težini. |
Obrazloženje | Korisnik može odabrati nasumično odabrane kategorije, specifične kategorije prema želji ili definirati težinu pitanja (lako, srednje, teško). Funkcionalnost je potrebna kako bi se osigurala personalizacija kviza prema preferencijama korisnika, čime se poboljšava korisničko iskustvo i angažman. |
Način provjere | Testirat će se generiranje kvizova prema svim mogućim kombinacijama opcija: nasumično odabrane kategorije, specifične kategorije i težine (lako, srednje, teško). Testni scenariji uključuju validaciju generiranih pitanja i opcija. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo | Funkcija definirana u zahtjevima projekta, izravno povezana s preferencijama korisnika. |


Autor: Andrej Pavešić <br>
Identifikator | FZ04
--- | ---
Zahtjev | Sustav će imati implementiran sustav za dodjeljivanje iskustvenih bodova.  | 
Obrazloženje | Aplikacija će imati implementiran sistem iskustvenih bodova. Funkcionalnost će omogućiti pregled: Ukupnog poretka igrač u odnosu na ostale, Ukupan broj ostvarenih iskustvenih bodova, Povijest odigranih kvizova s prikazom točnih i netočnih odgovora, Grafikone bodovnog rasta tijekom vremena. |
Način provjere | Pri završetku svake igre mora biti vidljiv broj osvojenih bodova. Tijekom igranja na ekranu je također prikazan broj bodova koji se mijenja ovisno o tome daje li igrač točne ili netočne odgovore. Broj bodova ne smije biti nikada ispod nule pa je tako najmanji mogući i dozvoljeni broj bodova 0. |
Prioritet [1-5] | 2
Izvor | Specifikacija projekta i zahtjevi korisnika


Autor: Andrej Pavešić <br>
Identifikator | FZ05
--- | ---
Zahtjev | Sustav će imati prikaz tablice uspješnosti s poretkom 10 najboljih igrača. | 
Obrazloženje | Unutar aplikacije postojat će mogućnost prikaza tablice s poretkom igrača gdje su igrači poredani prema svojem bodovnom postignuću. Pritom će postojati jedna tablica gdje će biti poredani top 10 igrača s najvećim brojem bodova. Ovaj zahtjev je bitan tako da se doda smisao iskustvenim bodovima da bi se igrači mogli međusobno uspoređivati |
Način provjere | Iz baze podataka mora biti prikazano trenutnih najboljih 10 igrača po bodovima poredanih silazno od najboljeg prema najslabijem. |
Prioritet [1-5] | 3
Izvor | Specifikacija projekta i zahtjevi korisnika


Autor: Karlo Mišić<br>

Identifikator | FZ06 |
--- | --- |
Zahtjev | Sustav će omogućiti prikaz uspjeha korisnika po kategorijama. |
Obrazloženje | Uz dodatne informacije, poput najčešće odgovorenih pitanja i postotka točnih odgovora, u grafičkom obliku. Prikaz uspjeha po kategorijama pomaže korisnicima u analizi njihovog znanja i identificiranju područja za poboljšanje. |
Način provjere | Provjeriti da su podaci ispravno filtrirani po kategorijama, da se grafički prikaz generira ispravno i da su prikazane informacije točne. |
Prioritet [1-5] | 2 |
Izvor/Porijeklo [1-5] | Specifikacija projekta i zahtjevi korisnika.


Autor: Patrik Klarić <br>
Identifikator | FZ07
--- | ---
Zahtjev | Sustav će omogućiti korisnicima da sudjeluju u kvizu nakon prijave. | 
Obrazloženje | Korisnici će odabrati način igre, kategorije i težinu pitanja prije pokretanja kviza. Sudjelovanje u kvizu predstavlja glavnu funkcionalnost aplikacije i ključno je za osiguravanje njezine svrhe i korisničkog angažmana. |
Način provjere | Testirat će se postupak pokretanja igre i odabira opcija, uključujući sve kombinacije načina igre, kategorija i težine. Provjerit će se i točnost prikazanih pitanja prema zadanim parametrima. |
Prioritet [1-5] | 1
Izvor/Porijeklo | Funkcija definirana u projektnoj dokumentaciji


Autor: Patrik Klarić <br>
Identifikator | FZ08
--- | ---
Zahtjev | Sustav će omogućiti dodjelu iskustvenih bodova (XP) za postignuća korisnika. | 
Obrazloženje | Igrači će osvajati bodove za točne odgovore, s naglaskom na teža pitanja, dok će za netočne odgovore gubiti bodove. Funkcionalnost omogućuje praćenje napretka igrača i motivaciju kroz sustav nagrađivanja, što povećava angažman korisnika. |
Način provjere | Testirat će se pravilna dodjela bodova za točne odgovore i oduzimanje bodova za netočne odgovore. Također će se testirati pravila prema težini pitanja i prikaz ukupnog broja XP bodova. |
Prioritet [1-5] | 3
Izvor/Porijeklo | Funkcija definirana u specifikaciji funkcionalnih zahtjeva, inspirirana potrebama korisnika za nagrađivanjem postignuća.


Autor: Karlo Mišić<br>
Identifikator | FZ09 |
--- | --- |
Zahtjev | Sustav će omogućiti povlačenje pitanja iz vanjskog API-ja (Open Trivia Database). |
Obrazloženje | Automatizirano preuzimanje pitanja omogućava proširenje baze sadržajem raznih kategorija i težina, čime se osigurava raznovrsnost kvizova. |
Način provjere | Testirati uspješnost povlačenja podataka s API-ja, provjeriti pohranjene podatke u lokalnoj bazi, osigurati da pitanja budu dostupna u aplikaciji za kreiranje kvizova. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Specifikacija projekta i zahtjevi korisnika. |
## 1.4. Nefunkcionalni zahtjevi
Autor: Karlo Mišić<br>

### 1.4.1. Izgled softvera
* NFZ01 - Sustav mora omogućiti intuitivno i lako razumljivo grafičko korisničko sučelje, gdje korisnici mogu pristupiti bilo kojoj funkcionalnosti.<br>

OPIS: Grafičko sučelje mora biti izrađeno na način da korisniku sve bude jasno vidljivo i lako dostupno ili barem što jednostavnije. Primjerice da korisnik ne treba više od 3 klika kako bi došao do prikaza tablice. Bojama treba biti istaknuto kada je nešto napravljeno dobro ili nije napravljeno dobro primjerice prilikom prijave ili registracije treba prikazati upozorenje i dodati crveni obrub kako bi se istaknulo da prijava ili registracija nije prošla zbog krivo unesenog ili neispunjenog elementa. Pravilo od maksimalno 3 klika bi trebalo biti posebice primijenjeno na igranje kviza s obzirom da je to glavna funkcionalnost aplikacije i on bi se trebao pokretati što brže i jednostavnije a prilikom pokretanja korisniku mora biti objašnjeno što trenutno treba napraviti i treba biti jasno naznačen svaki korisnikov trenutni odabir i nakon potvrde odabira treba biti naznačeno što je odabrano. Boje aplikacije moraju biti podešene tako da su korisniku ugodne oku i da je sve jasno vidljivo i lako čitljivo. 

### 1.4.2. Upotrebljivost softvera
* NFZ02 - Sustav mora omogućiti korisnicima povratak na prethodnu stranicu ili korak unutar aplikacije s maksimalno jednim klikom, bez gubitka unesnih podataka ili trenutnog stanja igre.<br>

OPIS: Na svakom zaslonu osim na početnom mora biti jasno istaknut gumb za povratak na prethodni zaslon, a ukoliko je ono što smo napravili na zaslonu sa kojeg se vraćamo vrlo bitno onda to mora ostati sačuvano nakon pritiska na gumb za povratak. Primjerice, ovo može biti slučaj kada je u tijeku igranje kviza i ne želimo pokretati kviz ispočetka pa klikom na gumb za povratak podaci o igranom kvizu ostaju sačuvani, a ukoliko se igra kviz sa vremenskim ograničenjem mora se pamtiti i vrijeme. Važno je naglasiti da se podaci čuvaju sve dok aplikacija nije u potpunosti ugašena. 

### 1.4.3. Performanse softvera
* NFZ03 - Sustav mora osigurati neprekidnu dostupnost baze pitanja i integritet podataka, čak i u slučaju privremenog prekida veze s API-jem.<br>

OPIS: Kviz mora stalno imati pitanja koje može prikazivati i funkcionira neovisno o konekciji sa API-em.

* NFZ04 - Sustav mora omogućiti povećanje baze pitanja i korisničkih profila bez značajnog pada performansi.<br>

OPIS: Sustav mora imati predviđenu veličinu baze podataka za velik broj pitanja i korisnika te je važno to uzeti u obzir i tijekom kreiranja aplikacije. 

* NFZ05 - Sustav mora omogućiti neprekidan rad i biti dostupan korisnicima 99.9% vremena tijekom rada, uz automatsko obnavljanje veza u slučaju privremenih prekida.<br>

### 1.4.4. Izvođenje softvera i okruženje
* NFZ06 - Sustav mora biti kompatibilan s Windows operacijskim sustavima verzija 10 i novijih, uz pravilno funkcioniranje na svim rezolucijama ekrana.
### 1.4.5. Sigurnost i privatnost
* NFZ07 - Sustav mora osigurati da su korisnički podaci i rezultati kvizova pohranjeni na siguran način, uz šifriranje osjetljivih informacija.<br>

* NFZO8 - Sustav mora biti dizajniran i implementiran na način da kod aplikacije bude dobro dokumentiran, čitljiv i modularan, omogućavajući lako proširenje funkcionalnosti i ažuriranja bez potrebe za značajnim izmjenama postojećeg koda.

# 2. Dizajn softverskog sustava

# Arhitektura aplikacije
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Arhitektura.png" alt="Arhitektura aplikacije" width="600">
</p>
<p align="left">Slika 1. Arhitektura aplikacije </p>


# ERA dijagram aplikacije
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ERAQuizify.png" alt="Slika 2. ERA dijagram aplikacije" width="600">
</p>
<p align="left">Slika 2. ERA dijagram Quizify aplikacije</p>


# Use case aplikacije
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/UseCaseDiagramQuizify.png" alt="Slika 3. Use Case Quizify aplikacije" width="700">
</p>
<p align="left">Slika 3. Use Case Quizify aplikacije</p>

## 2.1. Specifikacija slučaja korištenja "Registracija i prijava"
Autor: Andrej Pavešić <br>

Naziv | Registracija i prijava |
--- | --- |
Kratki opis | Korisnici moraju imati mogućnost registracije prilikom prvog korištenja aplikacije ili prijave ako već imaju registrirani račun unutar aplikacije | 
Sudionici | Korisnici |
Okidači | Korisnik pritišće gumb za registraciju ili prijavu | 
Preduvjet | Ukoliko se netko želi prijaviti preduvjet je da je registriran, a ukoliko se ne želi registrirati preduvjet je da u bazi podataka ne postoji korisnik sa istim e-mailom ili korisničkim imenom |
Stanje sustava nakon uspješnog izvršenja | Korisnik se nakon uspješne registracije može prijaviti, a nakon uspješne prijave može ući u aplikaciju i igrati kviz |
Iznimke | 1. Korisnik je unio krive podatke za prijavu <br> 2. Korisnik se pokušao registrirati sa već postojećim e-mailom <br> |
Stanje sustava nakon pojave iznimke | 1. Sustav obavještava korisnika da su podaci za prijavu neispravni te mu omogućava ponovni unos ili promjenu lozinke ukoliko to želi <br> 2. Korisnika se obavještava da uneseni e-mail već postoji i da mora unijeti neki drugi |
Standardni procesi | [A] <br> (1) Korisnik bira gumb za registraciju <br> (2) Prikazuje se forma za unos podataka pri registraciji <br> (3) Korisnik unosi podatke za registraciju i pritišće gumb Registriraj se <br> (4) Korisnik je uspješno registriran i može pristupiti prijavi <br> (5) Korisnik se prijavljuje sa svojim podacima s kojima se registrirao <br> (6) Korisnik uspješno pristupa aplikaciji i može igrati <br> [B] <br> (1) Korisnik odabire prijavu <br> (2) Korisnik se prijavljuje korisničkim imenom ili e-mailom i lozinkom <br> (3) Korisnik je uspješno prijavljen i može igrati <br> |
Alternativni procesi | [A] <br> (1) Korisnik unosi korisničko ime ili e-mail koji su već registrirani <br> (2) Sustav prikazuje poruku: *"Korisničko ime ili e-mail već postoje. Molimo odaberite drugo korisničko ime ili koristite opciju za oporavak lozinke."* <br> (3) Korisnik se preusmjerava natrag na formu za registraciju. <br> [B] <br> (1) Korisnik unosi nevaljane podatke (npr. neispravan format e-mail adrese ili prekratka lozinka) <br> (2) Sustav prikazuje poruku: *"Uneseni podaci nisu ispravni. Molimo provjerite formu i unesite ispravne informacije."* <br> (3) Označavaju se polja koja treba ispraviti. <br> [C] <br> (1) Korisnik odlučuje odustati od registracije <br> (2) Korisnik se vraća na početni ekran ili prethodnu stranicu bez spremanja podataka. <br> [D] <br> (1) Korisnik unosi pogrešno korisničko ime ili lozinku tijekom prijave <br> (2) Sustav prikazuje poruku: *"Unijeli ste pogrešno korisničko ime ili lozinku. Molimo pokušajte ponovno."* <br> (3) Nakon tri uzastopna neuspješna pokušaja sustav privremeno blokira račun i šalje korisniku obavijest putem e-maila. <br> [E] <br> (1) Korisnik pokušava prijaviti se s računom koji nije aktiviran <br> (2) Sustav prikazuje poruku: *"Vaš račun nije aktiviran. Molimo provjerite svoj e-mail i slijedite upute za aktivaciju."* <br> (3) Sustav nudi opciju ponovnog slanja aktivacijskog e-maila. <br> [F] <br> (1) Korisnik ne može pristupiti računu zbog zaboravljene lozinke <br> (2) Korisnik odabire opciju: *"Zaboravili ste lozinku?"* <br> (3) Sustav šalje e-mail za resetiranje lozinke s jedinstvenim linkom za unos nove lozinke. <br> |

### 2.1.1. ERA dijagram
<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ERAUser.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 4. Dio ERA dijagrama koji se odnosi na prijavu i registraciju</p>

### 2.1.2. Dijagram klasa

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramRegistration.png" alt="Dijagram klasa za registraciju i prijavu" width="500">
</p>
<p align="left">Slika 5. Dijagram klasa za registraciju i prijavu</p>

Ovaj dijagram klasa prikazuje strukturu sustava za funkcionalnosti registracije i prijave u aplikaciji. Klasa Korisnik predstavlja korisnika sustava i sadrži atribute poput korisničkog imena, e-maila, lozinke te statusa aktivacije računa. Osim toga, korisnik ima metode za registraciju, prijavu, oporavak zaboravljene lozinke i aktivaciju računa. Ova klasa omogućuje osnovne operacije vezane uz interakciju korisnika sa sustavom.

Klasa Sustav upravlja cjelokupnim procesom registracije i prijave. Ona sadrži metode za prikaz forme za registraciju i prijavu, provjeru unosa korisničkih podataka te slanje e-mailova za aktivaciju računa ili resetiranje lozinke. Ova klasa komunicira s klasama Korisnik i BazaPodataka kako bi izvršila svoje funkcionalnosti.

Klasa BazaPodataka služi za pohranu i dohvaćanje podataka korisnika. Njene metode omogućuju provjeru dostupnosti e-maila i korisničkog imena prilikom registracije, spremanje novih korisnika te dohvaćanje korisnika prema e-mail adresi. Ova klasa osigurava integritet podataka i podržava rad sustava.

Sve tri klase međusobno su povezane relacijama s jasno naznačenim kardinalnostima. Svaki korisnik koristi jedan sustav, dok sustav može upravljati s više korisnika. Sustav komunicira s bazom podataka radi spremanja i dohvaćanja korisničkih podataka. Ova povezanost osigurava efikasnu obradu zahtjeva korisnika i funkcionalnosti vezane uz registraciju i prijavu. Sustav, putem baze podataka, provjerava korisničke unose i omogućuje pravilno rukovanje iznimkama, poput već registriranog e-maila ili neispravnih unosa.

Dijagram jasno prikazuje strukturu i ulogu svake klase u procesu registracije i prijave, omogućujući korisnicima jednostavnu interakciju s aplikacijom

### 2.1.3. Dijagram slijeda

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequencePrijava.png" alt="Dijagram slijeda za prijavu" width="500">
</p>
<p align="left">Slika 6. Dijagram slijeda za registraciju i prijavu</p>

Ovaj dijagram slijeda prikazuje proces prijave korisnika u sustav Quizify. Proces započinje tako da korisnik odabere opciju prijave u aplikaciju. Nakon toga korisnik unosi svoje podatke, točnije e-mail adresu i lozinku. Sustav, po primitku korisničkih podataka, šalje zahtjev bazi podataka radi provjere ispravnosti unesenih informacija.

Dijagram predviđa dva moguća ishoda nakon provjere u bazi podataka. Ako podaci korisnika nisu pronađeni u bazi, sustav korisniku vraća poruku "Neispravni podaci", čime ga obavještava da prijava nije uspješna i omogućuje ponovni unos. S druge strane, ako su podaci ispravni i korisnik je pronađen u bazi, sustav potvrđuje uspješnu prijavu te korisniku omogućuje pristup aplikaciji.

Dijagram jasno prikazuje osnovne tokove procesa prijave, uključujući alternativni tok u slučaju neuspješne prijave. Također naglašava interakciju između korisnika, sustava i baze podataka, čime se osigurava funkcionalnost autentifikacije korisnika u aplikaciji Quizify.

### 2.1.4. Skica ekrana

<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaPočetniZaslon.png" alt="Slika 24. Dijagram klasa kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 7. Skica početnog zaslona</p>

<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaRegistracija.png" alt="Slika 24. Dijagram klasa kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 8. Skica zaslona za registraciju</p>

<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaPrijava.png" alt="Slika 24. Dijagram klasa kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 9. Skica zaslona za prijavu</p>

## 2.2. Specifikacija slučaja korištenja "Mogućnost ručnog unosa pitanja u bazu"
Autor: Karlo Mišić<br>
Naziv | Ručni unos pitanja u bazu |
--- | --- |
Kratki opis | Korisnici moraju imati mogućnost unositi i prilagođavati pitanja po vlastitom izboru, uključujući odabir kategorije, kako bi baza pitanja bila prilagođena specifičnim potrebama i preferencijama. |
Sudionici | Korisnici |
Okidači | Korisnik pristupa funkciji za unos pitanja. |
Preduvjet | Korisnik je prijavljen u sustav. |
Stanje sustava nakon uspješnog izvršenja | Korisnik je uspješno unio novo pitanje u bazu s definiranim mogućim odgovorima i točnim odgovorom za odabranu kategoriju. Pitanje je pohranjeno i dostupno za korištenje u budućim kvizovima. |
Iznimke | 1. Korisnik je unio nevažeće podatke (npr. nije unio sve moguće odgovore, odabrao točan odgovor ili kategoriju). <br> 2. Korisnik pokušava unijeti već postojeće pitanje. |
Stanje sustava nakon pojave iznimke | 1. Sustav prikazuje poruku o grešci, označava nevažeća polja i traži ispravak. <br> 2. Sustav obavještava korisnika da pitanje već postoji i predlaže izmjenu ili unos novog pitanja. |
Standardni procesi | (1) Korisnik odabire funkciju za unos pitanja.<br> (2) Sustav prikazuje formu za unos pitanja, odgovora, točnog odgovora i kategorije.<br> (3) Korisnik unosi pitanje, odabire točan odgovor i postavlja pripadajuću kategoriju.<br> (4) Korisnik potvrđuje unos pitanja.<br> (5) Sustav potvrđuje uspješno spremanje pitanja u bazu. |
Alternativni procesi | (A) Brisanje unosa prije potvrde:<br> 1-2. Kao u standardnom procesu.<br> 3'. Korisnik briše unesene podatke prije potvrde.<br> 4'. Sustav prikazuje praznu formu za novi unos pitanja.<br> (B) Odustajanje od unosa:<br> 1-2. Kao u standardnom procesu.<br> 3'. Korisnik odustaje od unosa pitanja.<br> 4'. Sustav zatvara formu bez spremanja promjena.<br> (C) Unos postojećeg pitanja:<br> 1-3. Kao u standardnom procesu.<br> 4'. Korisnik unosi pitanje koje već postoji u bazi.<br> 5'. Sustav prikazuje poruku greške i nudi opcije za izmjenu pitanja ili odabir novog unosa. |
### 2.2.1. ERA dijagram
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Question.png" alt="ERA diagram" width="600">
</p>
<p align="left">Slika 10. ERA dijagram za ručni unos pitanja u bazu</p>

### 2.2.2. Dijagram klasa
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramUnosPitanja.jpg" alt="Diagram klasa unos pitanja u bazu podataka" width="600">
</p>
<p align="left">Slika 11. Dijagram klasa unos pitanja u bazu podataka </p>

Sustav omogućuje korisnicima prijavu i interakciju s funkcionalnostima poput unosa novih pitanja i kategorizacije.
Korisnik se prijavljuje u sustav koristeći svoje podatke, poput korisničkog imena i lozinke. Nakon prijave, korisnik može odabrati opciju za unos pitanja. Ova klasa sadrži atribute za identifikaciju korisnika i metode koje omogućuju interakciju sa sustavom.
Sustav je središnja komponenta koja upravlja interakcijama između korisnika, baze podataka i pitanja. Sustav validira podatke unesene od strane korisnika, osigurava njihovu ispravnost i prosljeđuje ih bazi podataka za pohranu. Također, sustav privremeno koristi objekte klase Pitanje i oslanja se na funkcionalnosti baze podataka.
Pitanje predstavlja pojedinačno pitanje koje sadrži tekst, listu mogućih odgovora, točan odgovor i pripadajuću kategoriju. Ova klasa omogućuje korisniku dodavanje odgovora, postavljanje točnog odgovora i odabir kategorije. Pitanje je povezano s kategorijom putem agregacije, čime se osigurava da svako pitanje pripada točno određenoj kategoriji.
BazaPodataka je klasa koja upravlja trajnim pohranjivanjem podataka. Sadrži listu svih pitanja te omogućuje provjeru postojanja određenog pitanja i dohvaćanje svih pohranjenih pitanja.
Kategorija omogućuje organizaciju pitanja prema kategorijama. Svaka kategorija ima naziv, a ova klasa osigurava dodavanje i dohvaćanje tih naziva.
<br>

### 2.2.3. Dijagram slijeda
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/unosa%20pitanja%20u%20bazu.jpg" alt="Diagram slijeda unos pitanja u bazu podataka" width="600">
</p>
<p align="left">Slika 12. Dijagram slijeda unos pitanja u bazu podataka </p>
Dijagram prikazuje interakcije u sustavu za unos pitanja. Korisnik se prijavljuje i odabire unos pitanja, nakon čega Sustav upravlja validacijom i spremanjem podataka. Pitanje predstavlja unos korisnika s tekstom, mogućim odgovorima, točnim odgovorom i kategorijom. Sustav koristi BazaPodataka za provjeru i trajno spremanje pitanja, dok je svako pitanje povezano s odgovarajućom Kategorijom putem agregacije.

### 2.2.4. Dijagram aktivnosti
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Unos%20rucnog%20pitanja.jpg" alt="Diagram aktivnosti unos pitanja u bazu podataka" width="600">
</p>
<p align="left">Slika 13. Dijagram aktivnosti unos pitanja u bazu podataka </p>
Dijagram prikazuje interakcije u sustavu za unos pitanja. Korisnik unosi pitanje, nakon čega Sustav upravlja validacijom i spremanjem podataka. Pitanje predstavlja unos korisnika s tekstom, mogućim odgovorima, točnim odgovorom i kategorijom. Sustav koristi BazaPodataka za provjeru i trajno spremanje pitanja.

### 2.2.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaUnosPitanjaUBazu.PNG" alt="Slika 11. Skica unos pitanja u bazu" width="600">
</p>
<p align="left">Slika 14. Skica unos pitanja u bazu </p>

## 2.3. Specifikacija slučaja korištenja "Kreiranje kviza"
Autor: Patrik Klarić <br>

Naziv | Kreiranje kviza |
--- | --- |
Kratki opis | Korisnici unutar aplikacije imaju mogućnost kreiranja kviza birajući kategorije pitanja, način igre (klasični ili vremenski ograničeni) i razinu težine pitanja (lako, srednje, teško). Kviz se može generirati nasumično ili prema specifičnim odabirima korisnika. | 
Sudionici | Korisnici |
Okidači | Korisnik pristupa funkciji kreiranja kviza putem glavnog izbornika aplikacije. | 
Preduvjet | Korisnik mora biti prijavljen u sustav i baza pitanja mora biti dostupna. |
Stanje sustava nakon uspješnog izvršenja | Sustav kreira kviz prema definiranim parametrima korisnika i prikazuje početno pitanje spremno za igranje. |
Iznimke | 1. Korisnik nije odabrao sve potrebne parametre za kreiranje kviza.  <br> 2. Baza pitanja nije dostupna. |
Stanje sustava nakon iznimke | 1. Sustav obavještava korisnika o nedostatnim postavkama i nudi povratak na izbornik za kreiranje kviza. <br> 2.Sustav prikazuje poruku da baza pitanja nije dostupna i nudi mogućnost povratka na početni izbornik. |
Standardni procesi | (1) Korisnik odabire funkciju kreiranja kviza. <br> (2) Sustav prikazuje postavke za odabir kategorija, načina igre i težine. <br> (3) Korisnik definira željene parametre. <br> (4) Sustav validira odabire i kreira kviz. <br> (5) Sustav prikazuje početno pitanje. |
Alternativni procesi | [A] Korisnik ne odabere parametre <br> (1-2) Kao u standardnom procesu.<br> (3) Sustav prikazuje poruku: "Molimo odaberite sve potrebne parametre."<br> [B] Baza pitanja nije dostupna: <br> (1) Sustav prikazuje obavijest: "Trenutno nije moguće kreirati kviz. Pokušajte kasnije."<br> 

### 2.3.1. ERA dijagram
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/PokretanjeKviza.png" alt="ERA diagram" width="600">
</p>
<p align="left">Slika 15. ERA dijagram za kreiranje kviza </p>

### 2.3.2. Dijagram klasa
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramKreiranjeKviza.png" alt="Diagram klasa Kreiranje Kviza" width="600">
</p>
<p align="left">Slika 16. Dijagram klasa za kreiranje kviza </p>
Ovaj dijagram klasa modelira proces kreiranja kviza u sustavu Quizify. Klasa Korisnik predstavlja korisnike sustava koji se mogu prijaviti i registrirati. Klasa Sustav sadrži metode za validaciju parametara i kreiranje kviza. Kviz sadrži detalje o kvizu, uključujući kategoriju, način igre, težinu i povezana pitanja. Klasa Pitanje povezana je s klasom Odgovor, gdje pitanje sadrži listu mogućih odgovora i točne odgovore. BazaPodataka osigurava dohvaćanje pitanja na temelju korisničkih parametara.
<br>

### 2.3.3. Dijagram slijeda
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceDiagramKreiranjeKviza.png" alt="Diagram slijeda Kreiranja kviza" width="600">
</p>
<p align="left">Slika 17. Diagram slijeda kreiranje kviza </p>
Korisnik odabire opciju kreiranja kviza, nakon čega sustav provjerava dostupnost baze pitanja. Ako baza pitanja nije dostupna, sustav dohvaća pitanja putem API-ja i sprema ih u bazu. Nakon što su pitanja dostupna, korisnik definira parametre kviza (kategorije, način igre i težinu). Sustav validira odabrane parametre, kreira kviz prema korisničkim zahtjevima i prikazuje početno pitanje. U slučaju nevaljanih parametara, korisniku se prikazuje obavijest o nedostatnim postavkama.

### 2.3.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaKreiranjeKviza1.png" Skica Kreiranje kviza" width="600">
</p>
<p align="left">Slika 18. Skica za odabir težine pitanja</p>
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaKreiranjeKviza2.png" Skica Kreiranje kviza" width="600">
</p>
<p align="left">Slika 19. Skica za odabir načina igre</p>
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaKreiranjeKviza3.png" Skica Kreiranje kviza" width="600">
</p>
<p align="left">Slika 20. Skica za odabir kategorije</p>



## 2.4. Specifikacija slučaja korištenja "Praćenje uspjeha igrača"
Autor: Andrej Pavešić <br>

Naziv | Praćenje uspjeha igrača |
--- | --- |
Kratki opis | Korisnicima aplikacije bit će omogućen bodovni sistem za odgovaranje na pitanja, za svaki točan odgovor bit će dodijeljen određen broj bodova, a za svaki netočan bit će oduzet broj bodova. Važno je naglasiti kako je najmanji broj bodova 0 | 
Sudionici | Korisnici |
Okidači | Korisnik odgovara na pitanja prilikom igranja kviza | 
Preduvjet | Korisnik se mora prijaviti u aplikaciju i pokrenuti kviz odabirom kategorije i načina igre |
Stanje sustava nakon uspješnog izvršenja | Korisnik tijekom igranja vidi na ekranu svoj trenutni broj bodova, a kada igra završi vidi svoj konačan broj bodova |
Iznimke | 1. Korisnik napušta kviz prije završetka. <br> 2. Tehnički problemi prekidaju igru (npr. gubitak internetske veze). |
Standardni procesi | [A] <br> (1) Korisnik pokreće kviz odabirom kategorije i načina igre.<br> (2) Sustav prikazuje pitanja jedno po jedno.<br> (3) Korisnik odgovara na pitanja.<br> (4) Sustav odmah ažurira bodove na temelju točnih i netočnih odgovora.<br> (5) Nakon završetka kviza, korisniku se prikazuje ukupan broj bodova i statistika uspješnosti.<br> (6) Rezultati se pohranjuju u bazu podataka. |
Alternativni procesi | [A] <br> (1) Korisnik napušta kviz prije završetka.<br> (2) Sustav sprema trenutni broj bodova kao privremeni rezultat.<br> (3) Korisnik može ponovno pokrenuti kviz od početka. <br> [B] <br> (1) Gubitak internetske veze tijekom igranja.<br> (2) Sustav prikazuje poruku: *"Veza je prekinuta. Pokušavamo ponovno povezivanje."* <br> (3) Ako veza nije uspostavljena unutar određenog vremena, sustav pohranjuje privremene rezultate lokalno.<br> [C] <br> (1) Korisnik pokušava igrati kviz, ali baza pitanja nije dostupna.<br> (2) Sustav prikazuje poruku: *"Trenutno nije moguće igrati kviz zbog tehničkih problema. Pokušajte kasnije."* <br> [D] <br> (1) Korisnik pokušava prijeći ispod minimalnog broja bodova.<br> (2) Sustav sprječava bodovanje ispod nule i prikazuje poruku: *"Minimalan broj bodova je 0."*<br> 


### 2.1.1. ERA dijagram

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ERAUser.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 21. ERA dijagram za praćenje uspjeha igrača</p>


### 2.1.2. Dijagram klasa

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramScore.png" alt="Dijagram klasa za pracenje uspjeha" width="500">
</p>
<p align="left">Slika 22. Dijagram klasa za praćenje uspjeha igrača</p>


Ovaj dijagram klasa prikazuje sustav za praćenje uspjeha igrača u aplikaciji Quizify. Središnja uloga pripada klasi Korisnik, koja predstavlja sudionika kviza. Korisnik posjeduje atribute poput korisničkog imena i trenutnog broja bodova te ima mogućnost prijave u sustav, pokretanja kviza i prekida igre. Korisnik može sudjelovati u jednom ili više kvizova tijekom korištenja aplikacije.

Klasa Kviz upravlja cjelokupnim procesom igranja. Svaki kviz sastoji se od liste pitanja i atributa za praćenje trenutnih bodova igrača. Metode unutar ove klase omogućuju započinjanje igre, završavanje kviza i ažuriranje bodova na temelju točnih ili netočnih odgovora korisnika. Kviz je povezan s jednim korisnikom te sadrži više pitanja koja se prikazuju jedno po jedno tijekom igre.

Klasa Pitanje služi za definiranje pojedinačnih pitanja u kvizu. Svako pitanje ima tekst, listu mogućih odgovora i točan odgovor. Korištenjem metode za provjeru odgovora omogućuje se sustavu da ocijeni točnost korisničkog unosa. Pitanja su povezana s kvizom i mogu se ponovno koristiti u različitim igrama, čime se osigurava dinamičnost i raznovrsnost sadržaja.

Klasa Sustav predstavlja centralnu komponentu koja povezuje sve ostale klase. Ona upravlja procesima poput prikaza pitanja korisniku i ažuriranja statistike igrača nakon završetka kviza. Sustav komunicira s klasom Kviz kako bi prikazao trenutni napredak igre te s klasom BazaPodataka kako bi pohranio rezultate.

Klasa BazaPodataka osigurava pohranu i dohvaćanje podataka potrebnih za funkcioniranje sustava. Spremanjem rezultata korisnika nakon završenog kviza te dohvaćanjem pitanja na temelju zadane kategorije, ova klasa omogućuje glatko izvođenje svih funkcionalnosti aplikacije.

Relacije među klasama jasno odražavaju međusobnu povezanost korisnika, kviza, sustava i baze podataka. Korisnik je povezan s jednim ili više kvizova, svaki kviz se sastoji od više pitanja, dok sustav i baza podataka omogućuju nesmetano funkcioniranje aplikacije. Ovaj dijagram klasa pruža jasan pregled arhitekture sustava, ističući ključne komponente potrebne za praćenje uspjeha igrača.

### 2.1.3. Dijagram slijeda

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequencePracenjeUspjeha.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 23. Dijagram slijeda za praćenje uspjeha igrača</p>

Ovaj dijagram slijeda prikazuje proces praćenja uspjeha igrača u aplikaciji Quizify tijekom igranja kviza. Dijagram detaljno opisuje interakciju između korisnika, sustava i baze podataka od pokretanja kviza do završetka i spremanja rezultata.

Proces započinje kada korisnik pokrene kviz. Sustav šalje zahtjev prema bazi podataka za dohvaćanje potrebnih pitanja vezanih za odabranu kategoriju ili način igre. Nakon što baza podataka vrati popis pitanja, sustav prikazuje prvo pitanje korisniku.

Tijekom kviza, korisnik odgovara na pitanja. Sustav obrađuje svaki odgovor u petlji (loop) i određuje hoće li se bodovi dodati ili oduzeti na temelju točnosti korisnikovog odgovora. Ako je odgovor točan, bodovi se dodaju, dok se za netočan odgovor bodovi oduzimaju, uz ograničenje da bodovi ne mogu pasti ispod nule. Svaki put nakon ažuriranja bodova, korisniku se prikazuje trenutni rezultat.

Nakon što korisnik završi kviz, sustav prikazuje konačne bodove i šalje zahtjev prema bazi podataka za spremanje rezultata. Baza podataka potvrđuje spremanje rezultata, čime se proces završava.

Dijagram također obrađuje iznimke poput oduzimanja bodova ispod nule i osigurava da sustav pravilno prikaže trenutni rezultat. Struktura ovog dijagrama jasno ilustrira kako aplikacija upravlja procesom bodovanja i pohrane rezultata, omogućujući korisnicima transparentnost i uvid u njihov napredak tijekom kviza.

### 2.1.4. Skica ekrana

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaTrenutniBodovi.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 24. Skica ekrana za praćenje uspjeha igrača</p>

## 2.5. Specifikacija slučaja korištenja "Prikaz tablice uspješnosti"
Autor: Andrej Pavešić

Naziv | Prikaz tablice uspješnosti |
--- | --- |
Kratki opis | Unutar aplikacije biti će opcija da se korisnicima prikaže tablica sa trenutno 10 najboljih igrača odnosno 10 igrača koji imaju najveći broj bodova | 
Sudionici | Korisnici |
Okidači | Korisnik odabire prikaz tablice uspješnosti ("leaderboard") | 
Preduvjet | Korisnik se mora prijaviti u aplikaciju i pritisnuti na gumb Leaderboard |
Stanje sustava nakon uspješnog izvršenja | Korisnik može vidjeti 10 igrača sa najvećim brojem bodova |
Iznimke | 1. Nema dovoljno igrača za popunjavanje tablice. <br> 2. Tehnički problemi s bazom podataka sprječavaju dohvat rezultata. |
Standardni procesi | [A] <br> (1) Korisnik odabire opciju za prikaz tablice uspješnosti. <br> (2) Sustav šalje upit prema bazi podataka za dohvat 10 igrača s najvećim brojem bodova. <br> (3) Sustav prikazuje tablicu s 10 najboljih igrača poredanih silazno prema broju bodova. <br> (4) Korisnik može pregledati informacije o igračima, poput njihovog korisničkog imena i ukupnog broja bodova. |
Alternativni procesi | [A] <br> (1) Nema dovoljno igrača za popunjavanje svih 10 mjesta na tablici. <br> (2) Sustav prikazuje poruku: *"Nema dovoljno igrača za popunjavanje cijele tablice, prikazani su dostupni igrači."* <br> (3) Prikazuju se rezultati svih dostupnih igrača. <br> [B] <br> (1) Tehnički problemi sprječavaju dohvat podataka iz baze. <br> (2) Sustav prikazuje poruku: *"Trenutno nije moguće dohvatiti podatke. Molimo pokušajte kasnije."* <br> [C] <br> (1) Korisnik pritisne gumb Leaderboard, ali baza podataka je prazna. <br> (2) Sustav prikazuje poruku: *"Još nema dostupnih rezultata. Budite prvi koji će se upisati na tablicu!"* <br>


### 2.5.1. ERA dijagram
<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ERAUser.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 25. ERA dijagram za prikaz tablice uspješnosti</p>

### 2.5.2. Dijagram klasa

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramLeaderboard.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 26. Dijagram klasa za prikaz tablice uspješnosti</p>

Ovaj dijagram klasa prikazuje strukturu sustava za funkcionalnost prikaza tablice uspješnosti (leaderboard) u aplikaciji Quizify. Dijagram uključuje ključne klase i njihove međusobne odnose kako bi se omogućilo dohvaćanje i prikaz najboljih igrača s najvećim brojem bodova.

Klasa Korisnik predstavlja entitet korisnika aplikacije. Korisnik ima atribute poput korisničkog imena i trenutnog broja bodova. Također, korisnik ima metode za prijavu u sustav i pregled tablice uspješnosti. Ova klasa omogućuje korisniku interakciju sa sustavom i pristup leaderboardu.

Klasa Sustav upravlja procesom prikaza tablice uspješnosti. Ima metode za dohvaćanje najboljih igrača iz baze podataka i prikaz liste igrača u aplikaciji. Sustav služi kao posrednik između korisnika i baze podataka, omogućujući transparentnu komunikaciju i pravilno funkcioniranje aplikacije.

Klasa Igrač predstavlja pojedinačnog sudionika na leaderboardu. Sadrži atribute poput korisničkog imena i broja bodova te metode za dohvaćanje tih informacija. Ova klasa služi za prikaz podataka o igračima u tablici uspješnosti.

Klasa BazaPodataka omogućuje dohvaćanje podataka o najboljim igračima. Metoda dohvatiNajboljih10() vraća listu deset igrača s najvećim brojem bodova, koja se koristi za popunjavanje leaderboarda.

Relacije između klasa jasno definiraju međusobne povezanosti. Jedan korisnik je povezan sa sustavom, dok sustav komunicira s bazom podataka kako bi dobio listu igrača. Baza podataka sadrži informacije o više igrača, a svaki igrač predstavlja pojedinačni zapis u leaderboardu. Ovaj dizajn osigurava pravilno funkcioniranje sustava za prikaz tablice uspješnosti i omogućuje korisnicima pregled rezultata u aplikaciji.

### 2.5.3. Dijagram slijeda

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceLeaderboard.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 27. Dijagram slijeda za prikaz tablice uspješnosti</p>

Ovaj dijagram slijeda prikazuje proces prikaza tablice uspješnosti (leaderboard) u aplikaciji Quizify. Proces započinje kada korisnik odabere opciju Leaderboard unutar aplikacije. Ova akcija šalje zahtjev sustavu Quizify za dohvaćanje podataka o najboljim igračima. Sustav tada pokreće komunikaciju s bazom podataka kako bi prikupio potrebne informacije.

Nakon što baza podataka primi zahtjev od sustava, obrađuje ga i vraća listu s podacima o deset igrača s najvećim brojem bodova. Ovi podaci uključuju korisnička imena i bodove igrača. Kada sustav dobije povratnu informaciju od baze podataka, obrađuje primljene podatke i prikazuje korisniku tablicu rangiranja s top 10 igrača.

Dijagram jasno prikazuje tri glavna koraka u ovom procesu. Prvi korak uključuje interakciju korisnika s aplikacijom odabirom opcije za prikaz tablice uspješnosti. U drugom koraku sustav šalje zahtjev prema bazi podataka i dobiva povratne informacije s potrebnim podacima. U završnom koraku sustav koristi te podatke kako bi korisniku prikazao tablicu rangiranja. Ovaj proces omogućuje korisnicima brz i jednostavan pregled najboljih igrača u aplikaciji, osiguravajući pravilno dohvaćanje i prikaz relevantnih informacija.

### 2.5.4. Skica ekrana

<p>
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaLeaderboard.png" alt="ERAUser" width="500">
</p>
<p align="left">Slika 28. Skica ekrana za prikaz tablice uspješnosti</p>

## 2.6. Specifikacija slučaja korištenja "Prikaz uspjeha po kategoriji"
Autor: Karlo Mišić<br>
Naziv | Prikaz uspjeha po kategoriji |
--- | --- |
Kratki opis | Korisnici mogu unutar aplikacije pregledati svoj uspjeh po svakoj kategoriji. Prikaz uključuje dodatne informacije, poput najčešće odgovorenih pitanja i postotka točnih odgovora, prikazanih u grafičkom obliku. |
Sudionici | Korisnici |
Okidači | Korisnik pristupa funkciji prikaza uspjeha po kategorijama. |
Preduvjet | Korisnik je prijavljen u sustav i sudjelovao je u kvizovima. |
Stanje sustava nakon uspješnog izvršenja | Sustav prikazuje korisniku grafički prikaz uspjeha po kategorijama, uključujući dodatne informacije o najčešće odgovorenih pitanjima i postotku točnih odgovora. |
Iznimke | Korisnik još nije sudjelovao u kvizovima ili sustav nema dovoljno podataka za generiranje statistike. |
Stanje sustava nakon pojave iznimke | Sustav obavještava korisnika da nema dovoljno podataka za generiranje statistike i nudi povratak na početni izbornik. |
Standardni procesi | (1) Korisnik odabire funkciju za prikaz uspjeha po kategorijama.<br> (2) Sustav prikazuje popis kategorija i pripadajuće podatke o uspjehu korisnika.<br> (3) Sustav generira grafički prikaz uspjeha za svaku kategoriju.<br> (4) Sustav prikazuje informacije o najčešće odgovorenim pitanjima i postotku točnih odgovora. |
Alternativni procesi | (A) Nema dovoljno podataka:<br> 1-2. Kao u standardnom procesu.<br> 3'. Sustav prikazuje obavijest o nedostatku podataka i nudi povratak na izbornik.|

### 2.6.1. ERA dijagram

<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Kategorije.png" alt="Slika 19. ERA dijagram kategorije" width="600">
</p>
<p align="left">Slika 29. ERA dijagram za prikaz uspjeha po kategoriji</p>


### 2.6.2. Dijagram klasa
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramPrikazUspjehaPoKategoriji.jpg" alt="Slika 20. Dijagram klasa" width="600">
</p>
<p align="left">Slika 30. Dijagram klasa za prikaz uspjeha po kategoriji</p>

Dijagram klasa prikazuje strukturu sustava za prikaz uspjeha korisnika po kategorijama. Korisnik se prijavljuje u sustav i odabire funkciju za prikaz uspjeha. Sustav upravlja procesom, dohvaća podatke iz BazaPodataka, generira grafičke prikaze i prikazuje ih korisniku. Kategorija predstavlja grupe pitanja, dok Statistika sadrži podatke o postotku točnih odgovora i najčešće dogovaranim pitanjima za svaku kategoriju. GrafickiPrikaz koristi te podatke za vizualizaciju uspjeha korisnika. BazaPodataka pohranjuje informacije o kategorijama i statistikama te omogućuje dohvaćanje i provjeru podataka.

### 2.6.3. Dijagram slijeda
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceDiagramPrikazUspjehaPoKategoriji.jpg" alt="Slika 21. Dijagram slijeda" width="600">
</p>
<p align="left">Slika 31. Dijagram slijeda za prikaz uspjeha po kategoriji</p>

Dijagram slijeda prikazuje proces prikaza uspjeha korisnika po kategorijama. Korisnik se prijavljuje u sustav i odabire funkciju za prikaz uspjeha po kategorijama. Sustav provjerava je li korisnik sudjelovao u kvizovima. Ako podaci ne postoje, sustav obavještava korisnika da nema dovoljno podataka i nudi povratak na početni izbornik. Ako podaci postoje, sustav dohvaća osnovne podatke o uspjehu iz baze podataka. Sustav prikazuje korisniku popis kategorija s pripadajućim osnovnim statistikama. Zatim za svaku kategoriju sustav dohvaća detaljne podatke o uspjehu, uključujući postotak točnih odgovora i najčešće odgovarana pitanja. Na temelju tih podataka sustav generira grafički prikaz i prikazuje ga korisniku. Proces završava prikazom svih relevantnih informacija o uspjehu korisnika po kategorijama.

### 2.6.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Statistika.PNG" alt="Slika 22. Skica prikaz uspjeha korisnika" width="600">
</p>
<p align="left">Slika 32. Skica ekrana za prikaz uspjeha po kategoriji</p>


## 2.7. Specifikacija slučaja korištenja "Sudjelovanje u kvizu"
Autor: Patrik Klarić <br>

Naziv | Sudjelovanje u kvizu |
--- | --- |
Kratki opis | Korisnici mogu sudjelovati u kvizu odabirom načina igre, kategorija pitanja i težine. Nakon što pokrenu kviz, sustav prikazuje pitanja i prati odgovore kako bi izračunao ukupne bodove. | 
Sudionici | Korisnici |
Okidači | Korisnik pokreće novu igru putem glavnog izbornika aplikacije. | 
Preduvjet | Korisnik mora biti prijavljen u sustav i baza pitanja mora biti dostupna. |
Stanje sustava nakon uspješnog izvršenja | Korisnik završava kviz i pregledava rezultate, uključujući bodove i točne odgovore. |
Iznimke | 1. Nema dostupnih pitanja za kreirani kviz.  <br> 2. Korisnik napušta kviz prije završetka. |
Stanje sustava nakon iznimke | 1. Sustav prikazuje poruku da pitanja nisu dostupna i nudi povratak na izbornik. <br> 2. Sustav sprema privremeni rezultat i nudi mogućnost ponovnog pokretanja kviza. |
Standardni procesi | 1) Korisnik odabire opciju za novu igru. <br> (2) Sustav prikazuje postavke kviza. <br> (3) Korisnik potvrđuje odabir. <br> (4) Sustav prikazuje pitanja i ažurira bodove prema odgovorima. <br> (5) Sustav prikazuje konačne rezultate i bilježi ih u bazu podataka. |
Alternativni procesi | [A] Nema dostupnih pitanja <br> (1-3) Kao u standardnom procesu.<br> (4) Sustav prikazuje poruku o nedostupnosti pitanja.<br> [B]  Korisnik napušta kviz: <br> (1-3) Kao u standardnom procesu. <br> (4) Sustav ispituje korisnika je li siguran i ukoliko je korisnik siguran zatvara igru i ne bilježi rezultat.

### 2.7.1. ERA dijagram
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/PokretanjeKviza.png" alt="ERA diagram" width="600">
</p>
<p align="left">Slika 33. ERA dijagram za sudjelovanje u kvizu</p>

### 2.7.2. Dijagram klasa
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramSudjelovanjeUkvizu.png" alt="Diagram klasa Sudjelovanje u kvizu" width="600">
</p>
<p align="left">Slika 34. Dijagram klasa za sudjelovanje u kvizu</p>
Ovaj dijagram klasa prikazuje model sudjelovanja u kvizu. Korisnik može pokrenuti kviz i odabrati postavke poput kategorije, načina igre i težine. Sustav validira odabire korisnika, kreira kviz i pokreće igru. Kviz sadrži metodu za izračunavanje rezultata na temelju odgovora korisnika. Pitanja i odgovori modelirani su kroz klase Pitanje i Odgovor, dok BazaPodataka osigurava dohvaćanje pitanja i spremanje rezultata. Klasa Leaderboard omogućava prikaz najboljih igrača u sustavu.
<br>

### 2.7.3. Dijagram slijeda
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceDiagramSudjelovanjeUKvizu.png" alt="Diagram slijeda Sudjelovanje u kvizu" width="600">
</p>
<p align="left">Slika 35. Dijagram slijeda za sudjelovanje u kvizu</p>
Korisnik pokreće novu igru, a sustav provjerava dostupnost pitanja u bazi. Ako pitanja nisu dostupna, sustav dohvaća pitanja putem API-ja i sprema ih u bazu. Nakon toga korisniku se prikazuju postavke kviza, a korisnik potvrđuje izbor. Tijekom kviza, sustav iterativno prikazuje pitanja, bilježi korisničke odgovore i ažurira bodove. Po završetku, sustav prikazuje konačne rezultate korisniku i pohranjuje ih u bazu.

### 2.7.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaSudjelovanjeUKvizu1.png" alt="Slika 11. Skica Sudjelovanje u kvizu" width="600">
</p>
<p align="left">Slika 36. Skica ekrana za odabrane postavke igre</p>
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaSudjelovanjeUKvizu2.png" alt= "Skica Sudjelovanje u kvizu" width="600">
</p>
<p align="left">Slika 37. Skica ekrana za sudjelovanje u kvizu</p>



## 2.8. Specifikacija slučaja korištenja "Nagrade za postignuća"
Autor: Patrik Klarić <br>

Naziv | Nagrade za postignuća |
--- | --- |
Kratki opis | Sustav automatski dodjeljuje iskustvene bodove (XP) korisnicima za točne odgovore i oduzima bodove za netočne. Teža pitanja donose više bodova, a ukupni napredak korisnika prikazuje se grafički. | 
Sudionici | Korisnici |
Okidači | Korisnik završava kviz i sustav obrađuje rezultate. | 
Preduvjet | Korisnik je sudjelovao u kvizu i odgovarao na pitanja. |
Stanje sustava nakon uspješnog izvršenja | Sustav dodjeljuje bodove, ažurira ukupan broj bodova i prikazuje korisniku obavijest o nagradama.|
Iznimke | 1. Sustav ne može izračunati bodove zbog nedostupnih rezultata.  <br> 2.  Greška u pravilima bodovanja. |
Stanje sustava nakon iznimke | 1. Sustav prikazuje obavijest o grešci i bilježi problem za administraciju. <br> 2. Sustav privremeno koristi prethodnu bodovnu logiku dok se greška ne ispravi. |
Standardni procesi | (1) Korisnik završi kviz. <br> (2) Sustav obrađuje rezultate i izračunava bodove. <br> (3) Sustav dodjeljuje bodove za točne odgovore i oduzima za netočne. <br> (4) Sustav prikazuje ažurirani ukupan broj bodova i grafički prikaz napretka. |
Alternativni procesi | [A] Greška pri obračunu bodova: <br> (1-3) Kao u standardnom procesu.<br> (4) Sustav prikazuje poruku: "Došlo je do greške pri obračunu bodova. Rezultati su privremeni."

### 2.8.1. ERA dijagram
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/Nagrade.png" alt="ERA diagram" width="600">
</p>
<p align="left">Slika 38. ERA dijagram za nagrade za postignuća</p>

### 2.8.2. Dijagram klasa
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramNagradeZaPostignuća.png" alt="Diagram klasa Nagrade za Postignuća" width="600">
</p>
<p align="left">Slika 39. Dijagram klasa za nagrade za postignuća</p>
Ovaj dijagram klasa opisuje sustav za nagrađivanje korisnika na temelju njihovih postignuća u kvizu. Korisnik ima mogućnost pregleda napretka i povijesti svojih kvizova. Sustav dodjeljuje bodove korisnicima i ažurira njihovu statistiku. Kviz izračunava bodove za točne i netočne odgovore te prikazuje konačne rezultate. Statistika pohranjuje ukupni broj bodova, povijest kvizova i generira grafički prikaz korisnikovog napretka. Klase Pitanje i Odgovor osiguravaju validaciju odgovora, dok Kviz sadrži metodu za izračun bodova.
<br>

### 2.8.3. Dijagram slijeda
<p align = "left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceDiagramNagradeZaPostignuća.png" alt="Diagram slijeda Nagrade za postignuća" width="600">
</p>
<p align="left">Slika 40. Dijagram slijeda za nagrade za postignuća</p>
Nakon što korisnik završi kviz, sustav izračunava bodove na temelju točnih i netočnih odgovora. Ako su bodovi uspješno izračunati, sustav dodjeljuje i oduzima bodove te korisniku prikazuje ažurirani broj bodova i grafički prikaz napretka. Bodovi se zatim spremaju u bazu. U slučaju greške pri obračunu bodova, korisniku se prikazuje poruka o grešci s uputom za ponovni pokušaj.

### 2.8.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SkicaNagradeZaPostignuća.png"  alt= "Skica Sudjelovanje u kvizu" width="600">
</p>
<p align="left">Slika 41. Skica ekrana za rezultate kviza</p>

## 2.9. Specifikacija slučaja korištenja "Kreiranje baze pitanja"
Autor: Karlo Mišić<br>
Naziv | Kreiranje baze pitanja putem API-ja |
--- | --- |
Kratki opis | Sustav automatski povlači pitanja iz vanjskog API-ja ([Open Trivia Database](https://opentdb.com/api.php?amount=10)) i pohranjuje ih u lokalnu bazu podataka kako bi ih koristio u kreiranju kvizova i pitanja. |
Sudionici | Sustav |
Okidači | Sustav pokreće funkciju povlačenja pitanja iz API-ja prema zadanom rasporedu ili korisničkoj naredbi. |
Preduvjet | API je dostupan i sustav ima pristup internetu. |
Stanje sustava nakon uspješnog izvršenja | Sustav je uspješno povukao pitanja iz API-ja i pohranio ih u lokalnu bazu podataka. Pitanja su dostupna za korištenje u kvizovima. |
Iznimke | 1. API nije dostupan. <br> 2. Povučeni podaci nisu valjani (npr. neispravan format). |
Stanje sustava nakon pojave iznimke | 1. Sustav prikazuje poruku o grešci i bilježi problem za administraciju. <br> 2. Sustav koristi postojeću bazu pitanja dok se problem ne riješi. |
Standardni procesi | (1) Sustav šalje zahtjev prema API-ju za preuzimanje pitanja.<br> (2) API vraća podatke o pitanjima.<br> (3) Sustav validira povučene podatke.<br> |
Alternativni procesi | (A) API nije dostupan:<br> 1. Sustav bilježi grešku i prikazuje obavijest.<br> 2. Sustav koristi postojeću bazu pitanja dok se API ponovno ne učini dostupnim. |

### 2.9.1. ERA dijagram
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/KreiranjeBazePitanja.png" alt="Slika 23. ERA dijagram" width="600">
</p>
<p align="left">Slika 42. ERA dijagram za kreiranje baze pitanja</p>

### 2.9.2. Dijagram klasa
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/ClassDiagramKreiranjeBazePitanja.jpg" alt="Slika 24. Dijagram klasa kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 43. Dijagram klasa za kreiranje baze pitanja</p>

Dijagram klasa prikazuje strukturu sustava za prikaz uspjeha korisnika po kategorijama. Korisnik se prijavljuje u sustav i odabire funkciju za prikaz uspjeha. Sustav upravlja procesom, dohvaća podatke iz BazaPodataka, generira grafičke prikaze i prikazuje ih korisniku. Kategorija predstavlja grupe pitanja, dok Statistika sadrži podatke o postotku točnih odgovora i najčešće dogovaranim pitanjima za svaku kategoriju. GrafickiPrikaz koristi te podatke za vizualizaciju uspjeha korisnika. BazaPodataka pohranjuje informacije o kategorijama i statistikama te omogućuje dohvaćanje i provjeru podataka.

### 2.9.3. Dijagram slijeda
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/SequenceDiagramKreiranjeBazePitanja.jpg" alt="Slika 25. Dijagram slijeda kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 44. Dijagram slijeda za kreiranje baze pitanja</p>

Dijagram slijeda prikazuje kako korisnik inicira proces povlačenja pitanja putem sustava. Korisnik pokreće funkciju povlačenja pitanja ili sustav automatski pokreće proces prema zadanom rasporedu. Sustav šalje zahtjev vanjskom API-ju za dohvaćanje pitanja. Ako API nije dostupan, sustav bilježi grešku, obavještava korisnika o problemu i koristi pitanja iz lokalne baze kako bi osigurao kontinuitet rada. Ako API vrati podatke, sustav provjerava njihovu valjanost. Nevaljani podaci se ignoriraju, dok se valjani podaci kombiniraju s postojećim pitanjima iz lokalne baze.

### 2.9.4. Skica ekrana
<p align="left">
<img src="https://github.com/foivz/rpp24-kmisic22-pklaric22-apavesic22/blob/master/Documentation/KreirajPitanje.png" alt="Slika 26. Skica kreiranje baze pitanja" width="600">
</p>
<p align="left">Slika 45. Skica ekrana za kreiranje baze pitanja</p>