Förra veckan lades rätt mycket tid på att sätta mig in i testning vilket gick sådär. Att testa mina express routes i 
Node var relativt enkelt så snart jag lärt mig hur det fungerar. Att testa AngularJS var desto svårare och det som stal 
merparten av tiden för mig, ganska mycket då jag inte riktigt hade särskilt mycket förståelse för testning alls och 
verkligen skulle önska att vi hade haft åtminstone en lektion i hur man skriver tester.

Just med AngularJS hade jag svårt att få till Jasmine att läsa de tester jag skrivit och jag hade väldigt svårt att 
hitta några hjälpliga tutorials på ämnet, det mesta jag hittade verkade anta att man redan hade ganska god kunskap 
om att skriva tester eller att man använde sig av någon yeoman generator med grunt eller gulp som automatiskt 
genererar ett nytt test när man genererar en ny controller/directive/whatever och automatiskt koppplar testerna att köras 
med scripts. Till slut började allt bara snurra och jag fick ont i huvet så jag satte mig och designade menyn istället 
och började jobba med att implementera funktionalitet för att registrera nya användare och kunna logga in.

Jag skapade även de flesta sidor jag tänker mig att jag kommer behöva men jag har inte hierarkin klar än. Tex ska inte 
upload ligga i huvudmenyn utan under varje challenge i sig. Sign up ska givetvis inte synas om man redan är inloggad.

När jag hade skrivit de första Node testerna märkte jag att det sättet jag hade skrivit mina route på gav en status 200 på 
_alla_ requests, även de sidor som inte fanns. Det var för att jag använde mig av "*". Så jag skrev om till att istället 
route-a efter "/" och sen reroute-a alla requests på sidor som finns i Angular fast med hashbang. Dvs om man gör 
request till /challenges utan # så ska man få en redirect till #/challenges osv. Detta gjorde att jag nu kan testa att 
mina server routes fungerar som dom skall och användare får fram den sida de förväntar sig även om hashbanget faller 
bort av någon anledning.

Vidare fixade jag SASS för enklare stylesheets och scripts som skrev om til CSS.

### Tidsrapportering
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

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | 360 | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 180 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 120 | - |
| 3-SASS | Fixa script för SASS - CSS | Klar | 120 | 120 |
| 4-Register | Implementera funktionalitet för att logga in (Social + egen) | Påbörjad | 420 | - |
| 4-Login | Login funktionalitet | Ej Påbörjad | 120 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 1260 | 1200 |
| | | Tid Sedan Föregående Iteration | | 1380 |
| | | Tid Totalt | 3400 | 4600 |