Jag har identifierat följande risker inför upptakten av projektet. Vissa risker så som "scope creep" är en 
löpande som mest handlar om att vara medveten om för att undvika. Andra risker kan enkelt betas av direkt 
men är likväl viktiga att lösa redan i inledningsskedet.

### 1. Problem med bilduppladdning
Jag satsar på drag and drop funktionalitet för att ladda upp bilder men behöver även det gamla klassiska 
altarnativet att bläddra efter filen på hårddisken. Risken här ligger mest i min egen oerfarenhet att skapa 
det här systemet från scratch.

- **Sannolikhet:** 2
- **Konsekvens:** 5
- **Prio:** 10 - **Hög**

#### Bevakningsstrategi
Bevakningen av denna risk är väldigt enkel. Det handlar bara om att kontinuerligt testa funktionaliteten. 
Eftersom det här är ett individuellt projekt är jag den ansvariga.

#### Konsekvensstrategi
Det är dessvärre inte mycket som kan göras för att minska konsekvensen av risken. Om inte uppladdning av bilder 
fungerar fallerar hela applikationen.

#### Sannolikhetsstrategi
Som väl är så är detta en enkel risk att förebygga. Jag har inte hunnit sätta mig in i detaljerna än men jag har 
sett npm paket med drag and drop funktionalitet för filuppladdning. Resten är upp till mig att förebygga 
med hjälp av kunskap.

### 2. Slut på lagringsutrymme
Att jobba med bildfiler innebär en risk i att få slut på lagringsutrymme. När många stora bildfiler laddas 
upp kan det snart innebära att lagringen fylls upp. En extra risk med den här är att den initialt har mycket 
låg sannolikhet men ju längre applikationens livslängd håller och ju fler användare som attraheras 
just större blir risken.

- **Sannolikhet:** 2
- **Konsekvens:** 4
- **Prio:** 8 - **Medel**

#### Bevakningsstrategi
Bevakningen av den här risken bör skötas kontinuerligt. Helst skulle en automatisk varning skickas ut 
när lagringsutrymmet fylls över förutbestämda gränser (ie 25%, 50%, 75%, 90%, 95%) så att mer lagringsutrymme 
kan införskaffas.

#### Konsekvensstrategi
Konsekvenserna av att utnyttja hela lagringsutrymmet är inte fatalt för applikationen i första skedet, 
dock innebär det att inga nya bidrag kan tillkomma och applikationen stagnerar och slutligen dör ut.
Om lagringsutrymmet skulle fyllas kan man införskaffa extra lagringsutrymme, antingen manuellt eller genom 
att man är kopplad till en tjänst som automatiskt utökar lagringsutrymmet i takt med att applikationen växer.

#### Sannolikhetsstrategi
Det finns en enkel strategi att tillämpa för att minska sannolikheten att lagringsbrist inträffar och det 
är helt enkelt att automatiskt öka utrymmet om det börjar bli lågt. Det andra alternativet är att manuellt 
öka utrymmet.

Det finns även något som kan göras för att minska sannolikheten att vi ens behöver öka vårt lagringsutrymme 
och det är att sätta en gräns på storleken på filuppladdningar samt att komprimera/minifiera de bildfiler som 
laddas upp. Här måste det dock avvägas mot kvaliteten på bilderna som ej får bli lidande.

Jag har även funderat på att endast lagra filerna under en bestämd tid. Tanken med den här appen är inte att 
skapa en bildbank utan endast att ge möjlighet för fotografer att utvecklas. Om en uppladdad bild endast sparas i 
30 dagar (så länge den inte vinner sin veckas utmaning) så kan man avsevärt minska lagringsutrymmet som krävs.

### 3. Personliga övergrepp i kommentarerna
En stor risk när man tillåter användare att kommentera fritt utan att varje kommentar skall godkännas är att 
kommentarerna missbrukas till bland annat personliga övergrepp, påhopp eller rasistiska och sexistiska uttal.

- **Sannolikhet:** 2
- **Konsekvens:** 3
- **Prio:** 6 - **Medel**

