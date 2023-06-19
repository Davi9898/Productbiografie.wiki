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