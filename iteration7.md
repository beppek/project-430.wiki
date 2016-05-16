Jag hade planerat för att få ganska lite gjort denna veckan då jag räknade med att Examination 2 i Objekt Orienterad Programmering skulle ta mer tid än den gjorde, det gick dock relativt smidigt så 
jag lyckades ändå klämma in nästan 18 timmar under veckan - det mesta på helgen. Jag kom på en del saker jag ville göra innan jag kunde gå vidare till nästa iteration så jag la till dem, dock var dom 
inte inplanerade bara inrapporterade.

Jag har gjort ganska stora framsteg och är nu klar med all min kritiska funktionalitet förutom att rapportera brott mot upphovsrätten. Jag är lite osäker på hur jag ska ta hand om det än. Som jag 
funderar just nu kommer jag antingen ha en kontakt som folk kan kontakta angående upphovsrättsbrott och så har jag en superuser som direkt kan radera inlägg som rapporteras. Längre fram kan jag då 
istället skapa en funktion som automatiskt sammanställer en rapport på de bilder som flaggats som upphovsrättsbrott.

Jag är lite osäker på om jag ska hoppa på kommentarer just nu eller om jag ska avvakta. Jag känner att det vore häftigare att istället dra in någon form av realtidsflöde som underrättar användare om 
när nya utmaningar skapas och när nya bilder laddas upp. Kommentarerna kan komma senare, speciellt eftersom de kräver lite moderation och att man ska kunna rapportera övergrepp i kommentarerna. Där 
tänkte jag mig i och för sig en lösning som är helt styrd av communityt. Om du är skaparen till bilden i fråga kan du direkt flagga kommentaren som övergrepp vilket automatiskt raderar kommentaren. 
Om inte skaparen till bilden flaggar en kommentar kan ändå resten av communityt flagga den och om 5 eller 10 olika användare har flaggat den som inappropriate kommer den automatiskt raderas. Men det 
blir nog ett sommarnöje det.

Eftersom vi ligger i sista veckan av construction fasen måste jag satsa på att få ut en app som ser funktionell ut samt städa en massa i min stökiga kod. Tiden som blir över ska jag lägga på att 
åtminstone kunna dra in nya bidrag i utmaningsvyn i realtid samt även i vyn för alla utmaningar när nya utmaningar skapas. Jag ska även försöka skriva ner min teststrategi och dokumentation över hur 
jag kontinuerligt har gjort manuella tester. Så det blir även en del fokus på att få det i ordning. Angular tester får utebli dessvärre, jag har haft allt för mycket annat jag varit tvungen att sätta 
mig in i och har helt enkelt inte hunnit.

Jag kommer dock troligen att springa långt över 20 timmar nästkommande vecka så vem vet, det är mycket möjligt att jag hinner med desto mer. Jag skulle gärna vilja göra mig av med mitt beroende av 
jQuery och Foundations JavaScript, det känns rätt överflödigt och det är väldigt lite dom gör, jag har bara inte haft tid att skriva om det. Dock kanske det får bli en sommaroptimering. Klart är i 
alla fall att jag kommer fortsätta jobba med det här projektet vid sidan av. Det har varit oerhört lärorikt hittills och kommer bara erbjuda mer utmaningar när det ligger live.

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 6-Images | Gå till bilden när man ser den i challenge feeden | Klar | 60 | 30 |
| 6-Vote | Kunna ge like/plus/stjärna whatever till bilder och utmaningar | Klar | 180 | 495 |
| 6-Leaderboard | Visa ledartavla för varje utmaning | Klar | 360 | 120 |
| 6-Unvote | Kunna avregistrera sin röst på foton och utmaningar | Klar | - | 180 |
| 6-Delete images | Kunna radera de bilder man själv har lagt upp | Klar | - | 100 |
| 6-Delete challenges | Kunna radera de utmaningar man själv har lagt upp | Klar | - | 60 |
| 6-Documentation | Iterationsplanering | Klar | 60 | 60 |
| ... | ... | ... | ... | ... |
| | | Summa | 780 | 1045 |
| | | Tid Totalt | 9705 | 9970 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 7-Städa kod | Städa upp min kod, skriva om allt Angular så jag kan minifiera det | Påbörjad | 180 | - |
| 7-SASS | Snygga till sidan lite | Påbörjad | 240 | - |
| 7-Deploy to DO | Lägga upp sidan skarpt på Digital Ocean | Ej Påbörjad | 240 | - |
| 7-Testdokumentation | Uppdatera min testdokumentation | Ej Påbörjad | 180 | - |
| 7-Real Time | Fixa realtid för nya utmaningar och nya bilder | Ej Påbörjad | 180 | - |
| 7-Documentation | Iterationsplanering | Ej Påbörjad | 60 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 1200 | - |
| | | Tid Totalt | 11170 | - |