# Introduktion til GC2 og AI

AI-assistenter kan i dag mere end at svare på spørgsmål. De kan også udføre opgaver: oprette tabeller, importere data, sætte lag op og skrive kode. I denne workshop ser vi på, hvordan det virker sammen med GC2.

Der er to måder at bruge AI med GC2 på:

1. **GC2 Agent** – en chat, som er bygget ind i GC2-app. Den kører i browseren og kræver ingen installation.
2. **GC2 Plugin** – en udvidelse til AI-værktøjer, som du installerer på din egen PC, fx Claude Code eller Codex. Vi kalder det "desktop brug".

Begge dele bruger de samme GC2 værktøjer og den samme viden om GC2. Forskellen ligger i, hvor AI'en kører, og hvad den har adgang til. Det vender vi tilbage til i [modul 08](../08-Desktop-vs-Agent).

## Hvad skal vi se på?

- De vigtigste begreber: LLM, agent, harness, MCP og Skills.
- At bruge GC2 Agent i browseren.
- At installere GC2 Plugin i Claude Code og/eller Codex på desktop (Windows).
- Hvornår du skal vælge det ene frem for det andet.
- At få AI'en til at bygge et webkort og et lille dashboard oven på dine GC2 data.

Workshoppen forudsætter ikke, at du har prøvet at arbejde i en terminal før. Alt, hvad der skal skrives, står i teksten og kan kopieres.

## Forudsætninger

**Til alle moduler:**

- Adgang til en GC2 instans med GC2-app og GC2 Agent. Du kan anvende denne [GC2/Vidi installation](https://workshop.admin.gc2.io/), hvor du kan logge ind i databasen `workshop`.

**Til modul 04-07 og 09 (desktop brug):**

- En PC, hvor du må installere programmer. Vejledningen er skrevet til Windows.
- Et abonnement, som giver adgang til Claude Code eller Codex. Se [modul 05](../05-Claude-Code) og [modul 06](../06-Codex).

Har du ikke et abonnement eller en PC, du må installere på, kan du stadig gennemføre modul 00-03 og 08.

## Data

Til øvelserne skal du bruge nogle test data. En pakke med data kan hentes [her](https://github.com/gc2vidi/workshops/raw/refs/heads/main/GC2-AI/data/data.zip). Zip-filen skal udpakkes.

Pakken indeholder seks datasæt med temaet "en tur til stranden":

| Fil | Indhold | Geometri | Antal |
|---|---|---|---|
| `badevand.parquet` | Badevandsstationer med badevandskvalitet, blå flag, vinterbadning og handicapadgang | Punkter | 1.488 |
| `strandnummerskilte.parquet` | Skilte med redningsnumre på strandene | Punkter | 2.501 |
| `campingpladser.parquet` | Campingpladser med areal (uden navne) | Flader | 547 |
| `redningsstier.parquet` | Redningsstier og -veje til kysten | Linjer | 192 |
| `kommuner.parquet` | De 98 kommuner med navn og kommunekode, samt ét område uden for kommuneinddelingen. Geometrien er forenklet | Flader | 99 |
| `kommuneomraade.parquet` | Kommunernes områder inklusive søterritoriet, med kommunekode (uden navne). Bruges i modul 09 | Flader | 103 |

Filerne er i formatet GeoParquet, som GC2 kan importere direkte. Alle er i EPSG:25832.

Dataene er hentet fra [Datagrundlag](https://datagrundlag.dk/data), som er et katalog over offentlige danske geodata udstillet af GC2. Kilderne er PULS hos Danmarks Miljøportal (badevand), Kystdirektoratet/Miljøstyrelsen (strandnummerskilte og redningsstier) samt Danmarks Stednavne, DAGI og GeoDanmark hos Klimadatastyrelsen (campingpladser, kommuner og kommuneområder).

## Dit eget schema

Alle deltagere arbejder i den samme database. Derfor skal du lave dine ting i dit eget schema, så I ikke overskriver hinandens data. Kald det `ai_` efterfulgt af dine initialer, fx `ai_mh`. I resten af teksten står der `ai_xx` – her skal du indsætte dit eget navn.

## Øvelse

- Log ind i GC2-app.
- Hent data-pakken og udpak den et sted, hvor du kan finde den igen, fx i `Dokumenter\gc2-ai`. Bemærk, at du ikke behøver at udpakke den, hvis du vil uploade det hele på en gang.
