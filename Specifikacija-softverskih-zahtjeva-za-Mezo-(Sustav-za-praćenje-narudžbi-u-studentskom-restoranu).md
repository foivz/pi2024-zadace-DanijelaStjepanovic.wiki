> * Kolegij: Programsko inženjerstvo
> * Akademska godina: 2023./2024.
> * Autor: Danijela Stjepanović
> * Datum: 22.3.2024.

# 1. UVOD
## 1.1. Svrha
Ovaj dokument pruža specifikacije softverskih zahtjeva za softver dizajniran za temeljito praćenje preferencija i povratnih informacija studenata. Svrha je stalno poboljšavati uslugu i ponudu hrane. Ciljana publika za ovu specifikaciju uključuje pojedince odgovorne za razvoj, implementaciju i korištenje sustava. To uključuje programere, njihove nadređene, upravu studentskog restorana, kao i osoblje i studente koji koriste usluge restorana. Ovaj dokument će pružiti sve bitne informacije o zahtjevima sustava, funkcionalnosti i očekivanjima. Također će pružiti sveobuhvatan pregled za buduće faze razvoja i implementacije.
## 1.2. Opseg
Studentski restoran koristit će potpuno novo softversko rješenje kako bi povećao zadovoljstvo studenata ponuđenim obrocima. Funkcije koje obavlja sustav uključuju preferencije studenata i povratne informacije o jelima (recenzije) će se nadzirati, što će omogućiti studentima da recenziraju obroke i dobiju poklon bodove za svoje recenzije. Voditelji menze bit će automatski obaviješteni o lošim ocjenama obroka. Aplikacija će omogućiti naručivanje u susjednom restoranu à la carte kako bi se smanjilo vrijeme čekanja i pratio status narudžbe(vidi Tablicu 1.). 

|Status|
|-|
|Narudžba zadana|
|U obradi|
|Jelo pripremljeno|
|Posluženo|

_Tablica 1. Mogući prikazi statusa narudžbe studenta_

Nalozi zaposlenika će se bilježiti i povezivati ​​sa studentskim iskaznicama. Sustav će definirati jelovnik (vidi tablicu 3.) restorana pod prisustvom osoblja i dopustiti samo narudžbe cijelih obroka (vidi Tablicu 2.), uz provjeru studentskih prava putem ISSP-a.

|Stavke menija|
|-|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|

_Tablica 2. Nužne stavke menija cijelog obroka_

Očekuje se da će sustav donijeti poboljšanje kvalitete usluge i hrane u studentskom restoranu, smanjenje vremena čekanja za studente tijekom vršnih sati u menzi, poticanje većeg angažmana studenata u pregledu obroka, praćenje preferencija studenata kako bi se izvršile potrebne prilagodbe jelovnika i nastojeći povećati zadovoljstvo studenata jelima koja nudi restoran.

|1.|2.|Vege|
|-------------|---------------|----------------|
|Krem juha od šparoga|Juha od kosti|Krem juha od šparoga|
|Faširanac|Juneći odrezak|Šampinjoni zapečeni sa sirom|
|Krpice sa zeljem|Njoki||
|Salata od cikle|Zelena salata|Salata od mrkve|
|Voće|Puding - vanilija|Voće|

_Tablica 3. Primjer obroka_

## 1.3. Definicije, akronimi i skraćenice
* SCVZ - Studentski centar u Varaždinu; Institucija koja upravlja studentskim restoranom.
* ISSP - Informacijski Sustav Studentskih Prava; Sustav provjeren studentskih prava.
* À la carte - Studentski restoran; Restoran pokraj menze u vlasništvu SCVZ.
* Recenzija - Studentska kritička procjena ili osvrt na obrok nakon što ga konzumira.
* Poklon bon - Kupon koji se može zamjeniti za besplatan obrak u menzi.

## 1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2. Dokument opisa problemske domene 
3. AAI Edu Available: https://moj.aaiedu.hr 
4. Popis jela Available: https://www.scvz.unizg.hr/jelovnik-varazdin/

