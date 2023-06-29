### Database implementeren
Om onze applicatie werkend te krijgen en bij te houden hoeveel water er bijvoorbeeld is bespaard moeten we een database implementeren. Ook kunnen we hier unieke gebruikers bijhouden. Data kan hier worden opgeslagen zoals de hoeveelheid regenpijpen, regentonnen en het aantal m2 dak. Ik heb gekozen voor een noSQL database MongoDB om mee te werken.

```js
import mongoose from 'mongoose';
import dotenv from 'dotenv';
dotenv.config();

// Connect to MongoDB
mongoose.connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true });

const db = mongoose.connection;
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', function() {
  console.log("Connected to the database!");
});

// schema definiëren
const UserInfoSchema = new mongoose.Schema({
  rainAmount: Number,
  waterDrains: Number,
  rainBarrels: Number,
  roofSurface: Number,
  rainBarrelEmptied: Boolean,
});


const UserInfo = mongoose.model('UserInfo', UserInfoSchema);

export { UserInfo };
```
Door de bijbehorende package mongoose en dotenv te importeren kunnen we een verbinding maken met mongoDB. Door middel van de mongoose connect maken we een verbinding en vervolgens met de dotenv zorgen we ervoor dat de URI niet mee gepushed wordt naar de github repo. In de firstInfo route zorgen we ervoor dat het new UserInfo object opgeslagen wordt in de database wanneer we het formulier invullen. 
```js
app.post('/firstInfo', (req, res) => {
    console.log('firstInfo doet het')
    const userInfo = new UserInfo({
        roofSurface: req.body.boardingDak,
        rainBarrels: req.body.boardingPijpen,
        waterDrains: req.body.boardingTonnen,
        rainAmount: 0, 
        rainBarrelEmptied: false,
    });

    userInfo.save()
        .then(doc => {
            return res.redirect('/');
        })
        .catch(err => {
            return res.status(500).send(err);
        });
});
```
Vervolgens zeggen we in de / route dat wanneer er nog geen data beschikbaar is dan renderen we de zero view en als er wel data is renderen we de index view.
```js
try {
        // Get the most recent UserInfo from the database
        const userInfo = await UserInfo.findOne().sort('-_id').exec();
        
        if (userInfo) { // check if userInfo is not null
            console.log(`Rendering index page with rain amount: ${userInfo.rainAmount}`);
            if (userInfo.rainBarrels == null) {
                res.render('zero', { currentDate: currentDate })
            } else {
                res.render('index', { userInfo: userInfo, currentDate: currentDate, currentPage })
            }
        } else { // in case userInfo is null
            res.render('zero', { currentDate: currentDate }) 
        }
    } catch (err) {
        console.log(err);
        res.status(500).send(err);
    }
```
Dit zorgt er voor dat de gebruiker die gekoppeld is aan de database niet weer op de onboarding komt maar gelijk op de homepage en al haar data daar kan zien. Ook in de settings moeten we een promise schrijven om er voor te zorgen dat de data uit de database gehaald kan worden en ook dat we de data kunnen vervangen. 
```js
app.get('/settings', async (req, res) => {
    const currentPage = 'settings';
    try {
        const userInfo = await UserInfo.findOne().sort('-_id').exec();
        res.render('settings', { userInfo: userInfo, currentPage });
    } catch (err) {
        console.log(err);
        res.status(500).send(err);
    }
});

app.post('/edit', async (req, res) => {
    const currentPage = 'settings';
    try {
        const updatedUserInfo = await UserInfo.findOneAndUpdate(
            {}, 
            {
                roofSurface: req.body.Dakoppervlak,
                waterDrains: req.body.Regenpijpen,
                rainBarrels: req.body.Regentonnen
            },
            {
                new: true, // return de update userInfo
                useFindAndModify: false // MONGODB deprecation warning
            }
        );

        if (!updatedUserInfo) {
            return res.status(404).send();
        }

        // Render settings page met updated info
        return res.render('settings', { userInfo: updatedUserInfo, currentPage });

    } catch (error) {
        console.log(error);
        return res.status(500).send(error);
    }
});
```
Om voor onze opdracht gever de onboarding weer te geven heb ik de volgende route geschreven om alle data te verwijderen uit de database zodat je weer op de onboarding kan komen. Anders kan dit namelijk niet meer.
```js
app.get('/reset', async (req, res) => {
    try {
        await UserInfo.deleteMany({});
        res.send("All user data has been deleted.");
    } catch (err) {
        console.log(err);
        res.status(500).send(err);
    }
});
```

