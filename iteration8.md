I vanlig ordning visade jag mig vara urkass på att planera. Nästan allt sprängde planeringen, eller så tog det kortare tid. Sen kom jag givetvis på flera andra grejer under veckans gång som jag 
tyckte verkade viktiga att använda mig av och att dom måste in nu innan projektet blir färdigt. Till exempel kan det ju vara bra att kunna uppdatera sina bilder och utmaningar så man slipper radera 
dom bara för att man gjort något fel någonstans. Sen tänkte jag att det var bäst att lägga till kategori innan det blev för sent.

Detta är dock första veckan jag inte är helt säker på att timern stämmer. Jag hoppade ganska mycket mellan olika tasks och glömde ställa om min toggl, det gick även långa stunder då jag helt glömde bort 
att ens starta min timer.

Jag stötte på vissa problem som fick tiden att springa iväg. Till exempel hade jag problem att få till https på min server, mest pga att jag inte riktigt visste hur man gjorde men nu har jag i alla 
fall lyckats lösa det och har en B rating på SSL labs. Jag ska försöka öka upp den till en A+ rating inom kort men just nu har jag viktigare saker att lägga tiden på.

Jag fick även problem med mina web sockets när jag gick över till https, detta för att jag glömde att jag använde en minifierad version av min js bundle på digital ocean och jag glömde bygga om 
och minifiera den nya. Nu är dock det löst och jag kör nu ett script även när jag utvecklar lokalt som gör att jag alltid använder mig av den minifierade filen. Det tar dock lite extra tid att bygga 
men kan vara värt att veta att den nya funktionaliteten jag har skrivit fungerar i miniferad version.

Jag har fortsatt att rigoröst testa all ny funktionalitet och omskriven kod för att se hur pass bra den håller. Till exempel har jag för närvarande ett problem med min meny att den inte vill öppna och 
stänga ordentligt utan ibland får för sig att stänga sig direkt trots att den egentligen ska öppnas. Det sedan jag skrev om koden och gjorde mig av med jQuery. Istället använder jag numera endast 
angular men som sagt är det just nu buggigt.

En annan anledning till att jag började göra om menyn - utöver optimisering i färre http requests - är att jag inte gillar min toolbar, specifikt på mobile där den ofta "faller sönder".

Därför står att strukturera om menyn och att fixa till sidan för mobile högst på listan för denna veckan.

Jag har även fortsatt lägga till grejer som jag tänkte jobba vidare med för sidan. Det har varit ett väldigt roligt projekt och jag vill inte att det ska bli liggandes och självdö.

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 7-Städa kod | Städa upp min kod, skriva om allt Angular så jag kan minifiera det | Klar | 180 | 120 |
| 7-SASS | Snygga till sidan lite | Påbörjad | 240 | 660 |
| 7-Deploy to DO | Lägga upp sidan skarpt på Digital Ocean | Klar | 240 | 325 |
| 7-Testdokumentation | Uppdatera min testdokumentation | Påbörjad | 180 | 120 |
| 7-Real Time | Fixa realtid för nya utmaningar och nya bilder | Påbörjad | 180 | 360 |
| 7-Documentation | Iterationsplanering | Klar | 60 | 60 |
| 7-Refactor Menu | Göra mig av med jQuery dependency | Påbörjad | - | 120 |
| 7-Refactor URL | Göra om challenge url till titel istället för id | Klar | - | 120 |
| 7-Update | Lägga till funktionalitet för att uppdatera bilder och utmaningar | Klar | - | 300 |
| 7-Category | Välja kategori för utmaningar. Sparas även på bilder | Klar | - | 120 |
| ... | ... | ... | ... | ... |
| | | Summa | 780 | 2305 |
| | | Tid Totalt | 11170 | 12275 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 8-Menu | Strukturera om meny och toolbars | Påbörjad | 360 | - |
| 8-Responsive | Fixa till sidan så den presenteras väl i mobile | Påbörjad | 240 | - |
| 8-Feed | Snygga till challenge feed så det inte är en scroll utan istället en slide | Ej Påbörjad | 240 | - |
| 7-Testdokumentation | Uppdatera min testdokumentation | Påbörjad | 180 | - |
| 7-Documentation | Iterationsplanering | Ej Påbörjad | 60 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 1200 | - |
| | | Tid Totalt | 13475 | - |