# Uvod u informacione tehnologije 2026/2027

Univerzitet u Zenici · Politehnički fakultet · Softversko inženjerstvo
Vježbe za grupu A · stručnjak iz prakse Delaida Muminović

Ovdje se nalaze materijali i primjeri sa vježbi. Radite na svojoj GitHub grani; upute za projektnu zadaću i njena službena predaja nalaze se na Google Classroomu.

## Materijali

| Materijal | Šta sadrži |
| --- | --- |
| [Aktivnost za 10. sedmicu](AKTIVNOST%20-%20S10.pdf) | Upute za GitHub, Mini CV i početak rada na stranici |
| [Primjer portfolio stranice](Sedmica_10/Primjer/index.html) | HTML i prateći CSS za pregled u VS Codeu i browseru |
| [Arhiva materijala za 10. sedmicu](Sedmica10.zip) | Materijali za preuzimanje |

## Aktivnost 10: šta trebate uraditi

Pratite [PDF aktivnosti](AKTIVNOST%20-%20S10.pdf). Na narednim vježbama nastavljamo nadograđivati započetu stranicu.

1. **Napravite svoju granu**, npr. `dev_ime_prezime`. Ako ste granu već napravili, koristite postojeću; ne pravite novu za svaki commit.
2. **Mini CV:** u folder `Zadaca_2` postavite postojeći ili dorađeni CV, uključujući HTML, CSS i potrebne lokalne slike. Uklonite lične podatke koje ne želite podijeliti. Ako ste već objavili rad u drugom folderu, ne morate ga ponovo postavljati radi promjene naziva foldera.
3. **Početak Zadaće 3 – Hobi:** odaberite temu i naziv zamišljenog biznisa. U folderu `Zadaca_3` napravite HTML i CSS datoteke i povežite ih. Organizujte stranicu koristeći odgovarajuće elemente (`header`, `nav`, `main`, `section`, `footer`, `div`): napravite navigaciju, početnu ili hero sekciju i sekciju „O nama“, te predvidite prostor za usluge ili projekte, cjenovnik i kontakt. U CSS-u postavite osnovni raspored.
4. **Provjerite i objavite:** otvorite HTML u browseru, provjerite da se CSS učitava i da navigacijski linkovi vode na odgovarajuće sekcije. Napravite commit i objavite izmjene na svojoj grani.

Ovo je početak rada, a potpuni zahtjevi Zadaće 3 nalaze se u njenom originalnom tekstu na Classroomu. Ova aktivnost ne mijenja te zahtjeve ni kriterije ocjenjivanja.

## GitHub: korak po korak

**Potrebno:** Git, VS Code, GitHub račun i pristup ovom repozitoriju. Ako nemate pristup ili zapne prijava, javite se asistentici.

### 1. Preuzmite i otvorite repozitorij

Ako ga već imate na računaru, otvorite postojeći folder u VS Codeu i nastavite sa svojom granom. Inače, u VS Codeu izaberite **Git: Clone**, unesite adresu ispod, odaberite gdje ćete ga sačuvati i otvorite preuzeti folder:

```text
https://github.com/delaidam/UUIT-Vjezbe-2026-27.git
```

Isto se može uraditi u terminalu:

```bash
git clone https://github.com/delaidam/UUIT-Vjezbe-2026-27.git
cd UUIT-Vjezbe-2026-27
```

### 2. Napravite ili otvorite svoju granu

U donjem lijevom uglu VS Codea kliknite na ime grane, odaberite **Create new branch** i upišite `dev_ime_prezime` sa svojim imenom. Ako već imate granu, odaberite je s liste.

Za novu granu iz ažurnog `main`-a, alternativa u terminalu je:

```bash
git switch main
git pull origin main
git switch -c dev_ime_prezime
```

Zamijenite `ime_prezime` svojim podacima u nazivu grane. Ako Git prijavi lokalne izmjene ili konflikt, nemojte ih brisati: sačuvajte svoj rad i javite se za pomoć.

### 3. Dodajte i provjerite rad

Na svojoj grani kreirajte `Zadaca_2` i `Zadaca_3` i u njih smjestite datoteke opisane u aktivnosti. Primjer rasporeda vašeg rada:

```text
Zadaca_2/
  index.html
  stilovi.css
Zadaca_3/
  index.html
  stilovi.css
```

Nazivi HTML i CSS datoteka mogu biti drugačiji; važno je da se putanje u HTML-u podudaraju sa stvarnim nazivima. Ako koristite slike, dodajte i njih. Primjer u `Sedmica_10/Primjer/` služi za pregled i učenje; svoj rad smjestite u zasebne foldere.

### 4. Sačuvajte i objavite izmjene

U VS Codeu otvorite **Source Control**, pregledajte izmijenjene datoteke, dodajte ih pomoću **+**, upišite kratku poruku i odaberite **Commit**. Zatim kliknite **Publish Branch** ili **Sync Changes / Push** ako je grana već objavljena. Prijavite se na GitHub ako VS Code to zatraži.

U terminalu, dok ste u folderu repozitorija i na svojoj grani:

```bash
git status
git add Zadaca_2 Zadaca_3
git commit -m "Aktivnost 10: CV i pocetak projekta"
git push -u origin dev_ime_prezime
```

U naredbi za `push` upišite stvarni naziv svoje grane. Ako trenutno objavljujete samo jedan folder, navedite samo njega u `git add`; drugi dodajte kada bude spreman. Kod narednih izmjena postupak je isti: sačuvajte datoteke, pregledajte izmjene, napravite commit i `push`.

### 5. Provjerite na GitHubu

Na stranici repozitorija iz padajućeg menija grana izaberite **svoju granu**. Otvorite foldere i provjerite da su HTML, CSS i eventualne slike zaista prisutni. Ne mijenjajte tuđi rad ni nastavne primjere na glavnoj grani.

**Važno:** grane u zajedničkom repozitoriju nisu privatne: drugi saradnici mogu vidjeti sadržaj. Ne objavljujte lozinke, privatne adrese, brojeve telefona ili druge podatke koje ne želite dijeliti. Upotrijebite izmišljene podatke ako je potrebno.

## Pitanja i predaja

Za pitanja pišite na **delaida.muminovic@unze.ba**. GitHub koristimo za praćenje rada i vježbanje saradnje; službena predaja i ocjenjivanje projektnih zadaća ostaju u Google Classroomu.
