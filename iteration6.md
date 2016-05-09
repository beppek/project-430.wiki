### Oops!
Förra veckan gick jag långt över tiden. Anledningen var att jag körde fast på diverse grejer samt att jag kände att jag hade en del att hämta igen. Utöver det har vi även tenta i C# i veckan som kommer 
och jag känner att jag kommer behöva lägga starten av veckan åt det så jag vet inte hur mycket tid som kommer finnas över till projektet.

Hur som så kom jag i alla fall rätt så långt med mycket av min kritiska funktionalitet. Jag implementerade signin/signup funktionalitet med Facebook och Google+. Jag började kika på att dra in instagram 
med men bestämde att det var viktigare att komma igång med annan funktionalitet först. Anledningen att jag kikade på SailsJS var att en tutorial jag följde för att logga in mha social media osv 
började använda sig av Sails för att autentisiera (heter det så?) sig på servern men jag bestämde mig för att jag inte alls behövde det och lämnade det därför därhän.

Istället började jag kika på Firebase, det började ju bli dags att bygga upp min databas på riktigt. Men efter att jag kikat lite på det bestämde jag mig för att bara lämna det. Jag har tillräckligt 
med saker jag har fått sätta mig in i (och fortfarande behöver sätta mig in i) så jag körde på med mongoDB på min egen server istället. Firebase får helt enkelt vänta till nästa projekt.

Mitt i veckan kom jag på snilleblixten att istället för att jag själv ska skapa alla nya utmaningar vore det bättre om jag släppte det löst för alla registrerade användare att skapa utmaningar. 
Det bidrar mer till det community jag hoppas kunna skapa och gjorde att jag även spann vidare på lite nya idéer som förhoppningsvis ska hitta in i min product backlog under veckan. Ett exempel är att 
användare ska kunna skicka utmaningar till varandra, men det är funktionalitet som kommer läggas till efter att projekttiden är färdig eller i mån av tid. Just nu är sidan skitful och kommer fortsätta 
vara det ända tills jag har implementerat all kritisk funktionalitet. Därefter tänkte jag lägga lite fokus på att göra det snyggt.

Att skapa möjligheten för användare att skapa nya utmaningar var ungefär lika enkelt/svårt som jag hade väntat mig, men jag hade inte allokerat någon tid för att även kunna läsa in utmaningarna och 
presentera dem på sidan. Bristande planering.

När jag väl hade det klart och skulle sätta mig med bilderna kände jag mig rätt så lost. Jag hade aldrig jobbat med filuppladdning till en server förut och det visade sig vara till och med svårare 
än jag hade räknat med. Jag gjorde det givetvis svårare för mig själv i och med att jag i början försökte skriva det mesta själv. Sen drog jag in lite npm paket som tog hand om det mesta åt mig 
men jag var inte helt nöjd med hur de hanterade filerna och spenderade en hel del tid på att försöka sätta mig in i att skriva en egen middleware för multiparty som skulle spara filerna just dit jag 
ville. Det gick tyvärr inte bra alls så i slutändan fick jag nöja mig med att flytta bilderna från ursprungsplatsen till dit jag ville spara dom.

Nästa problem var sen att läsa in bilderna och visa dom. Det gick i och för sig relativt smidigt, speciellt i jämförelse med hur lång tid det tog att kunna ladda upp bilderna.

Jag la även till lite attribut till databasobjekten för användare, utmaningar och bilder. Det tog ett tag innan jag lyckades klura ut att man var tvungen att sätta nästlade attribut inom citationstecken 
om man vill kunna inkrementera dom. Jag har plan på att lägga till lite mer info för bilderna, tex tänkte jag att man ska kunna spara vilken utrustning som har använts för att ta bilden och i framtiden 
ska jag även kunna läsa ut exif data från bilden, men det får ligga utanför scope för detta projektet.

Till nästa vecka har jag planerat lite mindre, men kommer eventuellt lägga till lite mer beroende på om jag hinner. Viktigast är att man ska kunna "rösta" på bilder och utmaningar man gillar och därefter 
ska man kunna se en ledartavla för varje utmaning där de mest populära bidragen visas. Röstningen ska vara öppen för alla men man ska bara kunna rösta en gång. Finns det tid över ska jag försöka dyka 
in i testningen lite men jag har lagt det lite på hyllan och kommer troligen bara skriva dokumentation för manuella tester (vilka jag har gjort kontinuerligt men varit otroligt dålig på att dokumentera).

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | 60 |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 5-Register/Login | Registrera/login med hjälp av social media | Klar | 360 | 820 |
| 5-Challenges | Skapa möjlighet att skapa utmaningar | Klar | 240 | 265 |
| 5-Challenges | Visa utmaningarna på sidan | Klar | - | 140 |
| 5-Images | Kunna ladda upp bilder och koppla till rätt utmaning | Klar | 480 | 840 |
| 5-Firebase | Läs på och integrera Firebase | Klar | - | 60 |
| 5-SailsJS | Läs om SailsJS | Klar | - | 30 |
| 5-Documentation | Iterationsplanering | Klar | 60 | 30 |
| ... | ... | ... | ... | ... |
| | | Summa | 1260 | 2245 |
| | | Tid Totalt | 7160 | 8145 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 6-Images | Gå till bilden när man ser den i challenge feeden | Ej Påbörjad | 60 | - |
| 6-Star | Kunna ge like/plus/stjärna whatever till bilder och utmaningar | Ej Påbörjad | 180 | - |
| 6-Leaderboard | Visa ledartavla för varje utmaning | Ej påbörjad | 360 | - |
| 6-Documentation | Iterationsplanering | Ej Påbörjad | 60 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 780 | - |
| | | Tid Totalt | 8925 | - |