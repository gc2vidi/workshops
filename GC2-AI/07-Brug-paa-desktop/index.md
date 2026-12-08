# Brug af GC2 Plugin på desktop

Nu er GC2 Plugin installeret i Claude Code eller Codex. I dette modul prøver vi det af. Øvelserne virker ens i begge programmer.

## Start i en arbejdsmappe

En desktop-agent arbejder altid i en mappe på din PC. Den kan læse og skrive filer i den mappe. Start derfor altid agenten i den mappe, hvor dine filer til opgaven ligger – her mappen, hvor du udpakkede data-pakken.

Åbn mappen i Stifinder, højreklik på et tomt sted i mappen og vælg **Åbn i Terminal**. Skriv så `claude` eller `codex` og tryk Enter.

Bruger du desktop-appen, vælger du mappen, når du starter en ny samtale.

## Tilladelser

Første gang agenten vil bruge et værktøj, spørger den om lov. Du får typisk tre valg:

- **Ja** – denne ene gang.
- **Ja, og spørg ikke igen** – for dette værktøj.
- **Nej** – og fortæl agenten, hvad den skal gøre i stedet.

Et godt udgangspunkt er at sige "spørg ikke igen" til værktøjer, som kun læser (`get...`), og at blive ved med at godkende hver gang for dem, som ændrer eller sletter (`post...`, `patch...`, `delete...`).

Til forskel fra GC2 Agent er det her *dig*, som bestemmer, hvor stramt det skal være. Det giver frihed, men også ansvar.

## Lad agenten logge dig ind

GC2 Plugin har en skill, som hedder `gc2-login`. Med den kan agenten selv starte login til GC2, så du slipper for at skrive kommandoer i terminalen. Den bruges, når du beder om det, eller når et GC2 værktøj svarer, at du ikke er logget ind, eller at dit login er udløbet.

Skriv fx:

```
Log mig ind i GC2 på https://workshop.admin.gc2.io
```

Så sker der følgende:

1. Agenten tjekker den nuværende forbindelse (`gc2 whoami`) og viser dig host, bruger og database.
2. Den spørger, om du vil beholde den host eller skifte til en anden, og om den må starte login. Der sker ikke noget, før du har svaret ja.
3. Agenten starter login og giver dig en kode og en adresse:
   ```
   Your code  ABCD-EFGH
   Open       https://workshop.admin.gc2.io/device
   ```
4. Du åbner adressen i din browser, logger ind i GC2, som du plejer, og taster koden.
5. Agenten venter imens. Når du har godkendt, fortæller den, hvilken bruger og database du er logget ind i, og om du er administrator.

Denne måde hedder *device flow*, og det er den, agenten anbefaler. Du kan godkende fra en hvilken som helst browser – også på din telefon. Alternativet er *code flow*, hvor agenten åbner browseren på din PC, og du logger ind uden at taste en kode.

Tre ting er værd at lægge mærke til:

- **Du giver aldrig agenten dit password.** Du logger ind i browseren, og agenten ser kun resultatet. Beder en agent om dit GC2 password, så lad være.
- **Agenten spørger altid først.** Den må ikke logge ind, logge ud eller skifte forbindelse uden dit ja. Det står i skill'en.
- **Skifter du til en anden GC2 instans,** skal du genstarte Claude Code eller Codex bagefter, så GC2 værktøjerne taler med den nye instans.

Du kan også bruge det til at skifte bruger eller logge ud:

```
Log mig ud af GC2
```

```
Jeg vil logge ind som en anden bruger i GC2
```

Det er et godt eksempel på samspillet fra modul 02: Skill'en fortæller agenten *hvordan* man logger ind sikkert, og agenten bruger GC2-cli på din PC til at gøre det. GC2 Agent i browseren har ikke brug for den – her er du allerede logget ind i GC2-app.

## Lokale filer

Den store forskel til GC2 Agent er, at desktop-agenten kan se dine filer. Du kan derfor bede den importere en fil direkte:

```
Importér filerne campingpladser.parquet og strandnummerskilte.parquet til schemaet ai_xx i GC2. Opret schemaet hvis det ikke findes. Kør først importen som test og vis mig, hvad der vil blive importeret.
```

Agenten indlæser selv skill'en `gc2-file-import`, uploader filerne, kører en test-import og viser dig resultatet, før den importerer rigtigt.

## Flere trin i én opgave

En desktop-agent er god til opgaver med mange trin. Prøv fx:

```
Se på tabellerne i ai_xx. Foreslå en opsætning af lagene med titler, klasser og farver, som passer til et kort over badesteder og strande. Vis mig forslaget, før du ændrer noget.
```

Når du har set forslaget, kan du rette i det ("brug blå til badestederne med blåt flag") og bagefter bede agenten gennemføre det.

## Se hvad agenten har til rådighed

| | Claude Code | Codex |
|---|---|---|
| Se MCP-servere og værktøjer | `/mcp` | `/mcp` |
| Se plugins | `/plugin` | `/plugins` |
| Start en ny samtale | `/clear` | `/new` |

Du kan også bare spørge: "Hvilke GC2 skills har du?"

## Hvis noget går galt

- **"Not logged in to GC2"** – dit login er udløbet eller mangler. Skriv "log mig ind i GC2" til agenten som beskrevet ovenfor, eller kør selv `gc2 login` i en terminal som i [modul 04](../04-Forberedelse).
- **Agenten kender ikke GC2 værktøjerne** – pluginet er ikke indlæst. Luk programmet og start det igen, og tjek installationen fra modul 05/06.
- **Agenten er kørt af sporet** – start en ny samtale. Det er ofte hurtigere end at prøve at rette den op.
- **Du er i tvivl om, hvilken database du arbejder i** – spørg: "Hvilken GC2 forbindelse er aktiv?"

## Øvelse

1. Start agenten i mappen med data-pakken.
2. Spørg: `Hvilken GC2 forbindelse er aktiv?` og tjek, at det er den rigtige host, bruger og database.
3. Bed agenten logge dig ud af GC2, og bed den derefter logge dig ind igen. Læg mærke til, hvad den spørger om, før den gør noget.
4. Få agenten til at importere `campingpladser.parquet` og `strandnummerskilte.parquet` til dit schema. Mangler du de tre tabeller fra modul 03, så bed den også importere dem.
5. Prøv de samme spørgsmål som i modul 03, opgave 1-3. Er svarene de samme? Hvordan er oplevelsen anderledes?
6. Prøv en rumlig analyse på tværs af tabellerne:
   ```
   Hvilke campingpladser i ai_xx.campingpladser ligger højst 1 km fra et badested med blåt flag? Vis antal pr. kommune.
   ```
7. Bed agenten gemme et resultat som en fil:
   ```
   Lav en CSV-fil med antal badesteder pr. vandtype og badevandskvalitet og gem den i denne mappe.
   ```
   Åbn filen i Excel. Det kunne GC2 Agent ikke.
8. Bed agenten om at slette en af dine tabeller – og sig **nej**, når den beder om lov. Læg mærke til, at den spørger tydeligt først. Det er reglen fra `gc2-rules`, du læste i modul 02.
