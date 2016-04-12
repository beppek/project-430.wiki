Förra veckans iteration gick inte riktigt som jag hade tänkt. Jag lyckades dra igång utvecklingsmiljön med en vagrant maskin, 
och kickade igång servern i Node med Express. Problemen började dock dyka upp när jag började läsa om Angular2. 
I stort sett all dokumentation är i TypeScript, ett subset av JavaScript som jag inte har bekantat mig med än. Jag har 
kikat lite på TS och det verkar inte vara särskilt svårt att sätta sig in i men det innebär ytterliggare något jag behöver 
lära mig för att komma igång med Angular2.

Jag gick hur som helst igenom getting started tutorial som fanns på Angular2s officiella sida, den var den enda som var 
tillgänglig i vanlig JavaScript. Det tog ett tag för mig att skriva om den för en express server eftersom tutorialen var skriven 
för lite-server npm paketet. Men det visade sig vara relativt enkelt om jag delade upp server och klient kod i 2 olika lager. 
Även om jag inte skulle jobba med Angular så skulle jag nog fortsätta med den uppdelningen, it just makes sense.

Ovanpå det är Angular2 inte riktigt färdigt än så vissa detaljer kan komma att ändras, vilket har fått mig att fundera på 
om det är värt att lägga mödan på att sätta mig in i det just nu. Ju mer jag läste ju mer kände jag att det är ett stort berg 
att bestiga, speciellt med tanke på att jag både behöver lära mig Angulars specifika ramverkssyntax samtidigt som jag på ett 
eller annat vis måste sätta mig in i TS, även om jag inte skriver koden i TS måste jag lära mig tillräckligt för att kunna läsa 
dokumentationen och sen implementera om i JS, vilket betyder att jag behöver kunna i stort set lika mycket som för att skriva 
all koden i TS från början.

Så jag började jämföra React och Angular lite mer. Jag är fortfarande lite mer intresserad av att lära mig Angular eftersom det 
faktiskt är ett ramverk medan React bara är ett bibliotek. Men React har den stora fördelen att man skriver det som vanlig 
JavaScript med mycket mindre specifik syntax och sen bara behöver lära mig JSX vilket verkar vara XML i stort sett. Det låter 
med andra ord som att det skulle gå snabbare att lära sig mer av React. Dock verkar Angular vara ett större och mer kraftfullt 
verktyg, men som sagt med en betydligt mycket längre inlärningstid.

Jag hade hoppats kunna snacka med handledaren om det på handledningstiden men då jag är på resande fot i Tasmanien denna veckan 
lyckades jag inte få tag i internetuppkoppling i tid (det tog mig 2 dagar att få internetuppkoppling i längre än 5 minuter).

Jag är fortfarande osäker på vilket jag ska satsa på, jag är mer sugen på Angular2 men känner att det finns risk att jag inte 
hinner klart i tid pga att det är så mycket nytt jag måste lära mig och dokumentationen är relativt sparsam i jämförelse med 
React. Jag är inte så intresserad av att sätta mig in i Angular1 först, det känns som om det är en del jag kommer behöva lära 
om i vilket fall som helst.

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 0-Vision | Visionen skall färdigställas | Klar | 120 | 30 |
| 0-Product Backlog | Product backlog skall påbörjas | Påbörjad | 180 | 150 |
| 0-Tech | Undersök teknikerna definierade i visionen | Påbörjad | 240 | 180 |
| 0-Risks | Börja utforma risklista | Påbörjad | 120 | 180 |
| ... | ... | ... | ... | ... |
| | | Summa | 660 | 540 |
| | | Tid Sedan Föregående Iteration | | 0 |
| | | Tid Totalt | | 540 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 1-Vagrant | Vagrant maskin för utvecklingsmiljön innehållande Node, MongoDB och Redis | Påbörjad | 180 | 120 |
| 1-Server | Skapa servern i Node med Express | Ej Påbörjad | 120 | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 180 | - |
| 1-Mockup | Designa mockup | Påbörjad | 180 | 120 |
| 1-Angular | Läs om vad som behövs för set-up | Ej Påbörjad | 120 | - |
| 1-Home | Skapa landing page | Ej Påbörjad | 120 | - |
| 1-Risks | Jobbar vidare med risklista | Påbörjad | 120 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 1020 | |
| | | Tid Sedan Föregående Iteration | | 540 |
| | | Tid Totalt | 1560 | |