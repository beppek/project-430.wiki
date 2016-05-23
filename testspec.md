# Testspec
I detta dokumentet ska jag klargöra hur jag implementerar tester, både automatiska och användartester.

## Test suites
För att testa min Node backend har jag skrivit automatiska tester i testramverket Mocha med Chai. Testerna finns i 
mappen test i projektmappen.

## AngularJS tests
Om jag inte lyckas skriva automatiska tester för AngularJS kommer jag även här skriva hur jag manuellt har testat 
AngularJS funktionaliteten i min app.

## Manuella tester
Jag fick tyvärr inte tillfälle att sätta mig in i att skriva tester för Angular utan fick istället utföra dem själv.

Mitt tillvägagångssätt var att kontinuerligt testa ny funktionalitet och alla sätt jag kunde komma på för att förstöra det. Tex för att ladda upp en bild så hade jag satt gränsen till 2MB 
(senare ändrat till 1MB) så jag testade att ladda upp bilder större än gränsen. På så vis märkte jag att användaren inte blir informerad på något vis så jag la till en funktion som kastar ut ett 
meddelande till användaren om filen är för stor.

Jag kom tyvärr inte riktigt in i själva mindsetet att skriva test före kod för min backend, mycket just för att jag endast hade klurat ut hur man skriver tester för Node men inte för Angular och det 
blev helt enkelt för halt att skriva tester för endast backend men inget för frontend, så de få route tests jag skrev i början var de som blev kvar och inga nya lades in under tiden som jag 
utvecklade sidan. Jag utförde dock rigorösa manuella tester där jag gjorde mitt yttersta för att förstöra varje ny implementerad kod på olika tänkbara sätt. Tex hittade jag en bugg där jag kunde spara 
nya utmaningar med samma namn så länge de inte matchade gemener och versaler. Det gjorde att jag istället skrev om och sparade en lower case titel som jag sen bestämde mig för att använda för URL:en 
istället för den fula id-strängen.

## Användartester
När jag har strukturen klar ska jag utföra användartester där jag ber (ej bestämt antal) personer testa funktionaliteten 
på sidan genom att ge dom "uppgifter" att utföra på sidan samtidigt som jag ska observera vilket tillvägagångssätt de tar 
detta för att finna mindre brister i nav och annan struktur.

## Speed test
Jag har gjort tester på hur snabbt det går att ladda index sidan genom Chromes verktyg. I och med att det är en SPA tar de nästföljande sidorna inte särskilt mycket längre tid att ladda, det som tar 
tid är bilderna på utmaningssidorna, så fort en bild har laddats en gång behöver den dock ej laddas igen eftersom det är samma sida. Det gör att appen känns snabb så fort den har laddats.

Något som kan tänkas på är dock att lägga in en progress bar som visas medan sidan laddas. Jag minskade tiden det tog att ladda sidan avsevärt efter att jag minifierade min bundle.js och kapade bort ca 
1mb på storleken.

| Page | Regular 2G | Good 2G | Regular 3G | Good 3G | Regular 4G | DSL | WiFi | Note |
|------|------------|---------|------------|---------|------------|-----|------|------|
| Index|    32s     |   17s   |     11s    |    6s   |      3s    |  5s |  <1s | Inga bilder|

## Test Cases
Mina test cases kan ni hitta [här](https://github.com/1dv430/bk222bh-project/wiki/testcases).