Vervolgens ben ik bijna bezig geweest om een functionaliteit toe te voegen aan onze applicatie die er voor zorgt dat er meerdere regentonnen bij komen. Dit is echter best een grote functionaliteit om te implementeren kwam ik achter. Dit heeft me redelijk wat tijd gekost maar heb toen besloten om toch verder te gaan met de core functionaliteit van het project. De extra regentonnen toevoegen is volgens de opdrachtgever niet persee core functionaliteit omdat de meeste mensen er toch maar 1 hebben. En omdat het om een prototype gaat is het geen probleem. 
Vervolgens ben ik verder gegaan om een cron job te installeren in onze applicatie. Deze cron job wordt gebruikt om een vast moment van de dag te nemen om een functie uit te voeren. Ook kan je dit dus om de minuut doen. Eerst moet je deze importeren:
```js
import cron from 'node-cron';
```
Vervolgens heb ik mijn functie om het weer op te halen omgeschreven naar een updateWeather functie zodat we er een promise van kunnen maken en de gegevens in de database kunnen opzoeken. MongoDB accepteert geen callbacks dus gebruiken we een promise.
```js
async function updateWeatherData() {
    try {
        const userInfo = await UserInfo.findOne().sort('-_id').exec();
        const data = await getWeatherData(52.37, 4.89, 'precipitation_sum', 'Europe/Berlin');

        console.log(data)
        let totalRain = userInfo.rainAmount || 0;
        let fullRainBarrelDay = '';
        let nextRainDay = '';
        let nextRainAmount = 0;

        data.daily.precipitation_sum.some((precipitation, index) => {
            totalRain += (precipitation * userInfo.roofSurface);
            if (totalRain > 400) {
                fullRainBarrelDay = data.daily.time[index];
                return true;
            }
            if (precipitation > 0 && nextRainDay === '') {
                nextRainDay = data.daily.time[index];
                nextRainAmount = precipitation;
            }
            return false;
        });

        userInfo.rainAmount = parseFloat((totalRain > 400 ? 400 : totalRain).toFixed(1));
        userInfo.fullRainBarrelDay = fullRainBarrelDay ? fullRainBarrelDay : 'Geen volle ton in de komende 7 dagen.';
        userInfo.nextRainDay = nextRainDay ? nextRainDay : 'Geen regen verwacht komende 7 dagen';
        userInfo.nextRainAmount = nextRainAmount;

        // Save updated userInfo
        await userInfo.save();

    } catch (error) {
        console.error(`Error: ${error}`);
    }
}
```
Op de ochtend van de presentatie hebben we alles gemerged en zijn we erachter gekomen dat het niet meer werkte. Ik ben dit gaan bugfixen en kwam erachter dat Brent perongeluk alle inputs hetzelfde had gemaakt. Hierdoor werd het als een array naar de server gestuurd en deze kon dit niet accepteren waardoor de app crashte. 
Hierna ben ik er achter gekomen dat de statistics.ejs view niet meer de data rendered door deze update van mijn code. Ook 

## Design review met Vasilis
Met Vasilis ben ik deze week gaan kijken voor een mogelijkheid om meerdere tonnen te implementeren. Uiteindelijk blijkt dit nog best een lastige opgave om meerdere tonnen te implementeren. Ik ben dit gaan vragen omdat de functionaliteit erg lastig is om toe te voegen ben ik achter gekomen. Vasilis gaf aan dat het een moeilijke implementatie is om toe te voegen en ook veel werk geeft. Hij gaf wel enkele mogelijkheden dus als er tijd voor is willen we dit implementeren.

## Code review met Robert
Ik heb mijn product laten zien aan Robert en hij leek erg tevreden. Hij gaf als tip om een cron-job te gebruiken voor het dagelijks instellen van een API fetch.

## Presentatie week 4
Tijdens onze presentatie van week 4 hebben we ons prototype laten zien die al redelijk de functionaliteit er in had zitten. Ze gaven aan dat bij de anmiatie er altijd een laagje water blijft liggen in de regenton. Dit omdat er altijd smurrie ligt onderin de regenton. We moesten verder werken aan onze applicatie en ons klaar maken voor de eindpresentatie.