Lektion 1 (22/1).
Har under denna lektion arbetat med att ta fram olika idéer inför projektet, med hjälp av inspiration från klassen/Emil och idéstorm baserat på ev. frågor/problem som behöver en lösning (exempelvis hur man effektiviserar en todo-lista eller skapar en bättre CRUD-music). Har även kollat över kunskapskraven för projektet och hur jag kopplar webbserverapplikationen till dessa, främst för att kunna nå högre kunskapskrav. Har även gjort lite mindre "forskning" på kod som kan komma att behövas (genom att kolla tillbaka på gammal kod eller söka upp).


Lektion 2 (29/1).
Arbetat med en skiss för webbapplikationen "Sysslor: för familjen" och visualiserat en bild på hur hemsidan kan komma att se ut. Har även skapat och gjort klart ett ER-diagram för databasen som kommer användas vid starten av kodningen nästa lektion. ER-diagrammet är skapat med Lucidchart, ett online-verktyg som arbetar med mallar för olika typer av projekt (fanns mall och symboler för ER-diagram). Diagrammet innehåller både "många-till-många" och "en-till-många" kardinalitet mellan olika entiteter.

Lektion 3 (5/2).
Har under hela lektionen lagt tiden på skapandet av fungerande databas för webbserverapplikationen, där tabeller och attribut följer ett bestämt ER-diagram.

Lektion 4 (12/2).
Har arbetat med strukturering av mappar för projektet, alltså skapandet av misc-/public-/views-mapp. Har även skapat slim-filer för CRUD av dagar och sysslor (days och todos), där namnen följer RESTful routes bestämda utifrån funktionen (exempelvis dynamisk route för dagar och todos eller index för lista över dagar). Med hjälp templating för slim så är "html-delen" klart. Har även börjat skriva "lättare kod" för HTTP-metoder i app.rb, framförallt för index och inloggning för client. Trots att funktionen för användare finns valde jag i slutet av lektionen att inte implementera det än. Detta för att snabbare och enklare kunna testa webbapplikationen mellan server och client. Har även under denna lektion fortsatt påläsning om funktioner som kan komma att behövas.

Lektion 5 (26/2). 
Har arbetat med HTTP-metoder och slim-kod för att skapa nya dagar och sysslor. För nya dagar krävs det datum, siffror som sedan kopplas till sysslor genom en "många-till-många" kardinalitet (man skriver in samma datum vid skapandet av ny syssla). Har även fortsatt påläsning om nya funktioner eller lösningar till problem som uppkommer. Stötte på några mindre problem som berodde på felskriven kod (kunde lösas ganska enkelt efter noggrannare granskning av koden)

Lektion 6 (12/3). 
Har programmerat kod för att kunna läsa specifika dagar och information om en specifik syssla (show och dynamisk route). Har fortsatt arbetet med "många-till-många" relation mellan days och todos och valt att tills vidare hoppa över teams/familjer (fokusera på todos för individuella clienter). Stötte även på problem med namngivningen för tabeller och enstaka attribut, så har åtgärdat detta med namnbyten. Detta betyder även att alla entiteter inte följer ER-diagrammet (ändrat namn eller tagits bort).

Lektion 7 (19/3)
Uppkom problem med visning av lista över dagar/sysslor. Detta grundade sig i felskriven SQL-argument samt ett mindre fel för dictionaries (felskriven nyckel). Lyckades lösa sig.

Lektion 8 (26/3)
Har skapat och arbetat med show/delete för todos inom en dynamisk route (specifik dag). Arbetet påbörjades förra lektionen men stoppades av problemet med listorna. Har även skapat kryptering av lösenord samt authentication vid skapande av ny användare.

Lektion 9 (16/4)
Möt av problem med lista igen, konsekvens av felskrivna attribut som SQL-kod inte kunde känna igen. Detta löste sig efter en lång stund av kodgranskning och sökningar efter svar på internet. I detta skede kände jag även att implementering av inloggning skulle vara rimlig. Detta för att kunna testa så att man bara ser dagar kopplade till inloggade clienten (dem man skapat själv)

Lektion 10 (23/4)
Arbetar med Show för todo, för att kunna visa alla sysslor för en dag. Möter ett problem där koden inte känner igen attribut i koden alls, trots att namn är rättskrivet och koden ska fungera. Detta har jag inte löst än.


Att göra under kompletteringen:
* Felmeddelanden och säkerhet, ex. om du inte är inloggad eller inte skriver in all data som behövs (validation, authorization)
* Yardoc + model.rb (MVC)
* Ev. Förbättra anteckningar/dagbok
* Bugg med lista över todos
