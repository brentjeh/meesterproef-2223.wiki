## De eerste stand-up
In week 1 hebben we de taken verdeeld. Ik ben de man van het design, Martijn is goed in server-side developing en Daniel is goed in Front-End in het algemeen. We hebben besloten de SCRUM tactiek te gebruiken om de taken binnen het project onder elkaar te verdelen, en om bij te houden waar we zijn binnen het project. We hebben elke maandag een stand-up gehouden.

## Briefing
We zijn als team langs onze opdrachtgever SPATwater geweest. We hebben natuurlijk de opdracht al gelezen op de wiki, maar we wilden toch wat meer weten en we hadden nog wat vragen. Ik heb tijdens de meeting de volgende notities gemaakt.
Klimaatadaptatie = Aanpassen op klimaat/inspelen op klimaat
Neerslag neemt toe, het regent steeds harder. Ook is er steeds meer droogte, waardoor je hier goed op moet kunnen aanpassen.
Aardswetenschappen gestudeerd, master hydrologie.
Een tool ontwikkelen op het moment dat mensen een regenton hebben, zodat ze een idee krijgen wanneer ze die moeten legen voordat er weer een bui komt. Een systeem waar water goed wordt vastgehouden. Regenton moet leeg zijn voordat er weer een nieuwe regenbui komt, zodat het water zo veel mogelijk vastgehouden wordt voordat het weg gevoerd wordt.
Met regenpijpen moeilijk om de oppervlakte te meten, de daken zijn makkelijk te meten. 
Eerst kijken naar hoeveel vierkante meter dak je hebt, dan de regenpijpen en dat x4. Voorspellen hoeveel water er in een regenton komt.
Belangrijk
-    Weer kunnen meenemen in de applicatie, aan de hand van KNMI
-    Aan de hand van deze data zien of het weer gaat regenen, waarschuwen dat de     regenton opengezet wordt.
-    Gebruiksvriendelijkheid
-    Bewoners meekrijgen in dit verhaal
-    Makkelijk te gebruiken
-    Visueel aantrekkelijk
-    Goed prototype kunnen presenteren
-    Hoofddoel: bewoners omverblazen met idee
-    App moet optijd een seintje geven wanneer de ton vol raakt
SPATwater verkoopt idee aan gemeente, gemeente verkoopt idee aan bewoners
App: Perceelwijzer
KNMI API eerst testen, bel ze vooral!
Vrijdag 1 -2, aankomende vrijdag digitaal. Om de week fysiek.
Wachtwoord WIFI: Carbon2021

## De de-briefing
Samen met Daniel en Martijn heb ik aan de de-briefing gezeten. We hebben goed gekeken

## Het begin van het design
Als eerst ben ik gaan kijken naar hoe onze web app gedesigned zou moeten worden. Ik heb hierbij de core-functionaliteit van de app meegebracht. Wij hebben als team besloten dat de core-functionaliteit is dat de gebruiker binnen de app een regenton kan aanmaken en dat de gebruiker kan zien hoeveel regen er in de regenton valt, zodat de gebruiker tijdig zijn regenton kan legen en er dus geen water wordt verspilt.

Mijn eerste concept houdt hier rekening mee. 

Ik heb een homepage gemaakt waarin de core-functionaliteit centraal staat. De gebruiker kan zien hoeveel water er in zijn regenton zit, en kan de regenton legen zodra deze vol begint te raken. Ik heb ook een state gemaakt waarin de de regenton leeg is.
Daarnaast is er een state dat de regenton geleegd moet worden. De app geeft de gebruiker dan een melding dat de regenton bijna vol is, en dat deze geleegd moet worden voordat het water verspilt wordt. Verder hebben we een state toegevoegd waar de regenton al leeg is. De app geeft de gebruiker dan een melding dat de regenton niet geleegd kan worden omdat de regenton al geleegd is. Vervolgens heb ik een pagina gemaakt waar de gebruiker kan kijken naar de gegevens van de regenpijpen die aangesloten zijn aan zijn regenton, de hoeveelheid regentonnen en hoeveel liter deze bevatten en hoe groot zijn dak is. Als laatst heb ik een menu toegevoegd waarin de gebruiker naar andere delen van de app kan navigeren.

![alles-geheel](https://github.com/brentjeh/meesterproef-2223/assets/94917751/173c47ef-6346-49ac-a5fe-a323c9803748)