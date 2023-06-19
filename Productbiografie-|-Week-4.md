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

// Define a model
const UserInfo = mongoose.model('UserInfo', UserInfoSchema);

export { UserInfo };
```
Door de bijbehorende package mongoose en dotenv te importeren kunnen we een verbinding maken met mongoDB. Door middel van de mongoose connect maken we een verbinding en vervolgens met de dotenv zorgen 