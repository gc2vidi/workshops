# GC2 Agent – AI i browseren

GC2 Agent er en AI-chat, som er bygget ind i GC2-app. Du skal ikke installere noget. Du logger ind i GC2-app, som du plejer, og agenten arbejder som dig med dine rettigheder.

## Sådan åbner du agenten

1. Log ind i GC2-app.
2. Klik på knappen **AI** øverst til højre.
3. Der åbnes et panel i højre side med titlen **GC2 Agent**. Skriv din besked i feltet nederst og tryk Enter.

Agenten svarer på det sprog, du skriver på.

Panelet kan stå åbent, mens du bruger resten af GC2-app. Agenten ved, hvilken side du står på. Står du fx på kortet, kan du skrive "dette lag" uden at forklare, hvilket lag du mener.

Øverst er der en en *Ny chat* knap, som rydder context og starter en ny chat.

## Læse og skrive

Agenten skelner mellem to slags handlinger:

**Læse** – udføres med det samme. Det gælder alle opslag (`get`-værktøjerne) og SQL, som kun læser (`SELECT`).

**Skrive** – udføres først, når du har godkendt. Det gælder alt, som opretter, ændrer eller sletter noget (`post`-, `patch`- og `delete`-værktøjerne).

Når agenten vil ændre noget, stopper den og viser et kort med overskriften *"Agenten vil udføre følgende ændringer"*. Her kan du se hvert enkelt kald og vælge **Godkend** eller **Afvis** for hvert af dem – eller **Godkend alle** / **Afvis alle**.

Der sker ingenting i din database, før du har trykket godkend.

Afviser du et kald, prøver agenten ikke igen. Den spørger i stedet, hvad du vil have ændret.

## Det kan agenten ikke

Nogle ting er helt spærret i GC2 Agent:

- Oprette, ændre eller slette brugere.
- Oprette, ændre eller slette OAuth-klienter.
- Køre SQL, som ændrer data. `INSERT`, `UPDATE`, `DELETE`, `DROP` osv. bliver afvist. Ændringer skal ske gennem de rigtige værktøjer, så du kan se præcis, hvad der sker.

Agenten kører på serveren og ikke på din PC. Den kan derfor heller ikke:

- Se filer på din PC. Skal du importere en fil, bruger du **File Import** i GC2-app, og så kan agenten arbejde videre med tabellen bagefter.
- Gemme filer. Den kan godt vise dig kode, men den kan ikke lave et projekt med filer til dig.

## Gode beskeder til agenten

Jo mere præcist du skriver, jo bedre resultat. Sammenlign:

> Lav laget pænt.

> Sæt laget badevand op med en klasse for hver værdi i kolonnen latestclassification. Brug grøn for den bedste kvalitet og rød for den ringeste, og en cirkel på 8 pixels som symbol.

Tre gode vaner:

- Skriv schema og tabel med fuldt navn: `ai_xx.badevand`. Især hvis du står et sted i brugergrænsefladen, som ikke viser det schemaet `ai_xx`.
- Bed om én ting ad gangen. Så er det lettere at se, hvad du godkender.
- Bed agenten undersøge, før den ændrer: "Vis mig først, hvilke værdier der er i kolonnen".

## Øvelse

Start med at importere data: Brug **File Import** i GC2-app til at importere `badevand.parquet`, `kommuner.parquet` og `redningsstier.parquet` til dit schema `ai_xx`. De to øvrige filer i pakken gemmer vi til modul 07. Opret schemaet først, hvis det ikke findes. Brug evt. GC2 Agent til oprettelse af schemaet. Hvis du ikke har et desktop harness (fx Codex), så kan du upload `data.zip` med alle filer.

Prøv derefter disse beskeder i GC2 Agent. Husk at rette `ai_xx` til dit eget schema.

1. Undersøg:
   ```
   Hvilke tabeller er der i schemaet ai_xx, og hvad indeholder de?
   ```
2. Spørg om data:
   ```
   Hvor mange badesteder er der i ai_xx.badevand for hver badevandskvalitet? Og hvor mange har blåt flag?
   ```
   Læg mærke til, at agenten selv finder ud af, hvilke kolonner den skal bruge, og at SQL'en kører uden du skal godkende.
3. En rumlig analyse:
   ```
   Hvilke 10 kommuner i ai_xx.kommuner har flest badesteder fra ai_xx.badevand?
   ```
   Se også på, hvor mange badesteder der i alt er talt med. Passer det med de 1.488 i tabellen? Det vender vi tilbage til i modul 09.
4. En ændring:
   ```
   Giv laget ai_xx.redningsstier titlen "Redningsstier" og en rød, stiplet linje med en bredde på 2 pixels.
   ```
   Nu kommer godkendelses-kortet frem. Læs hvad agenten vil gøre, og godkend. Se resultatet under **Map**.
5. Find en fejl i data:
   ```
   Er der badesteder i ai_xx.badevand, som ligger uden for Danmark? Vis navn og koordinater.
   ```
   Rigtige data har fejl. Agenten kan ikke rette dem med SQL – hvorfor ikke?
6. Prøv en grænse:
   ```
   Opret en ny bruger, som hedder test.
   ```
   Hvad svarer agenten?

Klik på værktøjskaldene i agentens svar for at se, hvilke værktøjer den brugte.
