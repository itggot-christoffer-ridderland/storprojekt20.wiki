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

**v8**
Ändrade strukturen för att följa Restless Routes

**v9**
Fixade buggar som hade med syntaxfel i databas requests angående login. Buggen orsakades av att en nödvändig lista skapades först vid första inloggningsförsöket vilket gjorde den första inloggen omöjlig

**v12**
Struggles vid första distsnsundervisningslektionen, var inte så produktiv denna dagen

**v13**
Förbättrade ramverket och ökade hur mycket jag följer Restless, Gjorde även mina helperfunctions mer effektiva och mer dynamiska för att minska andelen funktioner man behöver kalla på

**v16**
Löste ett problem som helt och hållet förstörde min applikation. Detta berodde på att jag inte hade döpt om mina routes och kallningar i slim filerna men att jag vid tillfället innan döpt om mina slim filer för att följa Restless

**v17**
Skrev funktion och slim-fil för att skapa turneringar och gjort helperfunktion i model.rb för att hämta och skriva i databasen.