## 1.5. Struktura dokumenta
U **poglavlju 2** pružamo detaljan pregled Mezo aplikacije, uključujući njegove interakcije sa korisnicima i ostalim sustavima, kako funkcijonira te glavne značajke koje bi korisnik očekivao u softverskom rješanju. Također su navedeni aspekti programske domene koji mogu ograničiti razvoj Mezo aplikacije.
**Poglavlje 3** označava specifične funkcijonalne zahtjeve Mezo aplikacije dovoljno detaljno za dizajnere i programere da počnu stvarati rješenja, kao i količinu realizacije.
U **poglavlju 4** navodimo zahtjeve koji utječu na izgled i vizualni prikaz završnog proizvoda, kao i upotrebljivost softvera sa bilo kojeg korisnika. Jako nam je važnost sigurnost korisnika pa ćemo i navesti standarde i propise kojega će se aplikacija Mezo pridržavati.
U **poglavlju 5** predstavljam vizualni prikaz interakcije korisnika s aplikacijom Mezo koja bi bila prva incijalna skica. Kao i sve, prvobitna slika ne mora se slagati sa završnim proizvodom.

# 2. OPĆENITI OPIS
## 2.1. Perspektiva proizvoda
Mezo je izmišljen kao softver uz pratnju već postojećeg većeg sustava koji koristi SCVZ radi upravljanja operacijama restorana. Iz tog razloga bit će potrebno da softver Mezo komunicira s različitim elementima već postojećeg većeg sustava, kao što je baza podataka koja sadrži sva moguća odobrena jela i bazu podataka za pohranu narudžbi i podataka studenata. Također će morati omogućiti pristup ISSP sustavu kako bi osigurali jednostavnu pohranu kupona nakon obavljenog broja recenzija hrane. Temeljem toga, Mezo ima neizravnu ovisnost prema AAI korisničkim računom zbog korisničkih podataka. Sustav bi mogao koristiti određene komunikacijske tehnologije kao PCP/IP kao također NFC tohnologiju za transakciju narudžbi ali nisu striktno nužne za ovo softversko rješenje.Iz tog razloga, odnos između nedređenim sustavom bi imao API pristup.

## 2.2. Funkcije proizvoda
Korisnici će od Mezo očekivati mogućnosti kao što su:
* jednostvano praćenje narudžbe
* primjetni utjecaj recenziranja obroka
* praćenje à la carte narudžbi
* ograničavanje jela sa najmanje pozitivnih recenzija
* pristup automatsko generiranom kuponu

## 2.3.Karakteristike proizvoda
Korisnici koji će koristiti softversko rješenje Mezo su studenti koji korist SCVZ restoran, zaposlenici menze, voditelji menze te tehničara sustava koji pregledava moguće tehničke poteškoće. Stoga možemo navesti tri korisničke uloge - _student_, _osoblje_ i _voditelj_. Svaki korisnik će se prvobitno prijaviti u sustav Mezo sa AAI korisničkim podacima. Uloga _voditelj_ će imati najvišu mogućnost nadogradnje i nadgledanja sustava, dok uloga _osoblje_ će imati pristup određenim dijelovima Mezo softverskog rješenja, kao što je "Promjeni status narudžbe" ili pregled recenzija jela koje je osoblje pripremilo. Samo se od voditelja i tehničara očekuje malo naprednija razina računalne i tehničke pismenosti zbog njihove veoma važne uloge.

## 2.4. Ograničenja
Jedino ograničenje skojim se softversko rješenje Mezo može susrećati jeste promjene zakonskih regulativa poput GDPR(Opća odredba o zaštiti podataka). Zbog toga svi korisnici sustava, psebice voditelji, imaju glavnu zadaću osigurati samo određenima pristup privatnim podacima. Na temelju navedene domene i karakteristika rješenja, moguće su prilagodbe s obzirom na postojeći sustav koji sadrži baze podataka koje imaju jako veliki utjecaj na Mezo softversko rješenje. Osim toga, moderni računalni hardver će biti više nego dovoljan da pokrene i u potpunosti omogući brzi rad softvera. Korisnik nije naveo nikakva ograničenja u pogledu metodologije, alata i tehnologije.

## 2.5. Pretpostavke i ovisnosti
Praćenje narudžbi studenata menze i njezin status je unaprijed definiran i nije podložan promjenama, ali mogućnost stvaranja recenzija ili dodavanje novih mogućnosti u softversko rješenje će biti podložan promjenama. Također su moguće promjene zakona o prehrani studenta koje se najavljuju godinu unaprijed, što neće stvarati nelagode prilikom izrade ili nadogradnje softverskog rješenja.

## 2.6. Ostalo

Nije potrebno navoditi dodatne aspekte.

# 3. FUNKCIONALNI ZAHTJEVI

