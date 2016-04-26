### Bakgrund
Jag har ett stort intresse av foto och har länge vetat att jag vill jobba mycket med foton och bildfiler 
i mina applikationer. Då jag som fotointresserad ofta letar efter nya utmaningar för att utveckla mig själv
som fotograf har jag märkt att det visserligen inte råder någon brist på fotoutmaningar på diverse
sidor online. Problemet med dessa sidor är att de endast kastar på dig en utmaning utan någon som helst
återkoppling.

### Målgrupp
Målgruppen är fotografer av alla skicklighetsgrader och med alla olika sorters utrustning,
i första hand riktar vi oss mot nybörjare eftersom de har mest behållning av projektet.
Skulle det visa sig vara populärt bland mer etablerade fotografer får vi implementera en proffskategori
parallellt med en amatörkategori. Man kan göra en enkel indelning där fotografer som vunnit ett visst antal 
titlar går upp en "division". Detta för att inte nybörjare ska tappa modet och inte bara samma vinnare 
ska koras varje vecka.

### Marknad
Jag förväntar mig inte någon inkomst från det här projektet. Förhoppningen är att driftskostnader kan täckas
av annonsering 100% inriktat på området fotografi.

Vad jag vet finns det inget system som det jag har tänkt skapa. Liknande system finns i form av blog 
communities som kan ha vecko- och månadsteman som sedan visas i ett flöde, dock utan användarröstning.
Andra liknande system kan vara Instagram där man kan hoppa på en trend och samla likes (eller vad det heter
i Instagram världen). Det är dock inte ett system med fokus på att utveckla fotografen.

Jag har ofta sett fotoutmaningar dyka upp bland mina vänner med fotointresse där man får en 7-dagarsutmaning
att ladda upp 7 bilder på ett visst tema (tex naturbilder, statsfoto o dyl) men även där saknas 
tävlingsmomentet.

Andra alternativ är flertalet sidor som har exempelvis en 52 veckors utmaning. De erbjuder dock ingen 
återkoppling alls utan ser det mer som att det är fotografens eget ansvar.

### Baskrav
Vad som gör mig unik är att jag inte bara ska ge användarna en ny utmaning för varje vecka utan även låter 
användarna själva ge varandra återkoppling i form av röstning på uppladdade bilder och tips i form av 
kommentarer. 
En användare med många vunna titlar kommer givetvis få högre respekt av andra användare.

Utmaningen öppnar kl 00:00 på måndag morgon (Central European Time) och stänger 23:59 på söndagen samma 
vecka. Vinnaren koras automatiskt baserat på antal röster och prisas med en utmärkelse på sin profil.

_Uppdatering:_ Jag har efter noga övervägande valt att frångå kravet på tidsbegränsade tävlingar där vinnare utses och istället valt att hålla alla tävlingar öppna för bidrag och presentera de mest 
populära bidragen på en "leaderboard" där de ska rankas med antalet röster visade bredvid. Detta medför att man kan hoppa in i alla utmaningar när som helst och man får så en mer öppen och 
användarvänlig upplevelse. Pga den nya öppna tävlingsmodellen kommer vinnare ej längre att koras vilket då medför en mer platt hierarki bland medlemmarna vilket jag känner stämmer bättre överens med 
värderingarna jag vill följa.

Man kommer ej behöva inneha ett konto för att rösta, användarna kan därför enkelt dela sina bilder på 
sociala media och få röster av vem som helst med webbläsare och internetuppkoppling. Det kommer inte heller 
finnas någon begränsning på hur många bidrag man kan rösta på, om man gillar flera bidrag kan man alltså rösta 
på dom alla. Däremot kommer man enbart kunna rösta på varje bidrag en (1) gång.

Tanken är att lite friendly competition ska bana vägen för att utveckla sina kunskaper inom fotografi på ett 
intressant och spännande sätt.

### Teknik
De tekniker jag har valt att använda mig av i detta projekt är valda för att jag antingen vill fördjupa mig 
i hur de fungerar, lära mig från grunden eller helt enkelt för att de gör livet som utvecklare enklare.

Tekniker jag har tänkt använda mig av är listade nedan
- AngularJS
- NodeJS
- SASS
- Foundation
- Firebase

Jag kommer även använda mig av någon form av fotokomprimering för att minska filstorleken på bilderna som 
laddas upp.