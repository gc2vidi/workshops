# Byg et webkort og et dashboard

Indtil nu har vi brugt AI til at arbejde **i** GC2. I dette sidste modul lader vi agenten bygge noget **oven på** GC2: en lille web-app med et kort og et dashboard, som henter data fra din database.

Det er her, desktop-agenten for alvor adskiller sig fra GC2 Agent. Den skal oprette filer, installere pakker og starte en lokal webserver – og det kan kun lade sig gøre på din egen PC.

**Har du ikke Claude Code eller Codex?** Så følg med på skærmen. Den vigtigste læring i modulet er ikke at trykke på tasterne, men at se, hvordan man beskriver en opgave og retter den til undervejs.

## Hvad skal vi bygge?

En web-side med:

- Et kort med badesteder (punkter), campingpladser (flader) og redningsstier (linjer) fra dit schema.
- En pop-up med oplysninger, når man klikker på et badested.
- Et panel med nøgletal: antal badesteder pr. badevandskvalitet og antal med blåt flag.
- Et filter, så man kan vælge en kommune og se både kort og tal ændre sig.

## Sådan hjælper GC2 skills

Du behøver ikke fortælle agenten, *hvordan* den skal bygge appen. Det står i GC2 skills, som den selv indlæser:

- `gc2-runtime-sdk` – at appen skal bruge GC2's SDK til at hente data.
- `gc2-auth-model` – hvordan login håndteres rigtigt i en browser.
- `gc2-delivery` – hvilket kort-bibliotek der passer til opgaven, og hvad der skal tjekkes, før opgaven er færdig.

Det er forskellen på en agent med og uden skills: Uden dem gætter modellen på, hvordan GC2 virker. Med dem følger den GC2's egne anvisninger.

## Trin 1: Forbered data

Dette trin kan laves i både GC2 Agent og på desktop.

Bed agenten undersøge data, før der bygges noget:

```
Se på tabellerne i schemaet ai_xx. Jeg vil bygge et webkort med et dashboard, som viser antal badesteder pr. badevandskvalitet og antal med blåt flag, og som kan filtreres på kommune. Hvilke kolonner er relevante, og er der noget i data, jeg skal være opmærksom på?
```

Læs svaret. Er der fx badesteder uden klassifikation, punkter med forkerte koordinater, eller mangler badestederne en kolonne med kommune? Det er bedre at opdage nu end når appen er bygget.

### Badestederne ligger i vandet

Der er én ting, agenten ikke nødvendigvis opdager af sig selv. Et badested er registreret dér, hvor vandprøven tages – altså ude i vandet. Tabellen `kommuner` (DAGI) følger kystlinjen, så de fleste badesteder ligger lige uden for kommunegrænsen. Kun 555 af de 1.488 badesteder ligger inden for en kommune. Det var derfor, tallene ikke passede i modul 03.

Løsningen er datasættet `kommuneomraade.parquet` fra GeoDanmark. Her går kommunernes områder ud i havet, og 1.486 badesteder falder inden for et område. De sidste to er dem med forkerte koordinater.

`kommuneomraade` har kun en kommunekode og ingen navne. Navnet hentes fra `kommuner`, hvor kommunekoden er den samme. Fem af de 103 områder har en kode (1081-1085), som ikke findes i `kommuner`, og får derfor ikke noget navn.

Importér `kommuneomraade.parquet` til dit schema – med **File Import** i GC2-app, eller ved at bede desktop-agenten om det. Tjek så:

```
Hvor mange badesteder i ai_xx.badevand ligger inden for en flade i ai_xx.kommuner, og hvor mange ligger inden for en flade i ai_xx.kommuneomraade? Hvad er forklaringen på forskellen?
```

Det er en vigtig pointe ved at arbejde med AI: Agenten kan regne og skrive kode, men det er dig, som kender data og kan se, når et resultat ikke giver mening.

## Trin 2: Lav en plan

Lav en ny, tom mappe til appen, fx `Dokumenter\gc2-ai\badekort`, og start agenten i den.

Bed først om en plan – ikke om kode:

