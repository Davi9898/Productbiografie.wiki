# Laatste loodjes
Tijdens de laatste week wil ik de puntjes op de i gaan zetten voor ons product. De core functionaliteit is zo goed als af maar er zijn nog wel wat leuke onderdelen die we kunnen toevoegen. Ik heb me als eerst ingezet om de grote functie GetWeatherData op te splitsen in twee aparte functies en deze dan ook in een apart mapje te zetten. Deze zijn opgesplitst omdat ze allebei toch net iets anders deden en dit zorgt er uiteindelijk voor dat code beter leesbaar is. 
```js
export const calculateAndStoreStatistics = async (data, userInfo) => {
    console.log(data)
    let fullRainBarrelDay = '';
    let nextRainDay = '';
    let nextRainAmount = 0;

    data.daily.precipitation_sum.some((precipitation, index) => {
        if (userInfo.rainAmount > 400 && fullRainBarrelDay === '') {
            fullRainBarrelDay = data.daily.time[index];
        }
        if (precipitation > 0 && nextRainDay === '') {
            nextRainDay = data.daily.time[index];
            nextRainAmount = precipitation;
        }
        return false;
    });

    userInfo.fullRainBarrelDay = fullRainBarrelDay ? fullRainBarrelDay : 'Geen volle ton in de komende 7 dagen.';
    userInfo.nextRainDay = nextRainDay ? nextRainDay : 'Geen regen verwacht komende 7 dagen';
    userInfo.nextRainAmount = nextRainAmount;

    // Save updated userInfo
    await userInfo.save();
}
```
De functie doet een aantal voorspellingen die te maken zijn op basis van de weergegevens die uit de data te lezen zijn. Er worden eerst drie variabelen ingesteld en vervolgens lopen we de komende weersvoorspellingen door met de 'some' functie. De functie gaat door elke array heen van de dagelijkse neerslagsom. Er wordt eerst gecontroleerd of de ton niet vol is en of de variabele niet is ingesteld als er is voldaan dan wordt de variabele ingesteld op de huidge dan van de weersvoorspelling. Vervolgens controleert het de neerslag van de huidige dag van de weersvoorspelling en of dit niet meer dan 0 is. Dan wordt de nextRainDay ingesteld op de de dag van de weersvoorspelling. Hierna worden de waarden bijgewerkt van de gebruikersinformatie. Als er geen dag is gevonden dan worden standaardberichten ingesteld.
```js
import { UserInfo } from './db.js';

export const collectAndStoreRainData = async (data, userInfo) => {
    const currentDayPrecipitation = data.daily.precipitation_sum[0];
    let totalRain = userInfo.rainAmount || 0;

    totalRain += (currentDayPrecipitation * userInfo.roofSurface);
    userInfo.totalRainCollected = userInfo.totalRainCollected ? userInfo.totalRainCollected + (currentDayPrecipitation * userInfo.roofSurface) : (currentDayPrecipitation * userInfo.roofSurface); // new line

    userInfo.rainAmount = parseFloat((totalRain > 400 ? 400 : totalRain).toFixed(1));

    // Save updated userInfo
    await userInfo.save();
}
```
Deze functie verzamelt en slaat regengegevens op van de Meteo API. De functie gebruikt deze gegevens om de hoeveelheid regenwater te berekenen die de gebruiker met het oppervlakte van het dak kan verzamelen. Deze informatie wordt opgeslagen zodat we het kunnen gebruiken.

Vervolgens heb ik een modal toegevoegd om aan de applicatie voor het weergeven van notificaties. Dit om feedback te geven aan de gebruiker wanneer de regenton bijvoorbeeld vol zit.
```ejs
<dialog open id="notification_modal" class="modal">
    <div class="modal-content">
        <span class="close">&times;</span>
        <h4>Notificaties</h4>
        <p>Je regenton is bijna vol!</p>
    </div>
</dialog>
```

