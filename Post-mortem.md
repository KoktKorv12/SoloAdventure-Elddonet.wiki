## Inledning
Syftet med uppgiften är att utifrån en saga skapa ett soloäventyr som ska kunna spelas i en webbläsare.

Sagan som mitt soloäventyr är baserat på är folksagan _Elddonet_ som är skriven av _H.C. Andersen_.
Reflektera över arbetsprocessen.

Målgrupp: Barn

## Sammanfattning av process

Jag började med att leta upp och läsa ett dussin folksagor för att hitta en underhållande saga som är enkel att konvertera till ett soloäventyr. Jag hittade tillslut _Elddonet_ eftersom att jag tyckte att den var intressant och jag fick direkt en idé hur jag skulle kunna designa spelets UI. Utifrån sagan så kortade jag ner delar för att enkelt kunna skriva om den som ett soloäventyr.

I diagrams.net så strukturerade jag mitt äventyr i form av ett flödesschema för att få en överblick om hur spelets gång blir utifrån vilka val man gör. För att enkelt överföra varje del av soloäventyret till min databas gjorde jag ett siffersystem för att hålla koll på vilka val som hör till varandra.

Nästa steg i processen var att skapa spelets UI-design vilket jag gjorde i Figma. Den designtyp jag utgick ifrån var minimalism för att inte förvirra målgruppen, vilket som i detta fall är barn. Med minimalism framgår det tydligt hur du ska spela samt hemsidan UI-design inte blir överkomplicerad. Innan jag implementerade min design till hemsidan så såg jag till att databasens länkar funkar som det ska och att spelet var fungerande.

Under processen så testade jag spelet flertal gånger för att se till så att allting fungerade som det skulle, jag bad även kompisar att testa spelet för att få kritik utifrån andras perspektiv.

## Positiva erfarenheter

### TablePlus
Trots första gången jag använt TablePlus så kände jag verkligen att det underlättade databasdelen av projektet. Från början var det krångligt men när man väl kom igång och började förstå så gick det ofantligt mycket bättre.

### Pug
Jag har under projektets gång lärt mig att verkligen gilla Pug. Innan var jag lite skeptisk men efter använt det mycket så insåg jag hur mycket krångel jag slipper med den Pugs flexibla ramverk. Hur du även skriven kod i Pug är mycket mindre _grötigt_ än HTML, det smidigaste är även att du kan konvertera HTML kod till Pug med ett knapptryck.

## Negativa erfarenheter

## UI-Designen
Det jag inte tänkte efter när jag gjorde var designen var att barn är mer dragna till visuell underhållning än textens innehåll vilket var en stor miss. Min minimalistiska design var fel val utifrån min målgrupp.

### Soloäventyret
Återigen tog jag inte hänsyn till målgruppen och riktade inte min saga till barn. Valen var alldeles för textbaserade och använde för svåra ord. Soloäventyret vart också för kort för att vara underhållande att spela.

### MySQL och TablePlus
Trots TablePlus och MySQLs underlättande så tog det alldeles för lång tid innan jag fick igång allting så att jag fick för lite tid till att arbeta på tester och soloäventyret. 

## Sammanfattning
Projektet har varit väldigt lärorikt. Jag har lärt mig mycket om MySQL och om hur databaser fungerar, även hur villkor och ramverket i Pug fungerar. Jag är någorlunda nöjd med mitt resultat, jag känner att jag la ner alldeles för lite tid på projektet. Jag känner dock hur jag tycker att den visuella sidan av webbutveckling är väldigt rolig och häftigt men jag har väldigt svårt för att komma in i kodningen som verkligen får fram det visuella i hemsidor.

Som vidareutveckling hade jag först och främst gjort klart själva soloäventyret. Men det som jag tror hade varit en bra utveckling hade varit mer fokus på UI-desigen och skräddarsy den mer efter min målgrupp.