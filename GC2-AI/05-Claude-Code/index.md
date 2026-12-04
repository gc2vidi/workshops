# GC2 Plugin i Claude Code

Claude Code er Anthropics harness til Claude-modellerne. Den findes både som et program i terminalen og som en del af Claude desktop-appen. Du kan nøjes med én af dem, og et plugin, du installerer det ene sted, er også tilgængeligt det andet sted.

Vil du hellere bruge Codex, så spring til [modul 06](../06-Codex).

## Forudsætninger

- Du har gennemført [modul 04](../04-Forberedelse): Node.js, GC2-cli og login.
- Du har en Claude konto med adgang til Claude Code. Det kræver et betalt abonnement (Pro, Max, Ultra, Team eller Enterprise) eller en Console konto. Gratis-udgaven af Claude giver ikke adgang.

## 1. Installer Claude Code

Åbn PowerShell og kør:

```shell
irm https://claude.ai/install.ps1 | iex
```

Det kræver ikke administrator-rettigheder. Luk PowerShell, åbn en ny og tjek:

```shell
claude --version
```

## 2. Start Claude Code og log ind

Lav en mappe til workshoppen, fx `Dokumenter\gc2-ai`, og åbn en terminal i den (højreklik i mappen og vælg **Åbn i Terminal**). Start så Claude Code:

```shell
claude
```

Første gang bliver du bedt om at vælge farvetema og logge ind. Der åbnes en browser, hvor du logger ind med din Claude konto. Du bliver også spurgt, om du stoler på mappen – svar ja.

Nu står du i Claude Code. Her skriver du beskeder til agenten på helt almindeligt dansk. Linjer, som starter med `/`, er kommandoer til selve programmet.

## 3. Installer GC2 Plugin

Pluginet installeres i to trin. Først fortæller du Claude Code, hvor pluginet kan hentes (en "marketplace"), og så installerer du det.

Skriv i Claude Code:

```
/plugin marketplace add mapcentia/gc2-plugin
```

Og derefter:

```
/plugin install gc2@mapcentia
```

Du bliver spurgt, hvor pluginet skal gælde. Vælg **user**, så er det tilgængeligt i alle mapper.

## 4. Tjek at det virker

Skriv:

```
/mcp
```

Du skal se en server, som hedder `gc2`, med status *connected*. Første gang kan det tage et øjeblik, fordi MCP-serveren skal hentes.

Skriv derefter `/gc2` – så vises en liste med alle GC2 skills, fx `/gc2:gc2-rules`.

Prøv til sidst en rigtig besked:

```
Hvilken GC2 forbindelse er aktiv, og hvilke schemaer er der i databasen?
```

Claude Code spørger, om den må bruge værktøjerne. Svar ja. Får du en liste med schemaer, er alt på plads.

Er du ikke logget ind i GC2, fortæller agenten det og tilbyder at starte login for dig. Se hvordan i [modul 07](../07-Brug-paa-desktop).

## Claude desktop-appen

Foretrækker du et almindeligt vindue frem for terminalen, kan du bruge Claude desktop-appen:

1. Hent og installer [Claude til Windows](https://claude.ai/download).
2. Log ind og klik på fanen **Code** øverst i sidepanelet.
3. Vælg din arbejdsmappe og start en samtale.

Har du installeret pluginet som beskrevet ovenfor, er det også tilgængeligt her. Du kan se dine plugins ved at klikke på **+** ved siden af beskedfeltet.

Node.js og GC2-cli fra modul 04 skal stadig være installeret.

## Hvis det driller

- **`gc2` serveren står som *failed* i `/mcp`** – tjek at `node --version` virker i en ny terminal, og start Claude Code igen.
- **Agenten svarer "Not logged in to GC2"** – skriv "log mig ind i GC2" til agenten, eller kør selv `gc2 login` i en terminal.
- **Skills dukker ikke op** – skriv `/reload-plugins`, eller luk og start Claude Code igen.

## Opdatering

Pluginet bliver løbende opdateret med nye værktøjer og skills. Hent den nyeste udgave med:

```
/plugin marketplace update mapcentia
```

## Øvelse

- Installer Claude Code og GC2 Plugin.
- Tjek med `/mcp`, at `gc2` serveren er forbundet.
- Spørg agenten, hvilke schemaer der er i din database.
