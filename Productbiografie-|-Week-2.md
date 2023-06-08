## API
Deze week ben ik aan de slag gegaan om een implementatie te maken van de API. Ik ben erachter gekomen dat ik beter de API van openMeteo kan gebruiken omdat deze gratis is. De Meteoserver api kost namelijk 45,- per maand en je hebt maar 500 free requests. Hierdoor moest ik even omswitchen maar uiteindelijk komt dit goed. Ik ben begonnen met het server-side schrijven van de fetch:
```js
import fetch from 'node-fetch';

export const getWeatherData = (latitude, longitude, daily, timezone) => {
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&daily=${daily}&timezone=${encodeURIComponent(timezone)}`;

  return fetch(url)
    .then(response => response.json())
    .catch(error => console.error(`Error: ${error}`));
}
```
Vervolgens wanneer we deze hebben geschreven in een ander mapje kunnen we hem importeren in onze index.js om er gebruik van te maken. Vervolgens roepen we de functie aan en ontvangen we een JSON in de terminal. 