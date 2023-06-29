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
Vervolgens wanneer we deze hebben geschreven in een ander mapje kunnen we hem importeren in onze index.js om er gebruik van te maken. Vervolgens roepen we de functie aan en ontvangen we een JSON in de terminal. We kunnen nu deze functie gebruiken om de latitude en longitude mee te geven als parameters en kunnen we specifieke data ophalen.

```js
getWeatherData(52.30, 5.62, 'precipitation_sum', 'Europe/Berlin')
    .then(data => {
        if (!userInfo.rainBarrelEmptied) {
       
        let totalRain = 0;
        data.daily.precipitation_sum.forEach((precipitation) => {
            totalRain += precipitation;
        });
        userInfo.rainAmount = parseFloat((totalRain * userInfo.roofSurface).toFixed(1));
      
        console.log(`Total rain collected: ${userInfo.rainAmount}`);
    }
    })
    .catch(error => console.error(`Error: ${error}`));
```
Hiermee krijgen we de data terug van Slovenië omdat het momenteel erg droog is in Europa. Slovenië heeft enige neerslag de komende dagen dus ik hoop hiermee iets te kunnen testen.
Achteraf bleek dit even lastiger gedaan voor mij dan ik dacht dus heb ik een test functie geschreven:
```js
function testRainCollection() {
    if (!userInfo.rainBarrelEmptied) {
    let fakeData = {
      daily: {
        precipitation_sum: [ 2.00, 2.00] // Adjust these values for different tests
      }
    };
  
    let totalRain = 0;
    fakeData.daily.precipitation_sum.forEach((precipitation) => {
      totalRain += precipitation;
    });
    
    userInfo.roofSurface = 32; 
    userInfo.rainAmount = (totalRain * userInfo.roofSurface).toFixed(1);
    if (userInfo.rainAmount > 200) {
        userInfo.rainAmount = 200;
    }
    console.log(`Total rain collected: ${userInfo.rainAmount}`);
}
  }
```
Deze heb ik vervolgens meegegeven aan de /test route zodat we hiermee kunnen testen. Ook zorg ik ervoor dat de index pagina de rendered wordt zodat we deze gewoon kunnen gebruiken.
```js
app.get('/test', (req, res) => {
    testRainCollection(); 
    res.render('index', { userInfo: userInfo });
});
```

## Regenton
Deze week heb ik het op me genomen om de regenton te gaan ontwerpen. Ik heb gekozen om een authentieke regenton te maken. Zo'n eentje die je in cartoons ziet. Omdat mensen denk ik vaak dit als beeld hebben bij een regenton. Deze ben ik gaan ontwerpen in Figma.
![Group 43](https://github.com/Davi9898/Productbiografie/assets/76910947/db0231f4-4725-411f-88d6-bc3e925f0212)

Vervolgens heb ik voor 5 verschillende 'thresholds' voor deze ton ontworpen. Hiermee kunnen we de gebruiker laten weten hoe vol de ton zit op een visuele wijze. Deze heb ik vervolgens als SVG's geimplementeerd in onze code. Een if statement bepaald vervolgens welke SVG laten zien wordt.
```ejs
 <% if (userInfo.rainAmount == 0) { %>
                <img src="./images/barrel0.svg" alt="Rain barrel level 1">
            <% } else if (userInfo.rainAmount >= 1 && userInfo.rainAmount <= 50) { %>
                <img src="./images/barrel1.svg" alt="Rain barrel level 2">
            <% } else if (userInfo.rainAmount >= 51 && userInfo.rainAmount <= 100) { %>
                <img src="./images/barrel2.svg" alt="Rain barrel level 3">
            <% } else if (userInfo.rainAmount >= 101 && userInfo.rainAmount <= 150) { %>
                <img src="./images/barrel3.svg" alt="Rain barrel level 4">
            <% } else if (userInfo.rainAmount >= 151 && userInfo.rainAmount <= 500) { %>
                <img src="./images/barrel4.svg" alt="Rain barrel level 5">
            <% } %>
```
Vervolgens ben ik het design gaan aanpassen om de regenton daadwerkelijk in het design te krijgen. Om dit te doen moest ik het een klein beetje omgegooid worden:

![Homepage](https://github.com/Davi9898/Productbiografie/assets/76910947/1cf2c21f-2667-46dd-b407-88911674695c)

### Legen regenton
Het legen van de regenton is een belangrijk onderdeel van de ton. Er moet een button aanwezig zijn waar de ton mee geleegd kan worden zodat de gebruiker opnieuw water kan gaan vangen. Voor dit onderdeel had ik wat problemen omdat de ton de heletijd automatisch weer gevult werd nadat hij geleegd werd. Voor de button heb ik de volgende client-side JavaScript geschreven die 3 EventListeners toevoegt aan de buttons. De button geeft namelijk eerst een popup om een forgiving aspect toe te voegen aan het design. Gebruikers kunnen hierdoor niet perongeluk de ton legen.

Server-side:
```js
app.post('/empty', (req, res) => {
    console.log('Emptying the rain barrel...');
    userInfo.rainAmount = 0;
    userInfo.rainBarrelEmptied = true; // Set this to true when the rain barrel is emptied
    res.status(200).json({ message: "Rain barrel emptied successfully." });
});
```
Client-side:
```js
emptyButton.addEventListener('click', (e) => {
    console.log('Empty button clicked');
    e.preventDefault();
    popup.classList.remove('none');
});

confirmEmptyButton.addEventListener('click', () => {
    fetch('/empty', {
        method: 'POST'
    })
    .then(response => response.json())
    .then(data => {
        console.log(data.message);
        window.location.reload();
    });
});

cancelButton.addEventListener('click', () => {
    console.log('Cancel button clicked');
    popup.classList.add('none');
});
```
De user info krijgt standaard mee dat de rainBarrelEmptied state false is waardoor we niet het probleem krijgen dat de ton onmiddelijk bijgevuld wordt wanneer deze geleegd is. Hierdoor kan de ton weer opnieuw regen verzamelen.

## Code review met Justus
We hebben met Justus een code review gedaan en zijn er achter gekomen dat we MagicLinks moeten gebruiken om de user in te loggen. Ook moeten we proberen de core functionaliteit eerst klaar te hebben voordat we aan andere zaken gaan werken.

## Presentatie week 2
Deze week lieten we voor het eerst zien dat we een API werkend hadden aan onze opdrachtgever. En hoe het eruit zal zien als de regenton gevuld zou zijn. Ook kreeg ik te horen dat de regenton die ik had gemaakt te veel op een wijnvat leek. Dus deze moest ik aanpassen volgende week.
