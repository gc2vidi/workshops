# Desktop eller GC2 Agent?

Vi har nu prøvet begge måder at bruge AI med GC2 på. De bygger på det samme, GC2 MCP-serveren og GC2 skills, men harnessen er forskellig. Og som vi så i modul 01, er det harnessen, som bestemmer, hvad modellen kan og må.

## Sammenligning

| | GC2 Agent | Desktop (Claude Code / Codex) |
|---|---|---|
| Hvor kører den? | På GC2 serveren. Vises i browseren | På din egen PC |
| Installation | Ingen | Node.js, GC2-cli, harness og plugin |
| AI-abonnement | (uafklaret*) | Du skal selv have et |
| Hvilken model? | Den, som er valgt på serveren | Den, du selv vælger |
| Login til GC2 | Dit login i GC2-app | `gc2 login` med GC2-cli |
| GC2 værktøjer | Ja, undtagen bruger- og klientstyring | Ja, alle |
| GC2 skills | Ja | Ja |
| Læse-kald | Udføres automatisk | Du bestemmer selv |
| Skrive-kald | Skal altid godkendes enkeltvis | Du bestemmer selv |
| SQL, som ændrer data | Nej | Ja |
| Filer på din PC | Nej | Ja, i arbejdsmappen |
| Køre programmer på din PC | Nej | Ja, fx GC2-cli, ogr2ogr og npm |
| Bygge en web-app | Nej, kan kun vise kode | Ja |
| Kender den side, du står på i GC2-app | Ja | Nej |
| Andre værktøjer end GC2 | Nej | Ja, andre plugins og MCP-servere |

_*Det er betydeligt billigere at anvende en LLM gennem leverandørens eget harness. GC2 Agent anvender et API, som er betydeligt dyrere at bruge, da afregningen sker efter tokens forbrug og et ikke et fastsat abonnement. Tilgengæld kan GC2 Agent anvende lokale LLMs_

## Samme motor, forskelligt seletøj

```
        GC2 Agent                          Desktop
┌───────────────────────┐         ┌───────────────────────┐
│  Browser (GC2-app)    │         │  Din PC               │
│        │              │         │                       │
│        ▼              │         │  Claude Code / Codex  │
│  GC2 Agent server     │         │        │              │
│   - faste regler      │         │        ├─ dine filer  │
│   - godkendelse       │         │        ├─ terminal    │
│        │              │         │        │              │
│        ▼              │         │        ▼              │
│  GC2 MCP-server       │         │  GC2 MCP-server       │
│   + skills            │         │   + skills            │
└────────┬──────────────┘         └────────┬──────────────┘
         │                                 │
         └────────────► GC2 ◄──────────────┘
```

## Sikkerhed

**I GC2 Agent** er grænserne sat af serveren og kan ikke ændres af brugeren:

- Agenten bruger dit eget login fra GC2-app. Den kan aldrig mere, end du selv kan.
- Alle ændringer kræver, at du godkender hvert enkelt kald.
- Bruger- og klientstyring er spærret.
- Der gemmes ikke et login til GC2 på agent-serveren.

Det gør GC2 Agent velegnet til at stille til rådighed for mange brugere i en organisation.

**På desktop** er det dig, som sætter grænserne:

- Agenten bruger det login, GC2-cli har gemt på din PC. Er du logget ind som super-user, er agenten også super-user.
- Du kan give lov til, at værktøjer kører uden at spørge. Det er bekvemt, men vær forsigtig med alt, som ændrer eller sletter.
- Agenten kan læse filerne i den mappe, den er startet i. Start den ikke i en mappe med følsomme data, som ikke har med opgaven at gøre.
- Det, agenten læser i din database, bliver sendt til AI-leverandøren for at modellen kan arbejde med det. Det gælder også i GC2 Agent, men her er det GC2 installationens ejer, som har valgt leverandør og aftale. På desktop er det dit eget abonnement og dine egne vilkår. Tjek jeres organisations regler, før du arbejder med person- eller fortrolige data.

Et godt råd til begge: Brug en sub-user med netop de rettigheder, opgaven kræver, i stedet for database-ejeren.

## Hvornår bruger jeg hvad?

**Brug GC2 Agent når:**

- Du vil undersøge data eller stille spørgsmål til databasen.
- Du vil sætte lag op, style og rette metadata, mens du ser på kortet.
- Du ikke må eller kan installere programmer på din PC.
- Flere kolleger skal kunne bruge AI med GC2 uden opsætning.

**Brug desktop når:**

- Du skal arbejde med filer på din PC, fx importere mange filer eller eksportere resultater.
- Opgaven har mange trin og tager lang tid.
- Du vil bygge noget: et webkort, et dashboard eller et script.
- Du vil kombinere GC2 med andre værktøjer.
- Du skal lave noget, som er spærret i GC2 Agent, fx brugerstyring.

## Overvejelser

- Hvilke regler har jeres organisation for brug af AI-tjenester? Hvad betyder de for de to måder at arbejde på?
