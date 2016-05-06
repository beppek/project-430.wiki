Senaste iterationen hade jag stora förhoppningar att hinna med en massa, sen kom jag ihåg att tjejen hade intervju på svenska ambassaden i Canberra - där försvann 2 dagar.
Så fort jag kom hem hade jag även blivit uppraggad att spela Australiensiska mästerskapen i innebandy, vilket jag inte gärna kunde säga nej till. Turneringen skulle vara i utkanten av Melbourne 
och vi skulle vara klara med våra matcher senast kl 14 varje dag. Tyvärr hade jag inte riktigt räknat in att det skulle ta mig över 2 timmar att komma hem och då helt utmattad.

Så med den fantastiska starten - där jag knappt fick något gjort alls under hela veckan - gick jag in med allt jag hade på Söndagen och hämtade väl in ca 12 timmar där. Jag hade hittat en tutorial 
som verkade lovande på Pluralsight där man skulle implementera login funktionalitet i Angular med hjälp av egen samt social (Google+ osv) men tyvärr använde han sig av grunt till allt vilket 
då innebar att jag var tvungen att pausa alla videor hela tiden och klura ut själv vad jag skulle göra. Han hade dessutom skrivit sin backend på ett annat vis vilket gjorde det väldigt svårt för mig 
att hänga med då jag var tvungen att pausa mer och mer för att kunna skriva om och anpassa för min egen app. Det medförde den positiva sideffekten att jag lärde mig desto mer men med nackdelen att 
allt tog betydligt mycket längre tid och att jag var tvungen att göra om vissa saker flera gånger. I skrivande stund har jag nästan helt gett upp att kunna följa den tutorialen till slutet dels pga 
att jag inte känner att den hjälper mig mer i nuläget än att helt försöka själv och dels för att den börjar verka outdated och den sista biten (OAuth) inte stämde överrens med verkligheten.

Resultatet är ju dock att jag har en fungerande registrering med in och ut loggning, nästa steg blir att införa inloggning med Google+ och Facebook. Gärna med Passport vilket verkar göra hela grejen 
rätt så mycket enklare.

Att jag inte gav mig på att försöka skriva några Angular tester hade nog mer att göra med min dåliga smak jag fick för tester när jag bankade huvudet mot väggen veckan innan.

Förhoppningen nu inför veckan som kommer är att jag kan få färdigt inloggningen så att jag kan börja testa funktionalitet att ladda upp bilder. Jag måste nämligen sätta mig och försöka eliminera en 
av mina större risker: att lösa hur bilderna ska sparas och kopplas till utmaningarna. Det har gått väldigt lång tid hittills åt att sätta mig in i ramverk och tester vilket gjort att jag ligger 
lite längre efter rent konstruktionsmässigt än jag hade väntat mig. Av den anledningen kommer jag lägga tester åt sidan för tillfället, jag kommer fortfarande ha kvar målet i iterationsplanen men 
utan någon allokerad tid tills vidare. Det verkar tyvärr just nu mer troligt att jag kommer behöva göra manuella tester, jag som hade hoppats kunna komma undan med mindre dokumentation och mer kod, 
även om det är testkod.

_Edit:_ Medan jag satt och skrev ner en förklaring över hur jag tänkte mig att appen skulle fungera kom jag på snilleblixten att jag inte alls behöver skapa några utmaningar alls utan att det vore bättre 
om jag ger användarna själva den möjligheten. Då blir det just det användarcentrerade community jag är ute efter.

### Tidsrapportering
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | 360 | 0 |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 180 | 0 |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 120 | 0 |
| 4-Register | Implementera funktionalitet för att logga in (Social + egen) | Klar | 420 | 840 |
| 4-Login | Login funktionalitet | Klar | 120 | 340 |
| 4-Documentation | Iterationsplanering | Klar | 60 | 60 |
| 4-Handledning | Handledning | Klar | 60 | 60 |
| ... | ... | ... | ... | ... |
| | | Summa | 1260 | 1300 |
| | | Tid Totalt | 5860 | 5900 |

### Mål
| Krav | Uppgift | Status | Skattad Tid (minuter) | Verklig Tid (minuter) |
|------|---------|--------|-------------|-------------|
| 4-Test | AngularJS test - implementera första testet | Ej Påbörjad | - | - |
| 1-Product Backlog | Product backlog skall jobbas vidare med | Påbörjad | 60 | - |
| 1-Risks | Jobba vidare med risklista | Påbörjad | 60 | - |
| 5-Register | Registrera med hjälp av social media | Ej Påbörjad | 240 | - |
| 5-Login | Login mha social media | Ej Påbörjad | 120 | - |
| 5-Challenges | Skapa möjlighet att skapa utmaningar | Ej Påbörjad | 240 | - |
| 5-Images | Kunna ladda upp bilder och koppla till rätt utmaning | Ej Påbörjad | 480 | - |
| 5-Documentation | Iterationsplanering | Ej Påbörjad | 60 | - |
| ... | ... | ... | ... | ... |
| | | Summa | 1260 | - |
| | | Tid Totalt | 7160 | - |