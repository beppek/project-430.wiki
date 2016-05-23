### 1 - Register New User
_Krav:_ Att kunna registrera ny användare.
_Indata:_ Beroende på metod. För Facebook och Google+ krävs endast att du är inloggad på någon av de tjänsterna och sen godkänner förfrågan att komma åt dina publika användaruppgifter. För att 
registrera mha email krävs en giltig email address, användarnamn/displayname samt ett lösenord.
_Utdata:_ Förväntas meddelas att registrering har lyckats/misslyckats. Är du redan registrerad med Facebook eller Google+ kommer du dock bara loggas in - inget felmeddelande ges alltså.
_Steg:_

- 1 Klicka på menyn.
- 2 Klicka på sign up
- 3 Välj Facebook, Google+ eller att registrera med email.
- 4 Fyll i uppgifter.
- 5 Endast för att registrera med email: Klicka sign up.

_Beskrivning status:_ Funktionaliteten för att kunna registrera en ny användare med hjälp av Facebook och Google+ har testats rigoröst och är kopplat till domännamnet. Sen sidan las upp skarpt går det ej längre att 
logga in med Facebook eller Google+ på localhost på min dator. Om man använder Facebook eller Google+ spelar det ingen roll om man försöker logga in utan att ha registrerat sig redan första gången 
då det automatiskt sparar din nya användare.

Funktionaliteten för att registrera sig med hjälp av email fungerar men lämnar lite att önska. Det görs ingen kontroll på att man verkligen har den email addressen man uppger (det vore bra med ett 
confirm email utskick) men i övrigt fungerar det bra. Man kan även där spara ett display name som visas på dina bilder och utmaningar. Om man ej tidigare har skapat en användare med email kan man inte 
gå via sign in sidan utan kommer omdirigeras till sign up.

Efter att man har registrerat sig kommer man automatiskt att loggas in och sessionen sparas. Man hålls inloggad även nästa gång man besöker sidan så länge sessionen inte har gått ut.

### 2 - Sign in
_Krav:_ Att kunna logga in med en registrerad användare.
_Indata:_ Beroende på inloggningssätt. Med Facebook och Google+ krävs att du är inloggad på någon av deras tjänster och därefter loggas du automatiskt in. För email krävs din email adress samt ditt lösenord.
_Utdata:_ Du förväntas bli inloggad eller meddelad om att inloggning ej lyckades.
_Steg:_

- 1 Klicka på menyn
- 2 Klicka på sign in
- 3 För Facebook och Google+ klicka på respektive knapp. För email fyll i uppgifter.
- 4 För email: Klicka på sign in. För Google+ och Facebook: inget. Du loggas in automatiskt.

_Beskrivning status:_ Se ovan

### 3 - Sign out
_Krav:_ Man ska kunna logga ut.
_Indata:_ Inget.
_Utdata:_ Du loggas ut.
_Steg:_

- 1 Klicka på menyn.
- 2 Klicka på logga ut.

_Beskrivning status:_ Man loggas ut och omdirigeras till första sidan om man klickar på sign out. Sessionen förstörs.

### 4 - Create Challenge
_Krav:_ Man ska kunna skapa en utmaning.
_Indata:_ Info om utmaningen.
_Utdata:_ Utmaningen sparad. Du omdirigeras till sida för att ladda upp bild till utmaningen.
_Steg:_

- 1 Du måste vara inloggad.
- 2 Klicka på menyn och gå till Challenges.
- 3 Klicka på Create
- 4 Fyll i uppgifter. Alla fält är obligatoriska.
- 5 Spara

_Beskrivning status:_ Det är endast möjligt för registrerade användare att skapa en utmaning. Om man inte är registrerad kan man inte se verktyget för att skapa en utmaning. I nuläget finns dock ett problem: man kommer 
in på vyn för att skapa en utmaning även om man inte är inloggad om man skriver in rätt url. Det går dock ej att göra något när man väl är där.
Rekommenderad lösning: Kolla om användaren är inloggad direkt och omdirigera därefter de som ej är inloggade.

### 5 - Update Challenge
_Krav:_ Man ska kunna uppdatera utmaningar man själv har skapat.
_Indata:_ Ny beskrivning och/eller kategori för utmaningen
_Utdata:_ Din uppdaterade informationen sparas. Du omdirigeras till utmaningen.
_Steg:_

- 1 Gå till en utmaning du har skapat. Se till att du är inloggad
- 2 Klicka på Update i menyn
- 3 Fyll i ny info
- 4 Spara

