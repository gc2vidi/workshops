# GC2 Plugin i Codex

Codex er OpenAIs harness til GPT-modellerne. Den findes som et program i terminalen og som en del af ChatGPT desktop-appen. Det er det samme GC2 Plugin, som bruges i Claude Code – med samme MCP-server og samme skills.

Har du allerede installeret pluginet i Claude Code, behøver du ikke også installere det i Codex. Men du må gerne prøve begge og sammenligne.

## Forudsætninger

- Du har gennemført [modul 04](../04-Forberedelse): Node.js, GC2-cli og login.
- Du har en ChatGPT konto. Codex er med i ChatGPT-abonnementerne, men hvor meget du kan bruge det, afhænger af abonnementet.

## 1. Installer Codex

Åbn en ny PowerShell og kør:

```shell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Luk PowerShell, åbn en ny og tjek:

```shell
codex --version
```

## 2. Installer GC2 Plugin

I Codex installeres pluginet fra terminalen, *inden* du starter Codex. Det sker i to trin: Først tilføjes stedet, hvor pluginet kan hentes (en "marketplace"), og så installeres pluginet.

```shell
codex plugin marketplace add mapcentia/gc2-plugin
```

```shell
codex plugin add gc2@mapcentia
```

Tjek at pluginet er installeret:

```shell
codex plugin list
```

## 3. Start Codex og log ind

Lav en mappe til workshoppen, fx `Dokumenter\gc2-ai`, og åbn en terminal i den (højreklik i mappen og vælg **Åbn i Terminal**). Start så Codex:

```shell
codex
```

Første gang bliver du bedt om at logge ind. Vælg login med ChatGPT, og log ind i den browser, som åbnes.

## 4. Tjek at det virker

Skriv i Codex:

```
/plugins
```

Her skal `gc2` stå som installeret. Skriv derefter:

```
/mcp
```

Her skal du se serveren `gc2` og dens værktøjer.

Prøv til sidst en rigtig besked:

```
Hvilken GC2 forbindelse er aktiv, og hvilke schemaer er der i databasen?
```

Codex spørger, om den må bruge værktøjerne. Svar ja. Får du en liste med schemaer, er alt på plads.

Er du ikke logget ind i GC2, fortæller agenten det og tilbyder at starte login for dig. Se hvordan i [modul 07](../07-Brug-paa-desktop).

## ChatGPT desktop-appen

Foretrækker du et almindeligt vindue frem for terminalen, findes Codex også i ChatGPT desktop-appen:

1. Installer ChatGPT desktop-appen fra Microsoft Store.
2. Tilføj marketplace fra terminalen som i trin 2 ovenfor (`codex plugin marketplace add mapcentia/gc2-plugin`).
3. Genstart appen og åbn fanen **Plugins**.
4. Vælg marketplace **MapCentia**, åbn pluginet **GC2 (Geo Compute Cloud)** og klik på plus-knappen.
5. Start en ny samtale.

Node.js og GC2-cli fra modul 04 skal stadig være installeret.

## Hvis det driller

- **Pluginet er installeret, men agenten kender ikke GC2** – et nyt plugin indlæses først i en ny samtale. Luk Codex og start den igen.
- **Agenten svarer "Not logged in to GC2"** – skriv "log mig ind i GC2" til agenten, eller kør selv `gc2 login` i en terminal.
- **`gc2` serveren starter ikke** – tjek at `node --version` virker i en ny terminal.

## Opdatering

Hent den nyeste udgave af pluginet med:

```shell
codex plugin marketplace upgrade mapcentia
```

## Øvelse

- Installer Codex og GC2 Plugin.
- Tjek med `/plugins` og `/mcp`, at pluginet er indlæst.
- Spørg agenten, hvilke schemaer der er i din database.