Ik heb dit gedaan door gebruik te maken van een svg en deze klikbaar te maken. Vervolgens heb ik een ::after toegevoegd op het div elementje wat rondom de SVG staat om een bolletje te creëren. Dit bolletje laat de gebruiker weten dat er een notificatie is.
```css
.notification_svg::after {
    content: '';
    width: 10px;
    height: 10px;
    background-color: rgb(255, 86, 86);
    display: block;
    position: absolute;
    left:0;
    bottom: 5px;
    border-radius: 50%;
}
```
![image](https://github.com/Davi9898/Productbiografie/assets/76910947/07c86f03-a6f5-4691-884d-eb023f860347)

```js
const isRaining = weatherData.daily.precipitation_sum[0] > 1;
```

Vervolgens ben ik heel veel bugs gaan fixen, teveel om op te noemen. Allemaal te maken met de logica van de API en de styling. Vervolgens ben ik de regen gif gaan koppelen aan de precipitation sum. Wanneer deze hoger is dan 1mm krijgen we de regenanimatie te zien die we hier boven zien.

Om de voorspelling van wanneer de ton vol zit werkend te krijgen moet de functie veranderen:

```js
export const calculateAndStoreStatistics = async (data, userInfo) => {
    let fullRainBarrelDay = '';
    let nextRainDay = '';
    let nextRainAmount = 0;

    // Tijdelijke variabele voor regenhoeveelheden
    let projectedRainAmount = userInfo.rainAmount;

    for (let index = 0; index < data.daily.precipitation_sum.length; index++) {
        const precipitation = data.daily.precipitation_sum[index];
        
        const rainInLitres = userInfo.roofSurface * precipitation;

        // Toevoegen aan projected hoeveelheid
        projectedRainAmount += rainInLitres;
        
        // Als het de eerste rainy day is noteer
        if (precipitation > 0 && nextRainDay === '') {
            nextRainDay = data.daily.time[index];
            nextRainAmount = precipitation;
        }

        // Als de ton vol is en het is de eerste keer
        if (projectedRainAmount >= 400 && fullRainBarrelDay === '') {
            fullRainBarrelDay = data.daily.time[index];
            // Stopt het toevoegen als het niet meer nodig is.
            break;
        }
    }

    userInfo.fullRainBarrelDay = fullRainBarrelDay ? fullRainBarrelDay : 'Niet bekend';
    userInfo.nextRainDay = nextRainDay ? nextRainDay : 'Geen regen verwacht komende 7 dagen';
    userInfo.nextRainAmount = nextRainAmount;

    // Save updated userInfo
    await userInfo.save();
}
```
et doet dit door een tijdelijke variabele projectedRainAmount te maken, gebaseerd op de huidige userInfo.rainAmount. Deze variabele gedraagt zich als een simulatie van de rainAmount in je systeem. Het is onze zandbak om te spelen met hypothetische scenario's, zonder de echte data te verstoren.

Vervolgens gaat de functie door elke dag in de weersvoorspelling en voegt de hoeveelheid regen die op die dag zou vallen toe aan projectedRainAmount. Op de eerste regendag noteert het die dag en de hoeveelheid regen. Het gaat door met het "vullen" van de projectedRainAmount tot het de capaciteit van de ton (400 liter) bereikt. Op dat moment noteert het die dag.

Ook heb ik nog even een error state toegevoegd aan het einde. Hiervoor moest ik de fetch een beetje omschrijven:
```js
import fetch from 'node-fetch';

export const getWeatherData = async (latitude, longitude, daily, timezone) => {
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&daily=${daily}&timezone=${encodeURIComponent(timezone)}`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (!response.ok) {
      // The response was not OK, throw an error
      throw new Error(data.message || 'Unknown error occurred while fetching weather data');
    }

    // Return data if everything went well
    return data;
  } catch (error) {
    // The error could be from fetch or if the response was not ok.
    console.error(`Error: ${error}`);
    throw error; // This will allow the calling function to handle the error as needed
  }
};
```
Zodat we een error state kunnen renderen wanneer de fetch niet goed gaat.

Vervolgens heb ik ook nog de server gehost op Railway zodat deze online staat.

## Eindpresentatie
Bij onze eindpresentatie hebben we ons prototype gepresenteerd aan Timo en Mees. Ik ben samen met hen de prototype doorgelopen en daarna hebben ze feedback gegeven. Ze waren erg positief over ons prototype en vonden dat we goed gecommuniceerd hebben over wat wel en niet mogelijk zou zijn in de afgelopen 5 dagen.

### Feedback
Dit team heeft in korte tijd een goed werkend product afgeleverd en de verwachtingen (bovengemiddeld) waargemaakt. Feedback werd goed meegenomen en er is in het product veel aandacht geweest voor verlangd design. Er zitten in het product wel verbeterpunten om tot een eindproduct te komen, maar de core-functionaliteit werkt grotendeels. Alleen het aanpassen van gegevens werkt nog niet optimaal, wat wel core-functionaliteit werd geacht, zoals de grootte van de regenton. Desondanks heeft het team bovengemiddeld gepresteerd en een product afgeleverd waar we als opdrachtgever verder mee kunnen om te voldoen aan de vragen van onze klanten. Het design en animaties sloten aan bij onze wens. Heel erg bedankt team! We zijn erg tevreden. 