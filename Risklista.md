Jag har identifierat följande risker inför upptakten av projektet. Vissa risker så som "scope creep" är en 
löpande som mest handlar om att vara medveten om för att undvika. Andra risker kan enkelt betas av direkt 
men är likväl viktiga att lösa redan i inledningsskedet.

### 1. Problem med bilduppladdning
Jag satsar på drag and drop funktionalitet för att ladda upp bilder men behöver även det gamla klassiska 
altarnativet att bläddra efter filen på hårddisken. Risken här ligger mest i min egen oerfarenhet att skapa 
det här systemet från scratch.

- **Sannolikhet:** 2
- **Konsekvens:** 5
- **Prio:** 10 - **Hög**

#### Bevakningsstrategi
Bevakningen av denna risk är väldigt enkel. Det handlar bara om att kontinuerligt testa funktionaliteten. 
Eftersom det här är ett individuellt projekt är jag den ansvariga.

#### Konsekvensstrategi
Det är dessvärre inte mycket som kan göras för att minska konsekvensen av risken. Om inte uppladdning av bilder 
fungerar fallerar hela applikationen.

#### Sannolikhetsstrategi
Som väl är så är detta en enkel risk att förebygga. Jag har inte hunnit sätta mig in i detaljerna än men jag har 
sett npm paket med drag and drop funktionalitet för filuppladdning. Resten är upp till mig att förebygga 
med hjälp av kunskap.

### 2. Slut på lagringsutrymme
Att jobba med bildfiler innebär en risk i att få slut på lagringsutrymme. När många stora bildfiler laddas 
upp kan det snart innebära att lagringen fylls upp. En extra risk med den här är att den initialt har mycket 
låg sannolikhet men ju längre applikationens livslängd håller och ju fler användare som attraheras 
just större blir risken.

- **Sannolikhet:** 2
- **Konsekvens:** 4
- **Prio:** 8 - **Medel**

#### Bevakningsstrategi
Bevakningen av den här risken bör skötas kontinuerligt. Helst skulle en automatisk varning skickas ut 
när lagringsutrymmet fylls över förutbestämda gränser (ie 25%, 50%, 75%, 90%, 95%) så att mer lagringsutrymme 
kan införskaffas.

#### Konsekvensstrategi
Konsekvenserna av att utnyttja hela lagringsutrymmet är inte fatalt för applikationen i första skedet, 
dock innebär det att inga nya bidrag kan tillkomma och applikationen stagnerar och slutligen dör ut.
Om lagringsutrymmet skulle fyllas kan man införskaffa extra lagringsutrymme, antingen manuellt eller genom 
att man är kopplad till en tjänst som automatiskt utökar lagringsutrymmet i takt med att applikationen växer.

#### Sannolikhetsstrategi
Det finns en enkel strategi att tillämpa för att minska sannolikheten att lagringsbrist inträffar och det 
är helt enkelt att automatiskt öka utrymmet om det börjar bli lågt. Det andra alternativet är att manuellt 
öka utrymmet.

Det finns även något som kan göras för att minska sannolikheten att vi ens behöver öka vårt lagringsutrymme 
och det är att sätta en gräns på storleken på filuppladdningar samt att komprimera/minifiera de bildfiler som 
laddas upp. Här måste det dock avvägas mot kvaliteten på bilderna som ej får bli lidande.

