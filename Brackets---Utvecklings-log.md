Welcome to the Brackets - Utvecklings log!

**1/16 V3**

Jag har bestämt mig att jag skall göra en bracket-app som skall användas i turneringar
där users skall kunna delta och skapa turneringar. Appen skall även spara spelade 
turneringar av inloggade users i en databas.

**1/23 V4**

Jag har skissat ER-diagram, skapat fil-mapp struktur, databas och gjort logtyp. Databasen består av två tabeller med en många-många kardinalitet. Jag använder även restfull routes i min fil-mapp struktur och routes. Det som gick bra idag är att allt lyckades ganska felfritt och att jag har lärt mig hur markdown fungerar. Det som gick dåligt idag är att hade svårt med markdown i början

**1/30 V5**

skrivit CSS och förbätrat koden i views, layout.slim och index.slim

**V6**
Skrivit validering av registrering samt registrering
vad som gick dåligt är att tom data i databasen inte är null utan är en tom array (när man hämtar fler än en data)

**v7**
Flyttat över allt som har med validering och DB att göra till model.rb för att följa MVC
Det som gick bra är att det var en smidig förflyttning men det tog en större del av lektionen