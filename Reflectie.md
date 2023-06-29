## Web App From Scratch

User Interface - you design, build and test the user interface by applying interface design principles
Ons interface hebben we zo gebruikersvriendelijk mogelijk gedesigned. Ook hebben we veel met de opdrachtgever gezeten om dit zo correct mogelijk te krijgen. Door feedback te krijgen en door dit te implementeren. Alle code die ik heb geschreven heb ik uiteindelijk refactored en in een apart functions mapje gestopt. Dan heb ik het over de server-side functions. Ook heb ik dit zo efficiënt mogelijk proberen te doen door structuur aan te brengen. Ik gebruik server-side een API en render dit in een view. Ook heb ik een error state toegevoegd aan onze applicatie om aan onze gebruikers weer te geven dat er iets mis is gegaan. Dit gebeurt wanneer de fetch niet werkt.

## CSS to the rescue

Voor het eerst heb ik gebruik gemaakt van een ::after element op een div. Ik heb hiermee een bolletje gecreëerd waarmee de gebruiker weet dat er een notificatie is. Ook heb ik veel styling toegepast op de home, statistics en gegevens pagina. Ik heb een animatie gecreëerd voor het uit laten schuiven van de modal. Dit werkt visueel aantrekkelijk voor het oog. 

## Progressive Webapps

Ik heb server-side rendering toegepast door middel van views en partials. Deze views renderen data vanuit een API fetch request. Hiervoor heb ik functie geschreven in een apart mapje. Vervolgens heb ik deze data onder andere functies weer gebruikt zodat er maar één keer een fetch request moet worden gedaan. Hiermee kunnen we de data van de fetch hergebruiken en scheelt dat uiteindelijk weer bij de runtime voor onze applciatie.
 
## Browser Technologies

De inputs die ik heb gestyled zijn gebruikersvriendelijk en duidelijk te gebruiken. Verder is de structuur van de inputs die ik heb gestyled zo gemaakt dat je er door heen kan tabben. Hiermee kunnen gebruikers die beperkingen hebben ook makkelijk onze applicatie bedienen.

## Real-time Web

Onze applicatie maakt gebruik van een server-side API welke ik heb geïmplementeerd en ook wordt er gebruik gemaakt van een MONGODB connectie die ik ook heb geimplementeerd. Onze server heeft een data model en elke client ontvangt de juiste data. De data wordt opgeslagen op de database en wordt ook weer opgevraagd. Ook is het mogelijk om het hele object wat opgeslagen staat op de database te verwijderen zodat je weer de onboarding kan doorlopen.

## Human Centered Design

We hebben wekelijks onze applicatie getest met onze opdrachtgevers. Door het te laten zien konden onze opdrachtgevers meteen feedback geven wat ze niet fijn vonden, of wat ze graag anders zouden zien. Ook hebben we zoveel mogelijk op de gebruiker centraal proberen te houden omdat spatWater dit erg belangrijk vind.