_Beskrivning status:_ Om du inte är skaparen av utmaningen kan du inte se verktyget för att uppdatera utmaningen. Om du är skaparen kan du uppdatera utmaningen utan problem. I nuläget finns dock 2 problem: 
- 1 om man skriver in rätt url kommer man in i vyn för att uppdatera. Det går dock ej att göra något när man väl är där.
_Rekommenderad lösning:_ gör en kontroll för om man är skaparen av utmaningen och omdirigera därefter om man ej är skaparen.
- 2 Om man ändrar namnet på utmaningen sparas inte det i url:en vilket kan skapa en förvirring.
_Rekommenderad lösning:_ Man bör kanske inte kunna ändra namnet på utmaningen ändå eftersom det skulle kunna ändra hela utmaningen i sig och bilderna som är uppladdade skulle då inte stämma överrens 
med utmaningen. Därför bör användaren inte kunna uppdatera namnet på utmaningen.

### 6 - Join Challenge (Upload image)
_Krav:_ Man ska kunna ladda upp en bild till utmaningen.
_Indata:_ Bild. Titel. Beskrivning. Plats.
_Utdata:_ Bilden sparas. Du omdirigeras till utmaningen.
_Steg:_

- 1 Gå till utmaningen. Se till att du är inloggad.
- 2 Klicka på Upload
- 3 Fyll i information och välj en bild under 1MB storlek.
- 4 Klicka på spara

Man kan endast se verktyg för att ladda upp bild till utmaningen om man är inloggad. Det är dock samma problem som med Create och Update Challenge att man kan komma in på vyn för att ladda upp en bild 
även om man ej är inloggad. Dock kan man inte göra någonting.
Rekommenderad lösning: samma som Create Challenge.

### 7 - Update Image info
_Krav:_ Man ska kunna uppdatera info om en bild man har laddat upp.
_Indata:_ Beskrivning. Plats.
_Utdata:_ Bilden sparas. Du omdirigeras till utmaningen.
_Steg:_

- 1 Gå till Bilden. Se till att du är inloggad som skaparen av bilden.
- 2 Klicka på Update
- 3 Fyll i information.
- 4 Klicka på spara

Man kan endast se verktyg för att uppdatera info om bilden om man är inloggad. Om man skriver in rätt url omdirigeras man ifall man inte är inloggad eller ifall man inte är skaparen av bilden.

### 8 - Delete Challenge
_Krav:_ Man ska kunna  radera en utmaning man har skapat.
_Indata:_ Ingen
_Utdata:_ Utmaningen raderas. Du omdirigeras till sidan för alla utmaningar
_Steg:_

- 1 Gå till utmaningen. Se till att du är inloggad som skaparen av utmaningen.
- 2 Klicka på Delete

Endast skaparen av utmaningar kan radera dom. Det sker genom en post till servern som först kollar att man är rätt användare och sen låter dig radera. Man kan heller inte se knappen för att radera 
om man inte är skaparen.

### 9 - Delete Image
_Krav:_ Man ska kunna radera en bild man har laddat upp.
_Indata:_ Ingen
_Utdata:_ Bilden raderas. Du omdirigeras till sidan för utmaningen
_Steg:_

- 1 Gå till Bilden. Se till att du är inloggad som skaparen av bilden.
- 2 Klicka på Delete

Samma som ovan.

### 10 - "Like" Challenge
_Krav:_ Man ska kunna gilla/avgilla en utmaning.
_Indata:_ "Live long and prosper"
_Utdata:_ Vote count uppdateras
_Steg:_

- 1 Gå till utmaningen/alla utmaningar. Se till att du är inloggad.
- 2 Klicka på Spocks hand på den utmaning du gillar/avgillar

Man kan "gilla" en utmaning genom att på äkta star trek nördvis ge en Spock hand "Live long and prosper". Det fungerar endast för inloggade användare och man kan endast göra det 1 gång. Klickar man 
igen avregistreras din röst. Räknaren uppdateras i realtid med Web sockets. Funktionaliteten testad löpande under utvecklingen både före och efter implementering av https och före och efter att sidan 
lades ut skarpt.

### 11 - "Like" Image
_Krav:_ Man ska kunna gilla/avgilla en bild.
_Indata:_ "Live long and prosper"
_Utdata:_ Vote count uppdateras
_Steg:_

- 1 Gå till bilden/utmaningen. Se till att du är inloggad.
- 2 Klicka på Spocks hand på den bild du gillar/avgillar

Samma som ovan.