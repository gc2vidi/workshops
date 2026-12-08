# Forberedelse af din PC

For at bruge GC2 Plugin på din egen PC skal tre ting være på plads, uanset om du vælger Claude Code eller Codex:

1. **Node.js** – GC2 MCP-serveren er et Node.js program.
2. **GC2-cli** – bruges til at logge ind i GC2. Er også et Node.js program.
3. **Et login** til din GC2 instans.

Vejledningen her er til Windows.

## Terminalen på 2 minutter

En terminal er et vindue, hvor man skriver kommandoer i stedet for at klikke. På Windows hedder den PowerShell eller Terminal (en nyere smartere udgave af PowerShell).

- **Åbn den:** Tryk på Windows-tasten, skriv `powershell` og tryk Enter (eller `Terminal`).
- **Kør en kommando:** Skriv (eller indsæt) kommandoen og tryk Enter.
- **Indsæt tekst:** Højreklik i vinduet eller tryk Ctrl+V.
- **Åbn terminalen i en bestemt mappe:** Find mappen i Stifinder, højreklik på et tomt sted i mappen og vælg **Åbn i Terminal**.

Når du har installeret et nyt program, skal du lukke terminalen og åbne en ny, før den kan finde programmet.

Du kan ikke ødelægge noget ved at køre kommandoerne i denne workshop.

## 1. Installer Node.js

1. Gå til [nodejs.org](https://nodejs.org/en/download) og hent **LTS** udgaven til Windows.

(Enten kør `winget install OpenJS.NodeJS.LTS` i PowerShell. Eller hent en msi fil fra download siden)

2. Kør installeren og behold standard-valgene.
3. Åbn en ny PowerShell og tjek, at det virker:

```shell
node --version
```

Du skal se et versionsnummer, fx `v22.11.0`. Versionen skal være 20 eller højere.

## 2. Installer GC2-cli

Kør i PowerShell:

```shell
npm install --global @mapcentia/gc2-cli
```

Tjek at det virker:

```shell
gc2 --version
```

Du kan læse mere om GC2-cli i workshoppen [GC2-cli introduktion](../../GC2-cli-introduktion).

## 3. Forbind og log ind

Fortæl først GC2-cli, hvilken GC2 instans du vil bruge:

```shell
gc2 connect https://workshop.admin.gc2.io
```

Log derefter ind:

```shell
gc2 login
```

Der åbnes en browser, hvor du logger ind i GC2, som du plejer. Når du er logget ind, kan du lukke browser-fanen og gå tilbage til terminalen.

Tjek til sidst, hvem du er logget ind som:

```shell
gc2 whoami
```

Du skal se host, bruger og database. Det er dette login, GC2 MCP-serveren bruger. AI-agenten får altså præcis de samme rettigheder som den bruger, du er logget ind med.

### Lad agenten gøre det

Du behøver ikke selv køre `gc2 connect` og `gc2 login`. Når GC2 Plugin er installeret, kan du bede Claude Code eller Codex om at starte login for dig – også senere, når dit login er udløbet, eller du vil skifte til en anden GC2 instans eller bruger. Det er beskrevet i [modul 07](../07-Brug-paa-desktop).

Node.js og GC2-cli skal stadig være installeret, for det er GC2-cli, agenten bruger til at logge ind.

## Hvis det driller

**"...cannot be loaded because running scripts is disabled on this system"**

Windows blokerer som standard scripts i PowerShell. Kør denne kommando én gang, svar `J` (ja) og prøv igen:

```shell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**"gc2" eller "node" bliver ikke genkendt**

Luk PowerShell og åbn en ny. Hjælper det ikke, så genstart PC'en.

**Browseren åbner ikke ved login**

Brug device flow i stedet. Her får du en kode, som du selv taster ind på en webside:

```shell
gc2 login --flow device
```

**Du må ikke installere programmer på din PC**

Så kan du ikke gennemføre modul 04-07 på egen PC. Følg med på underviserens skærm, og brug GC2 Agent fra [modul 03](../03-GC2-Agent).

## Øvelse

- Installer Node.js og GC2-cli.
- Forbind til din GC2 instans og log ind – eller vent og lad agenten gøre det i modul 07.
- Kør `gc2 whoami` og tjek, at du er logget ind i den rigtige database.
