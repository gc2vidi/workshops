# MCP, Skills og GC2 Plugin

I forrige modul så vi, at en agent har brug for to ting for at kunne arbejde med GC2:

- **Værktøjer**, så den kan gøre noget i GC2.
- **Viden**, så den gør det rigtigt.

Det er netop de to ting, MCP og Skills leverer.

## MCP – værktøjerne

MCP står for Model Context Protocol. Det er en åben standard for, hvordan en harness får værktøjer fra et andet program. Programmet, som udbyder værktøjerne, kaldes en MCP-server.

Man kan sammenligne det med WMS og WFS: Fordi der er en standard, kan QGIS tale med alle WMS-servere. På samme måde kan alle harnesses, som forstår MCP, bruge alle MCP-servere.

GC2 har sin egen MCP-server. Den laver et værktøj for hvert kald i GC2's API – omkring 160 i alt. Nogle eksempler:

| Værktøj | Hvad gør det? |
|---|---|
| `getSchema` | Henter schemaer |
| `getTable` | Henter tabeller og deres kolonner |
| `postSql` | Kører en SQL-forespørgsel |
| `postFileUpload` og `postFileProcess` | Uploader og importerer en fil |
| `patchLayer` | Ændrer opsætningen af et lag |
| `deleteTable` | Sletter en tabel |

Navnene følger et mønster: `get` læser, `post` opretter, `patch` ændrer og `delete` sletter.

```
┌──────────────┐   MCP   ┌────────────────┐  HTTPS  ┌───────┐
│   Harness    │◄───────►│ GC2 MCP-server │◄───────►│  GC2  │
│ (med en LLM) │         │                │         │       │
└──────────────┘         └────────────────┘         └───────┘
```

MCP-serveren logger ikke selv ind. Den bruger det login, du har lavet med GC2-cli (desktop brug) eller logget ind med i GC2 app (browser brug). Agenten kan derfor præcis det samme, som din GC2 bruger kan.

## Skills – vejledningerne

Værktøjer er ikke nok. Modellen skal også vide, hvordan de bruges rigtigt i GC2: Hvordan importerer man en fil i to trin? Hvordan er klasser og styles bygget op? Hvad må man aldrig gøre uden at spørge?

Det står i *Skills*. En skill er en vejledning skrevet til agenten. I praksis en mappe med en tekstfil, `SKILL.md`.

Det smarte ved skills er, at de ikke fylder i konteksten, før der er brug for dem:

1. Fra start får modellen kun en liste med navn og en kort beskrivelse af hver skill.
2. Når en opgave passer på en beskrivelse, indlæser agenten selv hele vejledningen.

GC2 har 26 skills. Nogle eksempler:

| Skill | Emne |
|---|---|
| `gc2-rules` | Grundregler, som altid gælder. Fx at der skal spørges før noget slettes |
| `gc2-login` | Login og skift af forbindelse |
| `gc2-file-import` | Import af filer |
| `gc2-provisioning` | Oprettelse af schemaer, tabeller, kolonner og indeks |
| `gc2-map-styling` | Opsætning af lag: klasser, styles og labels |
| `gc2-configurations` | Vidi-konfigurationer |
| `gc2-tile-seeding` | Seeding af tile-cache |
| `gc2-runtime-sdk` | Udvikling af web-apps med GC2 SDK |

Et kig i en skill viser, at det er helt almindelig tekst:

```markdown
---
name: gc2-file-import
description: Two-step GC2 file import workflow using MCP tools, covering upload,
  processing options, validation mode, geospatial projection settings, and
  supported input formats.
---

# File Import Workflow

Use MCP tools first:

1. `postFileUpload`
2. `postFileProcess`
...
```

## MCP eller Skill?

| | MCP | Skill |
|---|---|---|
| Hvad er det? | Værktøjer | Vejledninger |
| Giver agenten | Hænder | Erfaring |
| Eksempel | `postFileProcess` | "Kør først importen som test, og se på resultatet, før du importerer rigtigt" |
| Fylder i konteksten | Listen over værktøjer | Kun en kort beskrivelse, indtil den skal bruges |

## GC2 Plugin – det hele i én pakke

Et "plugin" er en pakke, som en harness kan installere i ét hug. GC2 Plugin indeholder:

- GC2 MCP-serveren (værktøjerne)
- Alle GC2 skills (vejledningerne)

Det samme plugin kan installeres i Claude Code, Codex og Mistral Vibe. Og GC2 Agent i browseren bruger præcis den samme MCP-server og de samme skills.

```
              ┌─────────────────────────────┐
              │         GC2 Plugin          │
              │  MCP-server   +   Skills    │
              └──────────────┬──────────────┘
        ┌────────────┬───────┴────┬─────────────┐
        ▼            ▼            ▼             ▼
   Claude Code     Codex     Mistral Vibe   GC2 Agent
```

Pluginet ligger på GitHub: [mapcentia/gc2-plugin](https://github.com/mapcentia/gc2-plugin)

## Øvelse

- Prøv at åbne [skills-mappen på GitHub](https://github.com/mapcentia/gc2-plugin/tree/master/skills) og find en skill og kig i den.
