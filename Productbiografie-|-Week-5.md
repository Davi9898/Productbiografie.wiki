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