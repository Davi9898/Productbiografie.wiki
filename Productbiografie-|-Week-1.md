# inleiding productbiografie bRain | Daniël Vink
Voor de eindopdracht van de minor Web development hebben wij verschillende cases voorgelegd gekregen. Uit deze cases heb ik gekozen om de opdracht bRAIN te doen omdat deze mij het meest aanspreekt. Voor deze opdracht schrijven wij ook een productbiografie waarin je het werk wat je verricht wekelijks documenteert en bijhoudt. Ik heb gekozen om dit te doen op mijn github wiki. Ook zet ik graag bij de verschillende onderdelen van de weken wat ik heb gedaan en wat dit te maken heeft gehad met de vakken die ik de afgelopen maanden heb gevolgd. En hoe dit er voor heeft gezorgd dat ik deze kennis en vaardigheden kan toepassen in dit eindproject.

# Week 1
In week 1 zijn we begonnen met het bespreken met Brent en Martijn wat elkaar sterke kanten zijn. Brent is goed in het maken van designs en Martijn zijn sterke kant ligt bij Front-end. Zelf ben ik ook goed in Front-end en kan ik een beetje server-side programmeren. Na dat we kennis hadden gemaakt zijn we begonnen met het uitdenken van onze applicatie en hoe dit er uit zou moeten komen te zien. Dit hebben we gedaan in een Teams gesprek en hebben we verschillende onderdelen op ons Project board opgeschreven. Vervolgens hebben we een Figma bestand gemaakt en zijn we bezig gegaan met het maken van designs gezamenlijk. Omdat we deze week minder tijd hebben door pinksterdag kunnen we waarschijnlijk een minder mooi prototype opleveren dan we willen. Een vereiste van onze docenten was het opleveren van een prototype dat wel code bevat.

## API
Voor dit project moeten wij gebruik maken van een API. De HvA en bRAIN hebben ons gevraagd om te kijken naar de KNMI API en of we hier mee de hoeveelheid neerslag dat valt op een plaats kunnen ophalen. Wanneer we deze data kunnen ophalen kunnen we berekenen hoeveel water er per m2 valt en zo dus kunnen berekenen hoeveel water er op een dak valt en wegstroomt naar een regenton. Echter tijdens het uitzoeken hiervan ben ik tegen enkele problemen opgelopen. We moeten namelijk de gebruiker waarschuwen dat de regenton bijna vol zit wanneer er bijvoorbeeld een hevige regenbui aankomt. Hierdoor kan de gebruiker zijn ton legen en wordt er geen water verspilt. De KNMI API die geeft alleen maar historische data terug en niet toekomstige data waardoor je dit nooit zou kunnen realiseren. Hier ben ik achter gekomen na dat het mij ook niet lukte om de data te fetchen middels JavaScript. Er moet dus gezocht worden naar een andere API om dit wel te kunnen realiseren.

Ik heb vervolgens gekeken naar de Weerlive API en de MeteoServer API. De weerlive API weergeeft actuele weergegevens van het KNMI rechtstreeks uit het 10 minutennetwerk. De meteoserver API geeft een meerdaagse verwachting terug namelijk tot 10 dagen in de toekomst: De eerste vier dagen wordt per uur gegeven en de dagen erna per drie uur. Ook kun je eenvoudig bij deze API de neerslaghoeveelheid in mm terugkrijgen. Ik ben vervolgens een developer account gaan aanmaken waarmee ik 500 datarequests gratis krijg. De API geeft data terug in een JSON format.

Ik ben met deze informatie gaan testen of ik de meteoServer API aan de gang kon krijgen.

```js
// URL for the weather data
const weatherDataUrl = 'https://data.meteoserver.nl/api/dagverwachting.php?locatie=Groningen&key=b198b5ea7b';

// Fetch the data
fetch(weatherDataUrl)
    .then(response => {
        if (!response.ok) {
            throw new Error('Network response was not ok');
        }
        return response.json();
    })
    .then(data => {
        // The rainfall data is 'tot_neersl' in your provided data
        let rainData = data.data[1].tot_neersl;
        
        // Update the paragraph with ID 'rainData' with the fetched rain data
        document.getElementById('rainData').textContent = `Expected rainfall today: ${rainData} mm.`;
    })
    .catch(error => {
        console.error('There has been a problem with your fetch operation:', error);
    });
```

Hiermee krijgen we het volgende JSON terug

```json
avg_temp
: 
"15"
dag
: 
"07-06-2023"
max_temp
: 
"21"
min_temp
: 
"8"
neersl_perc_dag
: 
"0"
sunder
: 
"21:58"
sup
: 
"05:06"
toestand
: 
"halfbewolkt"
tot_neersl
: 
"0"
tot_zond
: 
"698"
windb
: 
"3"
windkmh
: 
"14.4"
windknp
: 
"8"
windr
: 
"25"
windrltr
: 
"NO"
winds
: 
"4"
zond_perc_dag
: 
"97"
```

We kunnen dus zien bij neerslag het aantal mm dat is gevallen. In de fetchURL zien we bij de query de parameter Groningen staan. Deze kunnen we dus veranderen naar de gewilde plaatsnaam. Dit is het eerste opzetstuk wat we nodig hebben om vervolgens onze applicatie te kunnen realiseren.

## Debrief
Ook heb ik deze week de debrief geschreven aan de hand van de handleiding die Koop Reynders ons gegeven heeft. Ik zag op de github repository staan dat we deze moesten gebruiken. Ik heb geprobeerd aan de hand van deze handleiding de debrief goed te beschrijven. Deze staat in onze design rationale.

## Design
We zijn deze week begonnen met het maken van het eerste design voor ons prototype. We hebben gekozen om het design te maken in Figma omdat je hier efficiënt samen kan werken. Brent en ik zijn hier voornamelijk mee bezig geweest en Martijn is dit vervolgens om gaan zetten in code. We hebben gekozen om een uitschuifbaar menu te maken waarin de gebruiker naar haar gegevens kan kijken. Hier kunnen de gegevens vervolgens aangepast worden wanneer er bijvoorbeeld een nieuwe regenton is aangeschaft. Ook moet dit gebeuren als je bijvoorbeeld verhuist naar een andere locatie. We hebben gekozen om de button voor het legen van de regenton rood te maken zodat dit meld aan de gebruiker dat dit een onomkeerbare stap is. Ook wordt er nog een melding verstuurt aan de gebruiker. De regenton is nu nog een beetje schaars gemaakt maar hier willen we uiteindelijk een eigen illustratie voor gebruiken.
![Designvoorproductbio](https://github.com/Davi9898/Productbiografie/assets/76910947/79262809-86f4-4f60-b442-205c5822c8fe)


### Resources
* https://meteoserver.nl/weersverwachting-API.php
* https://developer.dataplatform.knmi.nl/apis
* https://meteoserver.nl/weersverwachting-API.php