|**Identifikator**|**FZ-1**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti korisnicima unos recenzije narudžbe kojeg su konzumirali.|
|**Obrazloženje**| Mezo će omogućiti korisnicima priliku recenzirati jelo koje su konzumirali pod predpostavkom da unaprijed nisu recenzirali taj obrok.|
|**Način provjere**|Student će moći dati recenziju za narudžbu koja je bila unutar poslijednjih 24 sata. Ocjenjivanje je temeljeno na skali od 1 do 5, pri čemu se ocjenjuje okus i količina hrane. Moguć je unos komentara. Zbog toga, voditelj menze ima uvid o kvaliteti obroka. |
|**Prioritet [1-5]**|1|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

[Skica se nalazi ovdje.](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/wiki/Specifikacija-softverskih-zahtjeva-za-Mezo-(Sustav-za-praćenje-narudžbi-u-studentskom-restoranu)#52-skica-zaslona-recenziranja-obroka-pizza-capricciosa)

|**Identifikator**|**FZ-2**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti studentu korištenje poklon bonova.|
|**Obrazloženje**|Mezo će omogućiti studentu da uz pomoć kupona plati svoju narudžbu. Temeljem toga, studentu će se smanjiti saldo kupona prilikom plaćanja narudžbe kuponima.|
|**Način provjere**|Nakon što student uspješno recenzira obroke, na Mezi će se generirati poklon bon koji se može iskoristiti na blagajni. Sustav će povlačiti podatke iz baze podataka studenata i time će se voditi evidencija iskorištenih i dobivenih kupona.|
|**Prioritet [1-5]**|1|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

[Skica se nalazi ovdje.](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/wiki/Specifikacija-softverskih-zahtjeva-za-Mezo-(Sustav-za-praćenje-narudžbi-u-studentskom-restoranu)#53-skica-zaslona-za-praćenje-korisnika-i-njegovih-kupona)

|**Identifikator**|**FZ-3**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti studentima stvaranje à la carte narudžbi kroz Mezo aplikaciju.|
|**Obrazloženje**|Mezo će omogućiti studentima naručivanje na aplikaciji umjesto na blagajni menze. Time bi se smanjilo čekanje tijekom kritičnih sati u menzi. Studenti će moći naručiti samo cijeli meni, bez izbacivanja ili dodavanja pojedinih stavki obroka.|
|**Način provjere**|Studentski dio aplikacije će prikazivati status narudžbe koji ima četiri faze: _narudžba zadana_, _u obradi_, _jelo pripremljeno_ i _posluženo_. Zaposlenici će moći evidentirati kojem studentu pripada koja narudžba uz pomoć identifikacijskog broja X-ice.|
|**Prioritet [1-5]**|2|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

|**Identifikator**|**FZ-4**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti studentima dodavanje narudžbi u košaricu. |
|**Obrazloženje**|Mezo će omogućiti studentima kratkotrajno zadržavanje narudžbe u košarici sve dok ne odluče obaviti transakciju.|
|**Način provjere**|Klikom na meniji, student ima opciju _"Dodaj u košaricu"_. Također, ako odluči kliknuti na _"Košaricu"_, može odabrati povećanje količine i nastaviti na transakciju.|
|**Prioritet [1-5]**|2|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

|**Identifikator**|**FZ-5**|
|-------------|---------------|
|**Zahtjev**|Sustav  će omogućiti zaposleniku prikaz kataloga dostupnih jela iz baze podataka odobrenih jela. |
|**Obrazloženje**|Iz baze podataka će se dohvatiti ponuda najuspješnije recenziranih obroka i na temelju toga će se definirati tri menija koji se sastoji od juhe, glavnog jela, prilog i desert.|
|**Način provjere**|Temeljem evidencije proteklih narudžbi, sustav će zapisati da je određeno jelo na stanju i da nije bilo u ponudi duži period.|
|**Prioritet [1-5]**|2|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

|**Identifikator**|**FZ-6**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti voditelju uvid u stanje u modulu za izvještavanje.|
|**Obrazloženje**|Mezo će pokazati evidentirane recenzije o nedavnim obrocima te koliko su popularna odrećena jela.|
|**Način provjere**|Modul za izvještavanje bi mogao pokazati brzinu pripreme jela. To može biti indikator da se neka jela mogu unaprijed pripremiti, prilagoditi ili u potpunosti izpaciti iz menija.|
|**Prioritet [1-5]**|1|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

|**Identifikator**|**FZ-7**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti prijavu korisnika u sustav.|
|**Obrazloženje**|Mezo će pružiti jednostavljno sučelje u kojemu će se studenti i zaposlenici prijaviti kako bi koristili softversko rješenje. Moguće su prijave s pomoću x-ice ili ručno na temelju JMBAG. No, ipak će najjednostavnija prijava biti preko AAI korisničkog računa.|
|**Način provjere**|Nakon unosa podataka i klikom na _"Dalje"_ , korisnika se vodi do stranice sa nedavnim recenzijama ili ponudom menija.|
|**Prioritet [1-5]**|1|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

[Skica se nalazi ovdje.](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/wiki/Specifikacija-softverskih-zahtjeva-za-Mezo-(Sustav-za-praćenje-narudžbi-u-studentskom-restoranu)#51-slika-zaslona-za-prijavu-u-sustav)

|**Identifikator**|**FZ-8**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti studentu praćenje najpopularnijih obroka za taj mjesec.|
|**Obrazloženje**|Studenti će imati priliku pratiti najpopularnija jela, stječući uvid u trenutne preferencije ostalih korisnika menze. Te im informacije mogu pomoći pri donošenju informiranih odluka o obroku i promicanju raznolikosti u njihovoj prehrani.|
|**Način provjere**|Na početnoj stranici aplikacije bit će prikazana lista najpopularnijih jela za taj mjesec, sortirana prema broju recenzija ili narudžbi. Studenti će moći kliknuti na svako jelo radi detaljnijih informacija.|
|**Prioritet [1-5]**|2|
|**Izvor**|Studentski centar Varaždin (SCVZ)|

|**Identifikator**|**FZ-9**|
|-------------|---------------|
|**Zahtjev**|Sustav će omogućiti voditelju uklanjanje menija iz odobrenih jela.|
|**Obrazloženje**|Zbog nedovoljnog broja ocjena koje su ispod dozvoljenog praga ocjene, zaposlenik će moći ukloniti meniji iz ponude pri čemu se studentu neće više prikazivati u Mezo softverskom rješenju.|
|**Način provjere**|Voditelj će imati pristup sučelju za uređivanje odobrenih jela. U njoj će biti omogućena opcija za uklanjanje pri čemu će se baza podataka ažurirati i pobrinuti da se meniji vise ne prikazuje studentima. |
|**Prioritet [1-5]**|2|
|**Izvor**|Studentski centar Varaždin (SCVZ)|


## 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:
* **FZ-1** - Sustav će omogućiti korisnicima unos recenzije narudžbe kojeg su konzumirali.
* **FZ-2** - Sustav će omogućiti korištenje poklon bonova.
* **FZ-6** - Sustav će omogućiti uvid u stanje u modulu za izvještavanje.
* **FZ-7** - Sustav će omogućiti prijavu korisnika u sustav.

U budućim verzijama sustava, ostali zahtjevi će biti dodani. Kao što su:

* **FZ-3** - Sustav će omogućiti studentima stvaranje à la carte narudžbi kroz Mezo aplikaciju.
* **FZ-4** - Sustav će omogućiti studentima dodavanje narudžbi u košaricu.
* **FZ-5** - Sustav  će omogućiti prikaz katalog dostupnih jela iz baze podataka odobrenih jela. 
* **FZ-8** - Sustav će omogućiti uklanjanje menija iz odobrenih jela.

# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1. Izgled softvera 
* **NFZ-1** - Sustav će koristiti korporativan stil 
* **NFZ-2** - Sustav će koristiti paletu boja sa brendom korisnika
* **NFZ-3** - Sustav će sadržavati moderan stil prepoznatljivog tipa

## 4.2. Sigurnost i privatnost 
* **NFZ-4** - Sustav će upotrebljavati podatke studenata i zaposlenih u skladu sa odredbama GDPR-a.

# 5. SKICE ZASLONA
## 5.1. Skica zaslona za Prijavu u sustav
![Slika 1. Skica zaslona za Prijavu u sustav](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/blob/master/Documentation/login%20page.png)

## 5.2. Skica zaslona recenziranja obroka Pizza Capricciosa
![Slika 2. Skica zaslona recenziranja obroka Pizza Capricciosa](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/blob/master/Documentation/Recenziranje.png)

## 5.3. Skica zaslona za praćenje korisnika i njegovih kupona
![Slika 3. Skica zaslona za praćenje korisnika i njegovih kupona](https://github.com/foivz/pi2024-zadace-DanijelaStjepanovic/blob/master/Documentation/Vidljivost%20korisnosti%20kupona.png)