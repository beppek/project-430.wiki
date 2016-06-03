# Post Mortem - ShutterSnappy
_Titel:_ ShutterSnappy

_Författare:_ Beppe Karlsson

_Datum:_ 3/6 - 2016

## Abstrakt
Denna rapport handlar om ett projekt i kursen Individuelt Mjukvaruutvecklingsprojekt som gick April - Juni 2016.
Rapporten beskriver utvecklingen av en webbapp som låter registrerade användare skapa och delta i öppna fotoutmaningar i syfte att förbättre sina kunskaper inom foto.
Appen är skapad som en fullstack JS app med NodeJS och ExpressJS för servern och AngularJS för klienten. Realtidsuppdateringar hanteras med hjälp av Socket.io coh databasen är MongoDB.
I rapporten diskuteras fördelar och nackdelar med AngularJS och att skapa en fullstack JS applikation för webben.

## Inledning och Bakgrund

![ShutterSnappy logo image](img/logo-min.png)

### Syfte
Syftet med projektet är att fylla ett hål i foto-communityt online. Det finns många sidor som listar utmaningar man kan ge sig själv varje vecka men ingen som även ger återkoppling.
Därför siktar ShutterSnappy på att fylla ut det hålet och skapa ett bra community för fotografer att utvecklas och dela med sig av sina bilder och kunskap för att tillsammans lära av varandra.

### Arbetssätt
Arbetssättet för projektet var en iterativ process där vi varje vecka hade möte med en handledare och gick igenom föregående veckas jobb samt berättade vad vi skulle göra under veckan som 
började. Vi var indelade i grupper med andra studenter vars projekt använde sig av liknande tekniker som våra vilket gjorde det möjligt för oss att diskutera i grupp och hjälpa varandra. 

### Genomförande
Projektet består av 2 delar:

- Server
- Klient

_Servern_ är skapad i NodeJS med hjälp av ramverket ExpressJS. Databasen är en NoSQL MongoDB. Denna kombination av teknik gör servern snabb och enkel att jobba med.
_Klienten_ är skapad i ramverket AngularJS, ett kraftfullt front end ramverk i MVC struktur. 

### Teknik
Appen är skapad med hjälp av följande tekniker.

**[Foundation](www.foundation.zurb.com)**
Ett CSS ramverk utvecklat av en designbyrå. Valet föll på Foundation då Bootstrap är det allra vanligaste idag och jag ville utforska det näst största alternativet.

