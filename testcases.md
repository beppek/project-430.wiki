### 1 - Register New User
Funktionaliteten för att kunna registrera en ny användare med hjälp av Facebook och Google+ har testats rigoröst och är kopplat till domännamnet. Sen sidan las upp skarpt går det ej längre att 
logga in med Facebook eller Google+ på localhost på min dator. Om man använder Facebook eller Google+ spelar det ingen roll om man försöker logga in utan att ha registrerat sig redan första gången 
då det automatiskt sparar din nya användare.

Funktionaliteten för att registrera sig med hjälp av email fungerar men lämnar lite att önska. Det görs ingen kontroll på att man verkligen har den email addressen man uppger (det vore bra med ett 
confirm email utskick) men i övrigt fungerar det bra. Man kan även där spara ett display name som visas på dina bilder och utmaningar. Om man ej tidigare har skapat en användare med email kan man inte 
gå via sign in sidan utan kommer omdirigeras till sign up.

Efter att man har registrerat sig kommer man automatiskt att loggas in och sessionen sparas. Man hålls inloggad även nästa gång man besöker sidan så länge sessionen inte har gått ut.

### 2 - Sign in
Se ovan

### 3 - Sign out
Man loggas ut och omdirigeras till första sidan om man klickar på sign out. Sessionen förstörs.

### 4 - Create Challenge
Det är endast möjligt för registrerade användare att skapa en utmaning. Om man inte är registrerad kan man inte se verktyget för att skapa en utmaning. I nuläget finns dock ett problem: man kommer 
in på vyn för att skapa en utmaning även om man inte är inloggad om man skriver in rätt url. Det går dock ej att göra något när man väl är där.
Rekommenderad lösning: Kolla om användaren är inloggad direkt och omdirigera därefter de som ej är inloggade.

### 5 - Update Challenge
Om du inte är skaparen av utmaningen kan du inte se verktyget för att uppdatera utmaningen. Om du är skaparen kan du uppdatera utmaningen utan problem. I nuläget finns dock 2 problem: 
- 1 om man skriver in rätt url kommer man in i vyn för att uppdatera. Det går dock ej att göra något när man väl är där.
_Rekommenderad lösning:_ gör en kontroll för om man är skaparen av utmaningen och omdirigera därefter om man ej är skaparen.
- 2 Om man ändrar namnet på utmaningen sparas inte det i url:en vilket kan skapa en förvirring.
_Rekommenderad lösning:_ Man bör kanske inte kunna ändra namnet på utmaningen ändå eftersom det skulle kunna ändra hela utmaningen i sig och bilderna som är uppladdade skulle då inte stämma överrens 
med utmaningen. Därför bör användaren inte kunna uppdatera namnet på utmaningen.

### 6 - Join Challenge (Upload image)
Man kan endast se verktyg för att ladda upp bild till utmaningen om man är inloggad. Det är dock samma problem som med Create och Update Challenge att man kan komma in på vyn för att ladda upp en bild 
även om man ej är inloggad. Dock kan man inte göra någonting.
Rekommenderad lösning: samma som Create Challenge.

### 7 - Update Image info
Man kan endast se verktyg för att uppdatera info om bilden om man är inloggad. Om man skriver in rätt url omdirigeras man ifall man inte är inloggad eller ifall man inte är skaparen av bilden.

### 8 - Delete Challenge
Endast skaparen av utmaningar kan radera dom. Det sker genom en post till servern som först kollar att man är rätt användare och sen låter dig radera. Man kan heller inte se knappen för att radera 
om man inte är skaparen.

### 9 - Delete Image
Samma som ovan.

### 10 - "Like" Challenge
Man kan "gilla" en utmaning genom att på äkta star trek nördvis ge en Spock hand "Live long and prosper". Det fungerar endast för inloggade användare och man kan endast göra det 1 gång. Klickar man 
igen avregistreras din röst. Räknaren uppdateras i realtid med Web sockets. Funktionaliteten testad löpande under utvecklingen både före och efter implementering av https och före och efter att sidan 
lades ut skarpt.

### 11 - "Like" Image
Samma som ovan.

### 12 - Collapsable menu
En menyrad med toolbar som visar sig på större skärm men faller ihop till en dold meny som man måste klicka fram på mindre skärmar. Just nu är funktionaliteten för menyknappen inte optimal då den 
ibland fastnar i ett läge där den tror att den var öppen redan så därför ser man bara animeringen för att stängas, trots att menyn inte alls var öppen. Jag misstänker att problemet ligger i att jag 
har varit tvungen att använda mig av $apply för att få menyn att stängas om man klickar utanför den. Det gick nämligen inte utan.