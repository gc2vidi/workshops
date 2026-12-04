# AI-begreber: LLM, agent og harness

Inden vi går i gang, skal vi have styr på nogle få begreber. De går igen i resten af workshoppen. Og i stort set alt, hvad der bliver skrevet om AI for tiden.

## LLM – sprogmodellen

En LLM (Large Language Model) er selve "hjernen". Det er en model, som er trænet på enorme mængder tekst, og som kan én ting: Givet en tekst, forudsige hvad der skal stå bagefter.

Eksempler på LLM'er er Claude (fra Anthropic), GPT (fra OpenAI), Gemini (fra Google) og Mistral.

Det er værd at huske tre ting om en LLM:

- **Den kan kun læse og skrive tekst.** Den kan ikke selv slå op i din database, åbne en fil eller gå på nettet.
- **Den husker ikke noget fra gang til gang.** Hver gang man spørger, skal modellen have hele samtalen forfra for at kunne følge med.
- **Den ved kun det, den er trænet på.** Den kender ikke dine data, og den kender ikke nødvendigvis den nyeste udgave af GC2.

## Tokens og kontekst

En LLM læser ikke ord, men *tokens*, som er små tekststumper (et ord er typisk 1-3 tokens). Forbrug og pris på AI måles i tokens.

Alt det, modellen får at se, når den skal svare, kaldes *konteksten* eller *kontekst-vinduet*: din besked, den tidligere samtale, instruktioner og resultater af opslag. Konteksten har en maksimal størrelse.

Det har to praktiske konsekvenser:

- Det, som ikke står i konteksten, ved modellen ikke. Hvis den skal kende dine tabeller, skal nogen først hente listen og lægge den i konteksten.
- Jo mere irrelevant der fyldes i konteksten, jo dårligere og dyrere bliver svarene. Derfor er det en god vane at starte en ny samtale, når man går i gang med en ny opgave.

## Tools – modellen får hænder

Hvordan kan en model, som kun skriver tekst, så oprette en tabel i GC2? Det sker gennem *tools* (værktøjer).

Modellen får en liste over værktøjer, den må bruge, fx "hent liste over schemaer" eller "kør SQL". Når modellen vil bruge et værktøj, skriver den en besked om det i et aftalt format. Programmet omkring modellen udfører selve kaldet og sender resultatet tilbage til modellen som tekst.

Modellen udfører altså aldrig selv noget. Den beder om at få noget udført.

## Agent

Når en LLM får lov til at bruge værktøjer i en løkke, indtil opgaven er løst, kalder man det en *agent*:

```
        Din opgave
            │
            ▼
   ┌─────────────────┐
   │  LLM tænker     │◄─────────────┐
   └────────┬────────┘              │
            │                       │
     Skal jeg bruge            Resultat
     et værktøj?             (som tekst)
            │                       │
       Ja   ▼                       │
   ┌─────────────────┐              │
   │ Værktøj udføres ├──────────────┘
   └─────────────────┘
            │
       Nej  ▼
      Færdigt svar
```

Beder du fx om "Hvor mange badesteder har blåt flag?", kan en agent selv finde på at:

1. Hente listen over tabeller.
2. Se på kolonnerne i den relevante tabel.
3. Køre en SQL-forespørgsel, som tæller.
4. Skrive svaret til dig.

Forskellen på en chatbot og en agent er altså, at agenten selv planlægger og udfører flere trin, og at den reagerer på det, den finder undervejs.

## Harness

Modellen kan ikke gøre noget alene. Der skal et program omkring den, som:

- sender din besked og konteksten til modellen
- stiller værktøjer til rådighed og udfører kaldene
- beder om din tilladelse, før noget ændres
- holder styr på samtalen

Det program kaldes en *harness* (seletøj). Man kan sige, at LLM'en er motoren, og harnessen er resten af bilen.

Eksempler på harnesses:

| Harness | Leverandør | Hvor kører den? |
|---|---|---|
| Claude Code | Anthropic | På din PC |
| Codex | OpenAI | På din PC |
| Mistral Vibe | Mistral | På din PC |
| GC2 Agent | MapCentia | På en server, vises i browseren |

Samme model kan altså opføre sig meget forskelligt, alt efter hvilken harness den sidder i, fordi harnessen bestemmer hvilke værktøjer, instruktioner og begrænsninger modellen har.

## Tilladelser

Fordi en agent kan ændre og slette ting, har alle harnesses en form for tilladelsesstyring. Typisk må agenten læse frit, mens den skal spørge dig, før den ændrer noget.

Tommelfingerregel: **Læs hvad agenten vil gøre, før du godkender.** Det er dig, som har ansvaret for det, der sker i din database.

## Opsummering

| Begreb | Kort fortalt |
|---|---|
| LLM | Sprogmodellen. Læser og skriver tekst |
| Token | Den enhed tekst måles i |
| Kontekst | Alt det modellen kan se, når den svarer |
| Tool | En handling modellen kan bede om at få udført |
| Agent | En LLM, som bruger tools i en løkke for at løse en opgave |
| Harness | Programmet omkring modellen, som udfører tools og styrer tilladelser |

## Øvelse

- Tænk over hvilke harnesses eller AI-chatbots har du selv prøvet? Kunne de udføre handlinger, eller kunne de kun svare?