**[SASS](http://sass-lang.com/)**
Ett CSS extension language vilket ger dig extra möjligheter i utvecklingen av din front end design. Jag använde mig av node-sass för det här projektet vilket fungerade otroligt smidigt.

**[NPM](www.npmjs.com)**
En package manager för JavaScript

**[AngularJS](www.angularjs.org)**
Ett JavaScript ramverk med kraftfull 2 way data binding vilket gör det snabbt och enkelt att uppdatera data mellan modell och vy. Valet föll på AngularJ1.5 då Angular2 vid projektets 
start ännu endast låg i beta. All dokumentation var även skriven för TypeScript vilket jag snabbt insåg att jag inte skulle ha tid att sätta mig in i.

**[UglifyJS](https://github.com/mishoo/UglifyJS2)**
Ett minifieringsverktyg för JavaScript vilket minskar storleken på dina script filer avsevärt.

**[NodeJS](www.nodejs.org)**
NodeJS är en JavaScript runtime byggt på Chromes V8 motor vilken möjliggör utveckling i JS även på serversidan.

**[ExpressJS](www.expressjs.com)**
Ett snabbt ramverk för NodeJS som gör det enkelt att skapa en server i Node.

**[MongoDB](www.mongodb.com)**
En NoSQL databas

**[Redis](www.redis.io)**
En in-memory databas som i detta projektet används för att hålla en session i minnet.

**[Socket.io](www.socket.io)**
En realtidsmotor som använder sig av websockets.

**[Digital Ocean](www.digitalocean.com)**
En molnservice för att hosta dina servertjänster.

**[Github](www.github.com)**
Versionshantering

**[WebStorm](https://www.jetbrains.com/webstorm)**
IDE

**[Vagrant](www.vagrantup.com)**
Utvecklingsserver för att köra lika konfiguraion oavsett operativssystem.

**[Oracle VM VirtualBox](www.virtualbox.org)**
Ett virtualiserings verktyg

### Bilder
![landing page screenshot](img/langing.jpg)
![signin view screenshot](img/signin-view.jpg)
![signup view screenshot](img/signup-view.jpg)
![challenges view screenshot](img/challenges-menu.jpg)
![save challenge view screenshot](img/save-challenge.jpg)
![upload view screenshot](img/upload.jpg)
![image view screenshot](img/image-view.jpg)
![update image view screenshot](img/update-img.jpg)
![leaderboard view screenshot](img/leaderboard.jpg)

## Positiva Erfarenheter
En väldigt positiv erfarenhet var att lägga till diverse scripts in package.json som hanterar tasks vilket sparar både tid och onödig frustration i form av till exempel att man glömmer 
bygga CSS och JS filer med SASS och Browserify.

Det för mig vidare till nästa smidighet: SASS vilket gör det oerhört mycket enklare och smidigare att jobba med CSS. Även om jag fortfarande är långt ifrån att använda all kraften i SASS 
gör det lilla jag använder den till att det blir många gånger enklare att skriva CSS kod, ofta med många färre rader.

Efter den hårda inlärningskurvan visade sig AngularJS vara fantastiskt. Det blev väldigt enkelt att utföra operationer och jag kunde helt utesluta jQuery då det redan finns en inbakad 
version i AngularJS. Angulars koppling mellan controller och view gjorde det väldigt enkelt att läsa in data från databas/server och överföra det till vyn.

Efter att jag minifierat min källkod och skrev om uppladdningsfunktionen till att förminska alla bilder blev min app väldigt snabb att ladda, även på mobil med lite sämre uppkoppling. 
En single page applikation i Angular är definitivt att rekommendera för den som vill ha en snabb och kraftfull sida. Det kan dock ta lång tid varje gång man måste "bygga" om sidan när en 
ny ändring har gjorts. Man kan minska antalet gånger man måste bygga om och testa manuellt med hjälp av automatiska tester.

En annan positiv erfarenhet var hur projektet ändrade form under utvecklingens gång. Efter varje iteration när jag satt och funderade på hur nästa steg skulle utvecklas kom jag ofta 
på en ny idé. Till exempel var det från början tänkt att jag skulle skappa alla utmaningar i förväg och att dom endast skulle vara öppna en kort tid (en vecka eller en månad) och därefter 
skulle en vinnare koras. Men efter att ha presenterat min idé för folk gång på gång ändrade jag alltid småsaker och vips skulle varje utmaning fortsätta hållas öppen så ingen skulle 
missa chansen att få delta och klättra i rankningen. Nästa idé blev att jag istället skulle öppna upp skapandet av utmaningar till alla som är medlemmar. Detta ger en mer interaktiv app 
där användarna själva får mer kontroll.

## Negativa Erfarenheter
Den största negativa erfarenheten var att jag aldrig riktigt löste det där med automatiserade tester. Jag implementerade endast ett fåtal för servern. Anledningen att jag övergav dom var 
att jag redan hade så mycket nytt att sätta mig in i med Angular, hantering av uppladdade bilder och inloggning med Facebook och Google+ att jag helt enkelt inte hade tid. Till nästa gång 
ska jag se till att testning är integrerat från början. Jag kan även tänka mig att använda någon form av scaffolding tool (ex Yeoman) för att enkelt lägga till tester för nya funktioner 
på såväl server som klient.

En annan negativ erfarenhet var hur otroligt dålig jag visade mig vara på att planera. Vissa veckor lyckades det relativt bra, framförallt i början. Men mot slutet blev det ofta att jag 
dök på något oförutsett eller att jag helt enkelt avvek från planen helt då jag tyckte något annat skulle vara mycket viktigare att implementera. Ett sätt att undvika det är väl att planera 
med mer slack samt att kanske tänka över lite extra i början av veckan vad som behöver göras så man inte upptäcker nya saker mitt i veckan som man vill lägga till.

Jag utvecklade inte för att ha firebase som databas från början vilket hade kunnat hjälpa med väldigt mycket. Det får helt enkelt vänta till nästa projekt.

## Sammanfattning
Jag uppfyllde kraven, även om jag modifierade vissa en smula, och det fanns viss lägre prioriterad funktionalitet som jag inte hann implementera, ex kommentarer.
Annars har arbetet flutit på bra, även om jag i stort sett helt skippade automatisk testning och endast körde manuella tester. Att implementera automatiska tester hade sparat mig 
oerhört mycket tid.

Projketet har gett mig väldigt många nyttiga erfarenheter, framförallt i hur man planerar ett projekt men även i ramverket Angular och hur man hanterar filuppladdningar av användare.

Den här appen kommer att fortsätta utvecklas. På listan över saker som skall läggas till står bland annat kommentarer och även en sida där användarna kan hantera sin profil och även se 
andras profiler med en lista över bilder och utmaningar som användaren har skapat. Utöver det funderar jag på sätt att åtminstone täcka omkostnaderna för appen. Just nu snurrar den på 
Digital Ocean med hjälp av mina $50 student credits man får av Github student developer pack och har en .com TLD reggad hos namecheap för $5 för första året (även det med hjälp av 
Github) samt ett SSL certifikat som Github bjöd på i ett år. Efter det behöver jag se över om appen kommer att vara lönsam att ha snurrande.

Jag behöver även fixa ett ordentligt användaravtal och ett sätt att hantera copyright issues samt bekräfta användares email innan de blir fullt registrerade användare.

Som det ser ut nu har ShutterSnappy.com varit en grym app att utveckla och utvecklas med, det vore också väldigt skoj om den kunde få lite spridning och jag kommer även att fortsätta 
utvecklas med den här appen, i alla fall under ett år framöver.