# 1. Uvod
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

