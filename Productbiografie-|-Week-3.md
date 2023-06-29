### Regenton
Als feedback vorige week bij onze opdrachtgever hadden we gekregen dat onze regentoon te cartoon achtig was. Hier moest ik dus uiteindelijk een oplossing voor zoeken en ben uiteindelijk bezig gegaan met het ontwerpen van een nieuwe regenton. Onze opdrachtgevers hadden aangegeven dat we hen konden berichten om voor feedback te vragen gedurende de week. Dit ben ik dan ook gaan doen om een soepel samenwerking te hebben. Voor dit ontwerp heb ik gekozen om minder bezig te zijn met een soort frans wijnvat maar echt op een plastic regenton achtig idee. Dit namelijk omdat onze opdrachtgever ook een regenton heeft en deze heeft hij laten zien. Hierdoor heb ik inspiratie kunnen opdoen.

![Screenshot 2023-06-19 152038](https://github.com/Davi9898/Productbiografie/assets/76910947/23b9c943-cd0b-4922-8343-581b635173cd)

Na het sturen van deze 4 varianten van de regenton heeft Jesse mij laten weten dat hij een combinatie wilde van 2 en 4. Na dit te horen hebben gekregen ben ik meteen weer aan de slag gegaan om een verbeterde regenton te maken. Bij deze regenton ben ik verder gegaan met het ontwerpen van een tussenontwerp van de twee andere ontwerpen.

![screenshot2](https://github.com/Davi9898/Productbiografie/assets/76910947/5ade8fe2-7405-446f-95e8-685976a107c0)

Uiteindelijk leek het me ook een leuk idee om de regen ton in een omgeving te zetten wat een beetje visueel aantrekkelijk is. Ik heb gekeken naar de huisstijl van de website van SPATwater en heb toen het volgende design geïmplementeerd rondom de regenton:

![landschapregenton](https://github.com/Davi9898/Productbiografie/assets/76910947/d9040ca5-905c-46ef-8d4f-5b59dd224b55)

Na het implementeren van de regenton. Heb ik weer feedback gevraagd aan Jesse en toen heb ik te horen gekregen dat de regenpijp weg mag, en dat de achtergrond erg leuk is maar iets meer een tuinsetting mag hebben. Vervolgens heb ik het stokje doorgegeven aan Brent om dit af te maken. Brent was verantwoordelijk voor het maken van het design.

### Api Regenton vol / volgende bui
Onze opdrachtgever wilt dat we gebruik maken van een eerst volgende datum wanneer het regent en ook een datum wanneer de ton vol is. Om dit voor elkaar te krijgen ben ik bezig gegaan met het JavaScript Date object die ik van mijn express server naar mijn EJS view zl sturen. Door deze mee tegeven in de route kunnen we er gebruik van maken.

```js
let options = { day: 'numeric', month: 'long' };
let currentDate = new Date().toLocaleDateString('nl-NL', options);
``` 

We initialiseren de variabelen zodat we Nederlandse datumgeving terugkrijgen. Hiermee kunnen we vervolgens de datum goed displayen zoals het op de vormgeving stond. Vervolgens als de userInfo.RainBarrelEmptied dus niet geleegd is dan voert hij de volgende initialisatie uit:

```js
if (!userInfo.rainBarrelEmptied) {
            let totalRain = userInfo.rainAmount || 0; // Begin met de hoeveelheid in de ton
            let fullRainBarrelDay = '';
            let nextRainDay = '';
            let nextRainAmount = 0;
            data.daily.precipitation_sum.some((precipitation, index) => {
                totalRain += (precipitation * userInfo.roofSurface);
                if (totalRain > 400) { // 400 is capaciteit
                    fullRainBarrelDay = data.daily.time[index];
                    return true; // stopt de iteratie wanneer de ton vol is
                }
                if (precipitation > 0 && nextRainDay === '') {
                    nextRainDay = data.daily.time[index];
                    nextRainAmount = precipitation;
                }
                return false;
            });
            
            userInfo.rainAmount = parseFloat((totalRain > 400 ? 400 : totalRain).toFixed(1)); // rainAmount niet boven de 400.
            userInfo.fullRainBarrelDay = fullRainBarrelDay ? fullRainBarrelDay : 'Geen volle ton in de komende 7 dagen.';
            userInfo.nextRainDay = nextRainDay ? nextRainDay : 'Geen regen verwacht komende 7 dagen';
            userInfo.nextRainAmount = nextRainAmount;
```

Hij kijkt naar de dagelijkse neerslag som en berekent dit * de oppervlakte van het dak. Hij weet hierbij dat 1m2 gelijk staat aan 1L. Vervolgens er van uitgaan. Als de totalRain gorter wordt dan 400 wat de capaciteit van de ton is, dan wordt de huidige dag opgeslagen in 'fullRainBarrelDay' en dan stopt de iteratie. de nextRainDay hier wordt de dag in opgeslagen wanneer de volgende regen dag is en de hoeveelheid in nextRainAmount. Vervolgens worden deze waarden ingesteld op de userInfo.nextRainAmount, userInfo.Rainamount en userInfo.nextRainday. Wanneer er geen regen aankomt en dus de ton niet vol is zal dit worden displayed.

We laten vervolgens zien in onze view:
```ejs
<p><%= userInfo.fullRainBarrelDay %></p>
<p><%= userInfo.nextRainDay %></p>
```

### Code review met Joost
Op woensdag ben ik langs geweest bij Joost voor een code review. Samen met hem heb ik gekeken naar m'n code. Joost gaf eigenlijk alleen als feedback dat we meer met partials zouden kunnen werken.

### Design review met Sanne
Op donderdag ben ik langs geweest bij Sanne voor een design review. Samen met hem heb ik gekeken naar ons design. Hij was vrij positief. Als feedback gaf hij om een tip element toe te voegen in ons design. Bijvoorbeeld op de homepage.

### Implementatie nieuwe design
Deze week zijn we erg druk geweest met de opdrachtgever om heen en weer te communiceren. We wilden ons design namelijk verbeteren omdat we er niet tevreden mee waren. Uiteindelijk hebben we dit nieuwe design gerealiseerd en ben ik begonnen om de home page om te bouwen.

![nieuwehomepagedesign](https://github.com/Davi9898/Productbiografie/assets/76910947/2f6f8e2e-52d5-4986-9aa7-8691ab12432f)

Uiteindelijk heb ik in de index.ejs view het volgende aangepast zodat we ons nieuwe design konden aanpassen. Voor nu worden de verschillende hoeveelheden water in de ton nog veranderd door middel van een if statement:

```ejs
<section class="rainbarrel_visual">
            <div class="rainbarrel_amount">
                <ul>
                    <li><%= currentDate %></li>
                    <li><%= userInfo.rainAmount %>/400 L</li>
                </ul>
            </div>
            <div class="rainbarrel_visual_ground"></div>
            <div class="rainbarrel_visual_images">
            <% if (userInfo.rainAmount == 0) { %>
                <img src="./images/barrel0.svg" alt="Rain barrel level 1">
            <% } else if (userInfo.rainAmount >= 1 && userInfo.rainAmount <= 100) { %>
                <img src="./images/barrel1.svg" alt="Rain barrel level 2">
            <% } else if (userInfo.rainAmount >= 101 && userInfo.rainAmount <= 200) { %>
                <img src="./images/barrel2.svg" alt="Rain barrel level 3">
            <% } else if (userInfo.rainAmount >= 101 && userInfo.rainAmount <= 300) { %>
                <img src="./images/barrel3.svg" alt="Rain barrel level 4">
            <% } else if (userInfo.rainAmount >= 151 && userInfo.rainAmount <= 400) { %>
                <img src="./images/barrel4.svg" alt="Rain barrel level 5">
            <% } %>
            </div>
        </section>

        <section class="visual_button_legen">
            <ul>
              <li id="empty"><button class="leegbutton">Leeg regenton</button></li>
            </ul>
        </section>
```
hierbij is het rainbarrel_amount de hoeveelheid water in de ton en de huidige datum. deze renderen we via het JavaScript date object en halen we uit de functie getWeatherData om door te berekenen hoeveel water er in de ton zit. Het lastige aan dit onderdeel was het juist krijgen van de grond. Deze heeft namelijk buigingen aan de zijkanten waarvoor ik iets moest verzinnen.

```css
.rainbarrel_visual_ground::after {
    background:#E2F3F4;
    content: '';
    position: absolute;
    left: 50%;
    bottom: calc(100% - 2rem);
    width: 600%;
    aspect-ratio: 1;
    border-radius: 50%;
    transform: translateX(-50%);
}

.rainbarrel_visual_ground::before {
    background:#CAF0CE;
    content: '';
    position: absolute;
    left: 50%;
    bottom: 0;
    width: 700%;
    aspect-ratio: 1;
    border-radius: 50%;
    transform: translateX(-50%);
}
```

Hiervoor heb ik een before en after gebruikt om zowaar een grote cirkel te faken rondom het grondvlak. Deze heb ik de bijbehorende kleuren gegeven om vervolgens bij het volgende design aan te komen:

![homepagemetcirkel](https://github.com/Davi9898/Productbiografie/assets/76910947/bdeed07e-bc9e-45cf-a893-77572706a63d)

Vervolgens heb ik me gestort op het designen van de statistieken en gegevens pagina's. Deze moesten ook opnieuw gestyled worden. Dit was te doen alleen met css:
```css
.stats_visual_section {
    background-color:#EDEDED ;
    display: flex;
    flex-direction: column;
    justify-content: center;
    margin: 2rem;
    padding: 2rem;
    border-radius: 10px;
}

.stats_visual_section h3 {
    font-size: 20px;
    font-family: 'Bree Serif', serif;
    color: #3E4F66;
    padding-bottom: 1rem;
    font-weight: 300;
}

.stats_visual_section p {
    color: #3E4F66;
    font-size: 32px;
    font-family: var(--open-sans);
}
```

Vervolgens de gegevens pagina:

```css

.settings_visual_button {
    display: flex;
    justify-content: center;
}

.settings {
    display: flex;
    width: 100%;
    flex-direction: column;
    align-items: stretch; 
}

.formLabel {
    display: flex;
    flex-direction: column;
    margin: 1em .5em;
    align-items: stretch;
    position: relative;
    font-family: 'Bree Serif', serif;
    color: #3E4F66;
    text-align: center;
}
```

Vervolgens kon ik in de statistieken view een toevoeging maken van de onlangs toegevoegde functionaliteit
```ejs
<%= userInfo.nextRainDay %>
<%= userInfo.fullRainBarrelDay %>

## Presentatie week 3
In week 3 hebben we ons nieuwe design laten zien van onze regenton en de werkende API. We kregen te horen dat het leuk was als er een animatie was. Deze hebben we uiteindelijk toegevoegd. Onze opdrachtgever was erg tevreden en wij moesten verder gaan werken aan onze applicatie.