```
Jeg vil bygge en lille web-app oven på mine GC2 data i schemaet ai_xx.

Den skal have:
- Et kort med lagene badevand, campingpladser og redningsstier.
- En pop-up med navn, badevandskvalitet og blåt flag, når man klikker på et badested.
- Et panel med antal badesteder pr. badevandskvalitet og antal med blåt flag.
- Et filter på kommune, som virker på både kort og nøgletal.

Et badested hører til den kommune, hvis område i tabellen kommuneomraade det ligger i. Brug ikke fladerne i tabellen kommuner til det, for de fleste badesteder ligger i vandet uden for dem. Kommunens navn findes i tabellen kommuner og kobles på med kommunekode.

Appen skal være enkel og køre lokalt på min PC. Teksterne skal være på dansk.

Hvis du opretter JSON-RPC methods i GC2, skal alle navne starte med ai_xx_, fx ai_xx_badesteder_pr_kvalitet.

Lav en plan og vis mig den, før du skriver kode. Stil spørgsmål, hvis noget er uklart.
```

Læg mærke til opbygningen af beskeden: Hvad vil jeg have, hvilke data, hvilke krav. Og at agenten skal stoppe og vise en plan.

### Vigtigt: Giv dine methods et prefiks

Agenten vil ofte oprette *methods* (JSON-RPC) i GC2. En method er en navngivet SQL-forespørgsel, som appen kan kalde, fx for at hente nøgletallene.

Tabeller ligger i dit eget schema, men methods gør ikke. De er fælles for hele databasen. Alle deltagere arbejder i samme database og bygger den samme app, så to agenter vil let vælge det samme navn, fx `get_badesteder`. Så overskriver den ene deltagers method den andens, eller oprettelsen fejler.

Derfor skal navnet på alle dine methods starte med dit schema-navn, fx `ai_xx_badesteder_pr_kvalitet`. Det står allerede i beskeden ovenfor – husk at rette `ai_xx` til dit eget schema. Tjek det i planen og igen, når agenten beder om lov til at oprette en method: Starter navnet ikke med dit prefiks, så sig nej, og bed den rette det.

Agenten vil sandsynligvis spørge om login: Skal brugerne logge ind, eller skal kortet være offentligt? Til workshoppen er det enkleste at lade brugeren logge ind med sit GC2 login.

## Trin 3: Byg

Når du er tilfreds med planen:

```
Planen ser god ud. Byg appen og start den, så jeg kan se den i browseren.
```

Nu går der nogle minutter. Agenten opretter filer, installerer pakker og starter en lokal webserver. Undervejs beder den om lov til at køre kommandoer og oprette ting i GC2. Læs hvad den spørger om. Hold særligt øje med navnene på methods: De skal starte med `ai_xx_`.

Til sidst får du en adresse, typisk `http://localhost:5173`. Åbn den i din browser.

## Trin 4: Ret til

Første udgave er sjældent helt rigtig. Det er helt normalt – og nu kommer det sjove. Beskriv det, du ser, og det, du vil have:

```
Punkterne er for små, og jeg kan ikke se forskel på dem. Giv hver badevandskvalitet sin egen farve fra grøn til rød og lav en signaturforklaring.
```

```
Nøgletallene skal vises som et søjlediagram i stedet for en tabel.
```

```
Når jeg vælger en kommune i filteret, skal kortet zoome til kommunen.
```

Hvis noget ikke virker, så beskriv fejlen så præcist du kan – eller kopier fejlmeddelelsen ind:

```
Kortet er helt gråt, og der står denne fejl i browseren: ...
```

## Gode råd

- **Én ændring ad gangen.** Så kan du se, hvad der virkede, og hvad der ikke gjorde.
- **Beskriv resultatet, ikke koden.** Du er fagpersonen på kortet. Agenten er fagpersonen på koden.
- **Bed om en forklaring.** "Forklar kort, hvordan appen henter data fra GC2" er en god måde at lære på.
- **Start forfra, hvis det kører af sporet.** En ny samtale og en ny mappe koster kun nogle minutter.
- **Appen kører kun på din PC.** Skal andre kunne bruge den, skal den lægges på en webserver, og login og rettigheder skal gennemtænkes. Det er en opgave for sig.

## Øvelse

1. Forbered data med trin 1, og importér `kommuneomraade.parquet`.
2. Få lavet en plan med trin 2. Ret mindst én ting i planen, før du godkender den. Tjek, at alle methods i planen har dit prefiks.
3. Byg appen og åbn den i browseren.
4. Lav mindst tre rettelser – en til kortet, en til nøgletallene og en til udseendet.
5. Spørg agenten: `Hvilke GC2 skills brugte du til at bygge appen?`

Ekstra, hvis du har tid:

- Tilføj adresse-søgning til kortet. Der findes en skill til det: `danish-search`.
- Tilføj strandnummerskiltene som et lag, der først vises, når man er zoomet tæt på.
- Bed agenten gøre det muligt at flytte et badested på kortet og gemme ændringen i GC2.