#### Bevakningsstrategi
Då hela planen med applikationen är att göra den så användarstyrd som möjligt med så lite inblandning från 
min sida som möjligt kommer jag lägga till en möjlighet att rapportera kommentarer. 

#### Konsekvensstrategi
Konsekvenserna av att kommentarsfältet får löpa amok är större än man tror. Det är inte nådastöten för 
applikationen men om användarna slutar känna sig välkomna kommer de snart att söka sig någon annanstans.
Därför är det viktigt att ta rapporteringar på allvar och utreda alla rapporteringar som inkommer. 
Man får då överväga om den rapporterade användaren skall varnas, stängas av eller om rapporteringen helt enkelt 
var "överkänslig" (i brist på bättre ord). Oavsett vad skall varje användare som laddar upp en bild kunna 
välja att ta bort kommentarer som denne önskar - även utan att kommentaren i sig behöver rapporteras.

Om en kommentar får fler än ett visst antal (TBA) rapporteringar av andra användare, 
även om användaren som laddade upp bilden i första läget ej rapporterat skall kommentaren automatiskt tas bort.

#### Sannolikhetsstrategi
Genom att uppmuntra en varm och god ton där man lägger fokus på att ge tips, stöd och virtuella high fives kan 
man minska risken för att övergrepp sker i kommentarsfältet. Att även riskera avstängning för övergrepp kan 
även det minska risken. Ett annat knep är att få användare att använda sina riktiga namn, t ex genom att logga 
in med Facebook, då man oftast är mindre benägen att gå över gränsen om man måste visa sitt riktiga namn. 
Risken försvinner dock ej helt och problemet är att man här skulle stänga ute alla användare som ej använder 
Facebook. Det är givet inte ett högt antal, men en grupp jag inte vill diskriminera. Av den anledningen är 
inloggning uteslutande med Facebook ej att föredra.

### 4. Scope Creep
En risk som finns med alla projekt är så kallad Scope Creep: risken att man lägger till funktionalitet i all 
oändlighet.

- **Sannolikhet:** 1
- **Konsekvens:** 2
- **Prio:** 2 - **Låg**

#### Bevakningsstrategi
Som väl är så kan man enkelt bevaka om man börjar råka ut för Scope Creep. Det handlar bara att ha koll på 
om man skjuter till mer nya krav än man kan lösa varje iteration. Börjar man även falla efter den ursprungliga 
planeringen ska man även fundera över om man råkat Scope Creepa sig själv.

#### Konsekvensstrategi
Om jag skulle Scope Creepa mig själv får jag börja se över prioriteten på varje krav jag har listat och 
fokusera i första hand på de med hög prio då de är nödvändiga för själva funktionaliteten av sidan. 
Därefter kan jag börja beta av de krav som har lägre prio på min lista och så vidare.

#### Sannolikhetsstrategi
För att minska sannolikheten för Scope Creep handlar det mest om att hålla god planering och inte låta sig 
ryckas med för mycket bara för att man kommer på något som skulle kunna vara häftigt. Det får istället läggas 
in i Produktbackloggen och implementeras eftersom. Då Scope Creep inte direkt är ett problem jag har råkat ut 
för särskilt mycket tidigare känns det som om jag är ganska bra på att minska den risken automatiskt då jag 
är bra på att hålla fokus genom projekten.

### 5. Inlogging
En risk jag måste lösa är hur jag ska sköta inloggning/registrering av användare i applikationen.

- **Sannolikhet:** 1
- **Konsekvens:** 4
- **Prio:** 4 - **Låg**

#### Bevakningsstrategi
Se till att inloggning fungerar kontinuerligt.

#### Konsekvensstrategi
Om inloggning slutar fungera måste det lösas för att applikationen skall fungera.

#### Sannolikhetsstrategi
För att minska risken för problem med inloggning och risken med att ha en databas med användare kan man 
låta användare registrera sig och logga in med hjälp av Facebook, Google+, Twitter och dylikt.

