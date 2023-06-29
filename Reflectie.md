## Ervaring
Als ik terug kijk naar de afgelopen vijf weken dan ben ik zeker tevreden. Ik heb voor m'n gevoel hard gewerkt en veel geleerd, wat de bedoeling is. Het was voor mij de eerste keer dat ik echt ging werken voor een opdrachtgever, dit vond ik leuk. Het heen en weer communiceren en het aanpassen van je iteraties gaf voldoening. Je zag op deze manier ook hoe je werk vooruit ging. 

## Proces
Ik moet zeggen dat het redelijk soepel is verlopen allemaal. Ik merkte wel dat qua programmeer kennis er niveau verschil in ons groepje zat. Dit zorgde soms wel voor wat vertraging en uitdagingen. Maar uiteindelijk hebben we een prototype neergezet waar we allemaal tevreden mee zijn. Het verkijgen van de wekelijkse feedback werkt erg fijn voor het iteratieve proces. 

## Web App From Scratch

We hebben onze interface zo gebruiksvriendelijk mogelijk ontworpen. Ook hebben we veel met de opdrachtgever overlegd om dit zo correct mogelijk te krijgen, door feedback te ontvangen en dit te implementeren. Alle code die ik heb geschreven, heb ik uiteindelijk gerefactored en in een apart mapje 'functions' geplaatst. Dan heb ik het over de server-side functions. Ook heb ik dit zo efficiënt mogelijk geprobeerd te doen door structuur aan te brengen. Ik gebruik server-side een API en render dit in een view. Ook heb ik een error state toegevoegd aan onze applicatie om aan onze gebruikers weer te geven dat er iets mis is gegaan. Dit gebeurt wanneer de fetch niet werkt.

## CSS to the rescue

Voor het eerst heb ik gebruik gemaakt van een ::after element op een div. Ik heb hiermee een bolletje gecreëerd waarmee de gebruiker weet dat er een notificatie is. Ook heb ik veel styling toegepast op de home, statistics en gegevenspagina. Ik heb een animatie gecreëerd voor het uitschuiven van de modal. Dit werkt visueel aantrekkelijk voor het oog.

## Progressive Webapps

Ik heb server-side rendering toegepast door middel van views en partials. Deze views renderen data vanuit een API fetch request. Hiervoor heb ik functies geschreven in een apart mapje. Vervolgens heb ik deze data onder andere functies hergebruikt zodat er maar één keer een fetch request gedaan moet worden. Hiermee kunnen we de data van de fetch hergebruiken en scheelt dat uiteindelijk weer bij de runtime voor onze applicatie.
 
## Browser Technologies

De inputs die ik heb gestyled zijn gebruikersvriendelijk en duidelijk te gebruiken. Verder is de structuur van de gestylde inputs zo gemaakt dat je er doorheen kan tabben. Hiermee kunnen gebruikers met beperkingen ook makkelijk onze applicatie bedienen.

## Real-time Web

Onze applicatie maakt gebruik van een server-side API, die ik heb geïmplementeerd. Ook wordt er gebruik gemaakt van een MongoDB-verbinding die ik ook heb geïmplementeerd. Onze server heeft een datamodel en elke client ontvangt de juiste data. De data wordt opgeslagen op de database en wordt ook weer opgevraagd. Ook is het mogelijk om het hele object dat opgeslagen staat op de database te verwijderen, zodat je weer de onboarding kan doorlopen.

## Human Centered Design

We hebben wekelijks onze applicatie getest met onze opdrachtgevers. Door het te laten zien konden onze opdrachtgevers direct feedback geven op wat ze niet fijn vonden, of wat ze graag anders zouden zien. Ook hebben we zoveel mogelijk de gebruiker centraal proberen te stellen omdat spatWater dit erg belangrijk vindt.