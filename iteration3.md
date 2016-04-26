Förra veckans arbete blev väldigt snedvridet för mig då jag var i Tasmanien under veckan och missade att kunna jobba med projektet pga dålig internetuppkoppling, eller rättare sagt: ingen 
uppkoppling alls.

När jag kom hem drog jag så igång med projektet igen men jag hade ett problem: jag hade initialt tänkt använda mig av Angular2 för projektet men jag fann det alldeles för svårt att hitta 
bra guider och tutorials för hur man kommer igång samt att den dokumentation som fanns var för TypeScript och jag kände att det redan var tillräckligt med nya grejer jag måste sätta mig in i 
för det här projektet. Så jag slösade lite tid med att läsa om React och försökte till och med leka igång det men det gick inte riktigt som jag ville och jag gillade inte riktigt syntaxen 
så jag bestämde mig för att sätta mig in i AngularJS(1.x) istället och fixade en kurs från Udemy som rekommenderats av några klasskamrater.

Det är av den anledningen som siffran är så pass hög på tiden det tog att bestämma mig för om jag skulle köra Angular eller React. Jag har alltså bakat in lite mer än att bara bestämma mig i 
det tasket, dock tycker jag fortfarande det hör hemma där då jag var tvungen att sätta mig in i ramverket lite mer för att kunna bestämma mig på riktigt.

Sen hade jag även en del problem att få igång Angular på det viset jag ville jobba där jag utnyttjar NodeJSs "require" istället för att ladda varje script i index.html filen. Så jag var tvungen 
fixa browserify och skriva scripts för det vilket inte tog så lång tid i sig men ändå var en bidragande orsak.

Detta kopplat med att jag fortfarande velar på att ändra en del specifikation för mitt projekt är anledningen till att jag ännu inte har uppdaterat min product backlog eller risklista. 
Det är inga stora ändringar jag funderar på utan snarare mindre grejer som att ta bort det tidsgränsade tävlingsmomentet och istället skapa en leaderboard för varje utmaning där de 5 mest gillade 
bidragen visas i rangordning. Jag har även funderat på att lägga till slideshow funktionalitet, att man kan ladda upp flera bilder samtidigt och på så vis skapa bildspel som även de kan få 
"exposure" genom +1. I så fall skulle huvudsyftet med appen ändras till att skapa och visa slides och utmaningen skulle falla till en sekundär funktion. Scope creep vilket jag inte var orolig 
för i min ursprungliga risklista verkar bli ett verkligt problem trots allt.

Efter jag äntligen valde AngularJS och lyckades få det att leka väl med min backend skulle jag välja ett CSS ramverk, jag snubblade in på Foundation och såg att dom hade ett ramverk 
specifikt för appar så jag valde det. Det visade sig dock inte vara så smidigt att komma igång med som jag trott, i alla fall inte om man hade redan hade dragit igång sitt projekt och av någon 
anledning funkade inte require på foundation-apps, modulen hittades inte bland node_modules och fanns ju givetvis inte bland mina egna filer. Så jag hoppade på vanliga Foundation istället. 
Därav den långa tiden för att välja CSS ramverk. Anledningen att jag valde ett så stort ramverk som Foundation var att jag helt enkelt vill skriva så lite CSS/SASS kod som möjligt och mest 
fokusera på funktionalitet.

För nästa vecka planerar jag att komma igång med testning vilket även det är något jag kommer få lägga några timmar på att sätta mig in i. Därefter är planen att jag ska skriva tester för 
all ny funktionalitet och testa mig fram. Det kommer att ta längre tid på det viset men jag kommer få en bättre kod, både mer genomtänkt och mer stabil men framförallt är det väldigt bra att 
kunna skriva tester för framtida jobbmöjligheter. Cash is king.

Vidare ska jag fullt ut bestämma mig om jag ska lägga till slideshows och skriva om min specifikation enligt nya idén.

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 2-Angular/React | Bestäm dig! | Klar | 120 | 1080 |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 180 | - |
| 1-Home | Skapa landing page | Ej Påbörjad | 120 | - |
| 1-Risks | Jobbar vidare med risklista | Påbörjad | 120 | - |
| 2-Stylesheet | Välj CSS framework | Klar | 30 | 180 |
| 2-SASS | Fixa SASS för bättre style sheets | Ej Påbörjad | 120 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 690 | 1260 |
| | | Tid Sedan Föregående Iteration | | 1380 |
| | | Tid Totalt | 2070 | 2640 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 3-Test | Välj test suites för B/E och F/E | Klar | 120 | 120 | 
| 3-Test | Läs om valda test suites och implementera första "test" testerna | Påbörjad | 360 | 450 |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 180 | 60 |
| 3-Pages | Skapa sidorna som behövs | Påbörjad | 120 | 180 |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 120 | - |
| 2-SASS | Installera SASS | Klar | 120 | 30 |
| 3-SASS | Fixa script för SASS - CSS | Klar | 120 | 120 |
| 3-Meny | Skapa nav meny | Klar | 120 | 240 |
| ... | ... | ... | ... | ... |
| | | Summa | 1260 | 1200 |
| | | Tid Sedan Föregående Iteration | | 1380 |
| | | Tid Totalt | 3400 | 4600 |