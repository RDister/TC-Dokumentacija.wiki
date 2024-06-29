# Spletna storitev

## Vzpostavitev Express okolje v Node.js, ter MongoDB [(TC-2)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-2)
**Povezava z MongoDB**

Povezava z MongoDB je vzpostavljena z uporabo knjižnice `mongoose`, ki omogoča shranjevanje in upravljanje podatkov aplikacije. Povezava se vzpostavi ob zagonu aplikacije z ukazom `mongoose.connect(mongoDB)`.
```js
var mongoose = require("mongoose");
var mongoDB = "mongodb+srv://username:password@cluster.mongodb.net/database_name?retryWrites=true&w=majority&appName=Cluster";
mongoose.connect(mongoDB);
mongoose.Promise = global.Promise;
var db = mongoose.connection;
db.on("error", console.error.bind(console, "MongoDB connection error:"));
```
**Uporaba usmernikov (routerjov)**

Usmerniki organizirajo in usmerjajo HTTP zahtevke na ustrezne poti v aplikaciji. Različne entitete (uporabniki, artikli, hladilniki, recepti, trgovine, komentarji) imajo svoje usmernike, ki so definirani v mapi `routes` in vključeni v glavni datoteki `app.js`.
```js
var indexRouter = require("./routes/index");
var usersRouter = require("./routes/userRoutes");
var articlesRouter = require("./routes/articleRoutes");
var foodItemsRouter = require("./routes/foodItemRoutes");
var fridgesRouter = require("./routes/fridgeRoutes");
var recipesRouter = require("./routes/recipeRoutes");
var storeRouter = require("./routes/storeRoutes");
var commentsRouter = require("./routes/commentRecipeRoutes");

app.use("/", indexRouter);
app.use("/users", usersRouter);
app.use("/articles", articlesRouter);
app.use("/foodItems", foodItemsRouter);
app.use("/fridges", fridgesRouter);
app.use("/recipes", recipesRouter);
app.use("/stores", storeRouter);
app.use("/comments", commentsRouter);
```
**Nastavitev vmesne programske opreme (middleware)**

Vmesna programska oprema upravlja HTTP zahtevke in odgovore ter obdelujejo piškotke, dnevnike in statične datoteke. Vključeni so z uporabo `app.use()` funkcije.

```js
app.use(logger("dev"));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());
app.use(express.static(path.join(__dirname, "public")));
```
**Upravljanje Napak**

Napake, ki se pojavijo med izvajanjem aplikacije, so zajete in obdelane s pomočjo vmesne programske opreme. Ustvarimo 404 napake s pomočjo `createError`, splošne napake pa so obdelane in poslane nazaj uporabniku.
```js
app.use(function (req, res, next) {
  next(createError(404));
});

app.use(function (err, req, res, next) {
  res.locals.message = err.message;
  res.locals.error = req.app.get("env") === "development" ? err : {};
  res.status(err.status || 500);
  res.render("error");
});
```

## Dodajanje JWT žetone in CORS [(TC-3)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-3)
Implementacija JWT (JSON Web Token) avtentikacije omogoča varno prijavo uporabnikov in zaščito dostopa do občutljivih podatkov v aplikaciji. JWT se uporablja za ustvarjanje žetonov, ki potrjujejo identiteto uporabnika in se shranijo v piškotkih. Ti žetoni omogočajo preverjanje pristnosti uporabnika pri vsakem zahtevku na zaščitene vire.

Ob prijavi uporabnika se preveri uporabniško ime in geslo s pomočjo metode `UserModel.authenticate`. Če preverjanje uspe, se ustvari JWT žeton z uporabo knjižnice `jsonwebtoken` in tajnega ključa, shranjenega v okoljski spremenljivki `JWT_SECRET`. Ta žeton se nato shrani v piškotek z uporabo `res.cookie`.

Uporabnik pošlje prijavne podatke (uporabniško ime in geslo), ki jih obdelamo v funkciji `login`. Če so podatki pravilni, se ustvari JWT žeton, ki se shrani v piškotek, in uporabnika vrnemo kot JSON objekt.
```js
const jwt = require("jsonwebtoken");
login: function (req, res, next) {
  console.log(req.body);
  UserModel.authenticate(req.body.username, req.body.password, function (err, user) {
    if (err || !user) {
      console.log(err.message);
      return res.status(401).json({ message: err.message });
    }
    const token = jwt.sign(user.toJSON(), process.env.JWT_SECRET);
    res.cookie("token", token, { httpOnly: true });
    console.log(token);
    res.status(200).json(user);
  });
}

```
**Preverjanje Žetona**

Za zaščito dostopa do občutljivih podatkov uporabimo funkcijo `verifyToken`, ki preveri prisotnost in veljavnost JWT žetona v piškotku. Če žeton ni prisoten ali je neveljaven, se uporabniku vrne statusna koda 401 (Unauthorized). Če je žeton veljaven, se uporabnik shrani v `req.user` za nadaljnjo uporabo v zahtevkih.

Funkcijo `verifyToken` uporabimo kot vmesno programsko opremo v zaščitenih poteh, da preverimo, ali je uporabnik prijavljen in avtoriziran za dostop do teh poti.
```js
const jwt = require("jsonwebtoken");

function verifyToken(req, res, next) {
  const token = req.cookies.token;
  if (!token) {
    return res.status(401).json({ message: "No token provided" });
  }
  try {
    const user = jwt.verify(token, process.env.JWT_SECRET);
    req.user = user;
    next();
  } catch (error) {
    res.status(401).json({ error: "Invalid token" });
  }
}

module.exports = verifyToken;
```
Z implementacijo JWT avtentikacije zagotovimo varen način prijave uporabnikov in zaščite dostopa do občutljivih podatkov. Prijava uporabnika generira JWT žeton, ki se shrani v piškotek in se preverja pri vsakem zaščitenem zahtevku, s čimer se zagotovi, da so občutljivi podatki dostopni le avtoriziranim uporabnikom.

**CORS**

CORS omogoča dostop do strežnika iz določenih izvorov za razvoj in testiranje. Konfiguriramo dovoljene izvore v spremenljivki `allowedOrigins` in nastavimo CORS z uporabo funkcije `app.use()`.
```js
var cors = require("cors");
var allowedOrigins = [`http://${process.env.URL}:3000`, `http://${process.env.URL}:3001`];
app.use(
  cors({
    credentials: true,
    origin: function (origin, callback) {
      if (!origin) return callback(null, true);
      if (allowedOrigins.indexOf(origin) === -1) {
        var msg = "The CORS policy does not allow access from the specified Origin.";
        return callback(new Error(msg), false);
      }
      return callback(null, true);
    },
  })
);
```

## Definicija in ustvaritev osnovnih modelelov v Node.js [(TC-49)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-49)
**Primer za foodItem kontroler zbirko (collection)**

Namen implementacije kontrolerja za upravljanje živil (FoodItem) je omogočiti strežniško logiko za upravljanje z živili v hladilniku. Ta kontroler omogoča pridobivanje, ustvarjanje, posodabljanje in brisanje živil v aplikaciji.

Funkcija list omogoča pridobivanje seznama živil iz baze podatkov glede na določen hladilnik. Uporabnik pošlje ID hladilnika kot poizvedbeni parameter, kontroler pa vrne seznam živil, ki so v tem hladilniku. Uporabnik pošlje `GET` zahtevek na `/foodItems` z ID-jem hladilnika kot poizvedbeni parameter `(fridgeRef)`.
```js
list: function (req, res) {
  var fridgeId = req.query.fridgeRef;
  FooditemModel.find({ fridge: fridgeId }, function (err, foodItems) {
    if (err) {
      return res.status(500).json({
        message: "Error when getting foodItem.",
        error: err,
      });
    }
    console.log(fridgeId);
    return res.json(foodItems);
  });
}
```
**Definicija Poti**

V datoteki `routes/foodItemRoutes.js` so definirane poti, ki usmerjajo zahteve na ustrezne funkcije kontrolerja.
```js
var express = require('express');
var router = express.Router();
var foodItemController = require('../controllers/foodItemController.js');

/*
 * GET
 */
router.get('/', foodItemController.list);

/*
 * GET
 */
router.get('/:id', foodItemController.show);

/*
 * POST
 */
router.post('/', foodItemController.create);

/*
 * PUT
 */
router.put('/:id', foodItemController.update);

/*
 * DELETE
 */
router.delete('/:id', foodItemController.remove);

module.exports = router;
```
**Definicija Sheme za foodItem**

Shema je definirana v datoteki `models/commentRecipeModel.js`. Vsak foodItem vsebuje ime in referenco na hladilnik, kjer je ta sestavina.
```js
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

var commentRecipeSchema = new Schema({
  text: String,
  date: Date,
  postedBy: {
    type: Schema.Types.ObjectId,
    ref: "user",
  },
  recipe: {
    type: Schema.Types.ObjectId,
    ref: "recipe",
  },
});

module.exports = mongoose.model("commentRecipe", commentRecipeSchema);
```
Podobno smo implementirali kontrolerje in sheme za article, commentRecipe, fridge, recipe, store in user, kar omogoča popolno upravljanje z različnimi entitetami v aplikaciji.

## Dodajanje reCaptcha [(TC-50)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-50)
Namen implementacije reCAPTCHA je izboljšati varnost registracijskega postopka in preprečiti avtomatizirane prijave. Uporablja se Google reCAPTCHA storitev za zagotavljanje, da so vsi registracijski poskusi izvedeni s strani dejanskih uporabnikov.

V zalednem delu aplikacije preverimo reCAPTCHA odgovor s pošiljanjem POST zahtevka na Google reCAPTCHA API. V čelni komponenti ReCAPTCHA inicializiramo z ustreznim ključem (sitekey) in uporabimo referenco za kasnejšo uporabo pri preverjanju.

**Uporaba v zalednem delu (backend)**

Najprej preverimo reCAPTCHA odziv tako, da pošljemo zahtevek na Google reCAPTCHA API.
```js
const response = await fetch("https://www.google.com/recaptcha/api/siteverify", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
  },
  body: `secret=<secret>&response=${recaptchaValue}`,
});

const data = await response.json();
```
**Uporaba v čelnem delu (frontend)**

V čelnem delu uporabimo komponento ReCAPTCHA, ki se nastavi z ustreznim ključem (sitekey).
```js
<ReCAPTCHA
  sitekey=<sitekey>
  size="invisible"
  ref={recaptchaRef}
/>
```
Ta postopek zagotavlja, da so vsi registracijski poskusi preverjeni in zaščiteni pred zlorabami.

## Dodajanje sheme za trgovine [(TC-53)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-53)
Namen implementacije sheme za trgovine (Store) je omogočiti shranjevanje in upravljanje podatkov o trgovinah, vključno z njihovo geolokacijo in povezanimi artikli. Shema vključuje ime trgovine, podjetje in geolokacijo ter omogoča povezavo z artikli v trgovini.

Način implementacije vključuje definiranje sheme z uporabo `mongoose`. Geolokacija je opisana s shemo `GeoSchema`, ki vključuje tip in koordinate. Shema trgovine vključuje ime, podjetje (ki mora biti eno izmed določenih vrednosti), in lokacijo. Uporabljeni so virtuali (virtual) za povezavo s shemo artiklov ter indeksiranje geolokacije za učinkovito prostorsko poizvedovanje.
```js
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

const GeoSchema = new Schema({
  type: {
    type: String,
    default: "Point",
  },
  coordinates: {
    type: [Number],
    index: "2dsphere",
  },
});

const storeSchema = new Schema(
  {
    name: String,
    company: {
      type: String,
      enum: ["Mercator", "Tus"], 
      required: true,
    },
    location: GeoSchema,
  },
  {
    toJSON: { virtuals: true },
    toObject: { virtuals: true },
  }
);

storeSchema.virtual("articles", {
  ref: "article",
  localField: "_id",
  foreignField: "store",
  justOne: false,
});

storeSchema.index({ location: "2dsphere" });

module.exports = mongoose.model("store", storeSchema);
```
Kontroler in definicijo poti pa sta podobno implementirani kot vse druge sheme

## Implementacija geoprostorskih poizvedb [(TC-60)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-60)
Namen implementacije funkcije za iskanje bližnjih trgovin (`findNearbyStores`) je omogočiti uporabnikom iskanje trgovin, ki so v bližini določene lokacije znotraj največje razdalje. Ta funkcija uporablja geolokacijske podatke za iskanje trgovin in vrača rezultate v formatu `GeoJSON`.

Način implementacije vključuje uporabo `mongoose` za izvajanje prostorske poizvedbe z uporabo `$near` operatorja, ki omogoča iskanje trgovin blizu določenih koordinat znotraj največje razdalje. Poizvedba vrne trgovine, ki so pretvorjene v `GeoJSON` format za lažjo uporabo na odjemalcu.
```js
findNearbyStores: function (req, res) {
  StoreModel.find(
    {
      location: {
        $near: {
          $geometry: {
            type: "Point",
            coordinates: [req.body.longitude, req.body.latitude],
          },
          $maxDistance: req.body.maxDistance,
        },
      },
    },
    function (err, stores) {
      if (err) {
        res.status(500).json({ error: err.message });
      } else {
        const geoJSON = {
          type: "FeatureCollection",
          features: stores.map((store) => {
            return {
              type: "Feature",
              geometry: store.location,
              properties: {
                _id: store._id,
                name: store.name,
              },
            };
          }),
        };
        res.json(geoJSON);
      }
    }
  );
}
```
Ta funkcija omogoča uporabnikom učinkovito iskanje trgovin v bližini določenih koordinat. 

## Implementacija Funkcij za Upravljanje Uporabnikov (create in login) [(TC-4)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-4)
**Funkcija za Ustvarjanje Uporabnika (create)**

Namen implementacije funkcije `create` je omogočiti registracijo novega uporabnika v aplikaciji, pri čemer se preveri veljavnost reCAPTCHA odgovora. Uporabnik mora posredovati uporabniško ime, geslo, elektronski naslov ter reCAPTCHA odgovor preko telesa zahtevka. Če je reCAPTCHA uspešno preverjena in so vsa obvezna polja pravilno izpolnjena, se ustvari nov uporabnik v bazi podatkov, pri čemer se geslo varno shranjuje s pomočjo `bcrypt` zašifriranja.
```js
create: async function (req, res) {
  const { username, password, email, recaptchaValue } = req.body;

  // Verify the reCAPTCHA response
  const response = await fetch("https://www.google.com/recaptcha/api/siteverify", {
    method: "POST",
    headers: {
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: `secret=6LeEe-4pAAAAAEFO688Co-6Y7kUv97uGhqd-qU8h&response=${recaptchaValue}`,
  });

  const data = await response.json();

  if (data.success) {
    // The reCAPTCHA was completed successfully
    if (username === "" || password === "" || email === "") {
      return res.status(401).json({
        message: "Izpolnite vsa polja",
      });
    }
    if (req.file === undefined) {
      req.file = { filename: "default.jpg" };
    }
    var user = new UserModel({
      username: req.body.username,
      password: req.body.password,
      email: req.body.email,
      path: "/images/" + req.file.filename,
      fridges: [],
    });

    bcrypt.hash(user.password, 10, function (err, hash) {
      if (err) {
        return res.status(500).json({
          message: "Error when hashing password",
          error: err,
        });
      }
      user.password = hash;

      user.save(function (err, user) {
        if (err) {
          return res.status(500).json({
            message: "Error when creating user",
            error: err,
          });
        }
        return res.status(201).json(user);
      });
    });
  } else {
    // The reCAPTCHA was not completed successfully
    return res.status(401).json({
      message: "reCAPTCHA failed",
      error: data["error-codes"],
    });
  }
},
```
**Funkcija za Prijavo Uporabnika (login)**

Namen implementacije funkcije `login` je omogočiti avtentikacijo uporabnika na strežniški strani. Uporabnik posreduje svoje uporabniško ime in geslo preko telesa zahtevka. Funkcija preveri veljavnost podatkov s pomočjo metode `authenticate` modela `UserModel`. Če avtentikacija ni uspešna, se vrne ustrezna napaka, sicer se generira JWT žeton in pošlje uporabniku.
```js
login: function (req, res, next) {
  UserModel.authenticate(req.body.username, req.body.password, function (err, user) {
    if (err || !user) {
      return res.status(401).json({
        message: err ? err.message : "Neveljavno uporabniško ime ali geslo",
      });
    }
    const token = jwt.sign(user.toJSON(), process.env.JWT_SECRET);
    res.cookie("token", token, {
      httpOnly: true,
    });
    res.status(200).json(user);
  });
},
```

## Dodajanje "toJSON: { virtuals: true }, toObject: { virtuals: true }" v sheme [(TC-70)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-70)
Konfiguracija
```js
 {
    toJSON: { virtuals: true },
    toObject: { virtuals: true },
  }
```
 v Mongoose shemi omogoča vključitev virtualnih lastnosti modela v JSON in JavaScript objekte, ki jih vračajo Mongoose poizvedbe. To zagotavlja, da so virtualne lastnosti na voljo in pravilno oblikovane v izhodnih podatkih, kar olajšuje uporabo in manipulacijo s podatki v aplikaciji.

# Spletni vmesnik
## Ustvarjanje react projekta s programskim jezikom typescript [(TC-75)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-75)
**Inicializacija React aplikacije**

Namen inicializacije React aplikacije je vzpostaviti osnovno strukturo, ki bo služila kot temelj za nadaljnji razvoj. Uporabniki bodo imeli izhodiščno točko za gradnjo svojih komponent in funkcionalnosti. S pomočjo orodja `Create React App` smo ustvarili osnovno strukturo aplikacije. V datoteki `index.tsx` smo inicializirali korenski element aplikacije in ga povezali z elementom DOM, ki ima ID `"root"`.
```ts
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";
import reportWebVitals from "./reportWebVitals";

const root = ReactDOM.createRoot(document.getElementById("root") as HTMLElement);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

reportWebVitals();
```
**Implementacija glavne komponente App**

Glavna komponenta `App` predstavlja srce aplikacije, ki vključuje osnovne vizualne elemente in strukturo. Cilj je zagotoviti začetno točko za prikazovanje vsebine in dodajanje novih funkcionalnosti. Komponento `App` smo definirali z uporabo funkcionalne komponente v Reactu. Vključuje glavni element aplikacije z logotipom, opisom in povezavo do uradne strani React.
```ts
import React, { useState } from "react";
import logo from "./logo.svg";
import "./App.scss";

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.tsx</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```
## Implementacija komponente Sidebar [(TC-79)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-79)
Komponenta `Sidebar` prikazuje navigacijske gumbe na stranskem meniju aplikacije, omogoča premikanje med stranmi in vizualno označuje trenutno izbrano stran. Implementirana je kot funkcionalna komponenta v Reactu. Uporabljene so knjižnice `classnames` za dinamično dodajanje CSS razredov, `framer-motion` za animacije, ter `react-router-dom` za navigacijo. Uporabili smo stanje `selectedButton` za shranjevanje položaja izbranega gumba in `useRef` za pridobitev reference na element, ki vsebuje gumbe.
```tsx
function Sidebar() {
  const [selectedButton, setSelectedButton] = useState(150);
  const buttonsRef = useRef<HTMLDivElement>(null);

  const handleClickSidebarButton = (e: React.MouseEvent<HTMLAnchorElement, MouseEvent>) => {
    const rect = e.currentTarget.getBoundingClientRect();
    if (rect && buttonsRef.current) {
      setSelectedButton(rect.top + window.scrollY - buttonsRef.current.getBoundingClientRect().top);
    }
  };

  const buttons = [
    { name: "Domov", icon: "fa-house", path: "/", mustBeLoggedIn: false },
    { name: "Moji recepti", icon: "fa-book", path: "/myRecipes", mustBeLoggedIn: true },
    { name: "Moj hladilnik", icon: "fa-house", path: "/myFridge", mustBeLoggedIn: true },
  ];

  return (
    <div className={classes.container}>
      <div className={classes.buttons} ref={buttonsRef}>
        <motion.div
          className={classes.sidebarLine}
          animate={{ top: selectedButton }}
          transition={{ type: "spring", stiffness: 400, damping: 25 }}
        />
        {buttons.map((button) => (
          <Link
            to={button.path}
            key={button.name}
            className={classNames(classes.button, {
              [classes.selected]: button.path === window.location.pathname,
            })}
            onClick={(e) => handleClickSidebarButton(e)}
          >
            <i className={classNames("fa-solid", button.icon)}></i>
            {button.name}
          </Link>
        ))}
      </div>
    </div>
  );
}

export default Sidebar;
```
Pri kliku na gumb funkcija `handleClickSidebarButton` izračuna položaj gumba in posodobi stanje `selectedButton`, kar premakne animirano črto za označevanje izbrane strani. Vsak gumb v meniju je definiran z imenom, ikono, potjo in pogojem za prijavo uporabnika. Stili za to komponento pa so napisani v datoteki `Sidebar.module.scss`
## Implementacija komponente Home [(TC-80)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-80)

**Home Komponenta**

Komponenta Home služi kot domača stran aplikacije, ki vključuje iskalno vrstico in dve vrtilki (carousela) s priporočenimi recepti.
```tsx
<Carousel slides={SLIDES} options={OPTIONS} />
<Carousel slides={SLIDES} options={OPTIONS} />
```
**Carousel Komponenta**
Komponenta Carousel prikazuje vrtilko z recepti. Omogoča uporabnikom, da listajo med različnimi recepti in prikazuje animacije za premikanje. Uporabili smo knjižnico `embla-carousel-react` za implementacijo vrtilke. Uporabljeni so gumbi za premikanje po vrtilki, ki jih omogoča `usePrevNextButtons` kljuka.
```tsx
const { prevBtnDisabled, nextBtnDisabled, onPrevButtonClick, onNextButtonClick } =
    usePrevNextButtons(emblaApi);
```
Tukaj je tudi uporabljena komponenta Slides, ki pa je zadolžena za prikazovanje posameznega recepta v vrtilki.
```tsx
export type Slide = {
  time: string;
  name: string;
  image: string;
  type: string[];
};
```
```tsx
type PropType = {
  slides: Slide[];
  options?: EmblaOptionsType;
};
```
```tsx
<Slide slide={slide} className={classes.slide} />       
```
**Slide Komponenta**

Komponenta Slide predstavlja posamezen recept v vrtilki. Prikazuje sliko recepta, čas priprave, ime in kategorije.
```tsx
<div className={classNames(classes.container, className)}>
 <div className={classes.imageContainer}>
   <div className={classes.time}>
     <i className="fa-regular fa-clock"></i>
     <p>{time}</p>
   </div>
   <img src={slide.image} alt={slide.name} className={classes.image} />
 </div>
 <div className={classes.description}>
   <p className={classes.name}>{slide.name}</p>
   <div className={classes.typeContainer}>
     {slide.type.map((type, index) => (
       <p className={classes.type} key={index}>
         {type}
       </p>
     ))}
   </div>
 </div>
</div>
```
Te komponente omogočajo enostavno navigacijo in vizualno privlačno prikazovanje receptov, kar izboljša uporabniško izkušnjo aplikacije.

## Dodajanje api za pridobivanje receptov (TanStack Query) [(TC-81)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-81)
**Funkcija `getRecipes`**
```ts
import axios from "axios";

export const getRecipes = async () => {
  try {
    const response = await axios.get(`http://${process.env.REACT_APP_URL}:3001/recipes`);
    console.log(response.data);
    return response.data || [];
  } catch (error) {
    console.log(error);
    throw error; // Omogoča nadaljnjo obdelavo napake v klicu, kjer je funkcija uporabljena
  }
};
```
Funkcija `getRecipes` je namenjena asinhronemu pridobivanju podatkov o receptih iz strežnika, pri čemer se uporablja `Axios` za omrežne klice. Za obravnavo asinhronih operacij uporablja async in await, kar zagotavlja enostavno in pregledno kodo. Uspešen klic vrne podatke o receptih (`response.data`), v primeru napake pa jo izpiše v konzoli in jo vrže naprej za nadaljnjo obdelavo.

**Knjižnica TanStack Query**
```ts
import { useQuery } from "@tanstack/react-query";
import { QueryKeys } from "../../constants/queryKeys";
import { getRecipes } from ".";

export const useRecipes = () => {
  return useQuery({
    queryKey: [QueryKeys.RECIPES], // Ključ poizvedbe za identifikacijo podatkov v React Query
    queryFn: getRecipes, // Funkcija, ki jo React Query uporablja za pridobivanje podatkov
  });
};
```
useRecipes je prilagojena kljuka (hook), ki uporablja knjižnico TanStack Query za upravljanje stanja podatkov o receptih v React komponentah. Uporablja useQuery kljuko, ki sprejema konfiguracijo s ključem poizvedbe (`queryKey`) in funkcijo poizvedbe (`queryFn`). Funkcija `getRecipes` je že opisana funkcija za pridobivanje podatkov o receptih, ki jo `Axios` uporablja za mrežne zahteve.

TanStack Query ponuja številne napredne funkcionalnosti, ki olajšajo upravljanje stanja podatkov v React aplikacijah:

* Avtomatsko predpomnjenje: TanStack Query samodejno shranjuje rezultate poizvedb v lokalnem pomnilniku, kar izboljša hitrost odziva in zmanjša obremenitev strežnika.
* Samodejno osveževanje: Možnost nastavitve samodejnega osveževanja podatkov na določenih intervalih ali ob določenih pogojih, kar zagotavlja ažurnost podatkov.
* Optimizacija zmogljivosti: Z uporabo inteligentnega predpomnjenja in ponovne uporabe podatkov TanStack Query izboljšuje uporabniško izkušnjo s hitrejšim nalaganjem in manjšim zamikom med navigacijo.

Z uporabo TanStack Query lahko zelo učinkovito upravljate s kompleksnimi stanji podatkov v React aplikacijah, pri čemer zagotavljate robustnost, skalabilnost in boljšo uporabniško izkušnjo. To je še posebej koristno pri razvoju aplikacij, kjer je potrebno veliko interakcij z zunanjimi viri podatkov.

## Implementacija funkcije za iskanje recepte [(TC-82)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-82)
**Funkcija search na strežniški strani**

Funkcija `search` na zaledni strani je namenjena iskanju receptov glede na podan niz `name`. Uporablja agregacijsko poizvedbo v MongoDB, ki izvaja iskanje po avtomatskem dopolnjevanju besed (`autocomplete`) na polju `name`.
Ko je vprašanje za iskanje definirano (`req.query.name` ni prazen), funkcija uporablja `$search` agregacijski korak za izvedbo iskanja. Rezultati so omejeni na prvih 5 zadetkov in so nato projicirani (s korakom `$project`) za vrnitev le imena (`name`) in slike (`image`) receptov. V primeru uspeha se vrnejo rezultati preko `res.json(response)`, sicer se vrne prazen seznam.
```js
search: async function (req, res) {
  if (req.query.name !== "") {
    try {
      const name = req.query.name;
      console.log(name);

      const agg = [
        {
          $search: {
            index: "recipes",
            autocomplete: {
              query: name,
              path: "name",
              fuzzy: {
                maxEdits: 2,
              },
            },
          },
        },
        {
          $limit: 5,
        },
        {
          $project: {
            _id: 0,
            name: 1,
            image: 1,
          },
        },
      ];

      const response = await RecipeModel.aggregate(agg);
      console.log(response);
      return res.json(response);
    } catch (error) {
      console.log(error);
      return res.json([]);
    }
  } else {
    return res.json([]);
  }
},
```

**Komponenta InputField v React aplikaciji**

Komponenta `InputField` omogoča iskanje receptov v aplikaciji in prikaz rezultatov v realnem času, ko uporabnik vnaša iskalni niz. Funkcija `handleSearch` uporablja `debounce` za optimizacijo iskalnega klica, tako da se izvede le po določenem časovnem zamiku.
```tsx
const handleSearch = async (value: SetStateAction<string>) => {
 setValue(value);
 const data = await queryClient.fetchQuery({
   queryKey: [QueryKeys.SEARCH_RECIPES],
   queryFn: () => getSearchRecipes(ref.current?.value || ""),
 });
 setRecipes(data);
};
```
```tsx
const debouncedSetValue = debounce((search) => handleSearch(search), 400);
```
 Rezultati iskanja se prikazujejo dinamično s pomočjo `AnimatePresence` in `motion` komponente za animirano prikazovanje in skrivanje rezultatov.
```tsx
<AnimatePresence>
  {recipes.length !== 0 ? (
    <motion.div
      ref={searchResultContainerRef}
      className={classes.searchResultContainer}
      initial={{ opacity: 0 }}
      animate={{ opacity: 1, height: recipes.length !== 0 ? searchResultHeight : 0 }}
      exit={{ opacity: 0 }}
      transition={{
        duration: 0.4,
        opacity: {
          duration: 0.2,
        },
      }}
    >
      {recipes.map((recipe: SearchRecipe, index: number) => (
        <motion.div
          key={recipe.name}
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          layout
        >
          <SearchResult name={recipe.name} image={recipe.image} />
        </motion.div>
      ))}
    </motion.div>
  ) : null}
</AnimatePresence>
```
Ta pristop omogoča izboljšano uporabniško izkušnjo pri iskanju, saj se rezultati prikazujejo hitro in dinamično, medtem ko se optimizira tudi obremenitev strežnika s pomočjo optimiziranih poizvedb in asinhronih klicev.

## Implementacija Recipes komponente [(TC-92)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-92)
Komponenta Recipes prikazuje vse recepte. S pritiskom na gumb "Moji recepti" se prikažejo recepti, ki jih je objavil privaljeni uporabnik. Tudi tukaj je za animacijo gumbob bila uporabljena knjižnica Framer Motion.
```tsx
<motion.button
  whileHover={{ scale: 1.06 }}
  key={index}
  onClick={() => setSelectedButton(index)}
  whileTap={{ scale: 0.9 }}
  className={classNames(classes.buttons, {
    [classes.selected]: index === selectedButton,
  })}
>
  {button.name}
</motion.button>
```
Posamezni recept pa je prikazan s komponento `AllRecipes`.
```tsx
<AllRecipes recipes={selectedButton === 0 ? recipes : recipes} />
```
**Komponenta AllRecipes**

Komponenta AllRecipes prikaže vse recepte s funkcijo `map` nad poljem `recipes`. Za prikaz posameznega recepta pa je uporabljena komponenta Slide, ki je bila že prej obrazložena.
```tsx
  {recipes?.map((recipe: SlideProp, index: number) => (
    <div className={classes.embla__slide} key={index}>
      <div className={classes.embla__slide__number}>
        <Slide slide={recipe} className={classes.slide} />
      </div>
    </div>
  ))}
```
## Implementacija komponente za hladilnike [(TC-100)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-100)
**Komponenta AllFridges**

Komponenta `AllFridges` prikazuje vse hladilnike. Podobno kot Home komponenta uporablja ta tudi vrtilko (carousel) od knjižnice `embla-carousel-react`. Komponenta CarouselFridges je implementirana podobno kot Carousel, ki je uporabljena v komponenti Home.
```jsx
<div className={classes.container}>
  {fridges ? (
    <CarouselFridges fridges={fridges} options={OPTIONS} title="Vsi hladilniki" subtitle="" />
  ) : (
    "Loading..."
  )}
</div>
```
**Komponenta AddFridge**

Komponenta `AddFridge` pa je uporabljena za dodajanje novih hladilnikov. Uporablja se funkcija `useAddFridgeMutation` za dodajanje hladilnikov.
```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import axios from "axios";

export const useAddFridgeMutation = ({ setToggleAddFridgeModal, setError }) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: addFridge,
    onSuccess: (data) => {
      queryClient.setQueryData([QueryKeys.FRIDGES], (old: any) => [...old, data]);
      setToggleAddFridgeModal(false);
    },
    onError: (e) => {
      console.log(e);
      setError(e.message);
    },
  });
};
```
Funkcija `useAddFridgeMutation` je prilagojena TanStack Query kljuka za upravljanje mutacij (dodajanje novih podatkov) v aplikaciji. Namenjena je dodajanju novega hladilnika. Uporablja se `useMutation` iz TanStack Query za definiranje mutacije. `mutationFn` je funkcija, ki se izvaja ob mutaciji, v tem primeru `addFridge`. Ko je mutacija uspešna, se nov hladilnik doda v predpomnilnik (cache) podatkov z uporabo `queryClient.setQueryData`, kar omogoča takojšnjo posodobitev uporabniškega vmesnika. V primeru napake se napaka zabeleži in prikaže z uporabo `setError`.

**Funkcija addFridge**
```tsx
export const addFridge = async ({ name, file }) => {
  console.log(name, file);
  try {
    const formData = new FormData();
    formData.append("name", name);
    formData.append("image", file);

    const response = await axios.postForm(
      `http://${process.env.REACT_APP_URL}:3001/fridges`,
      formData,
      {
        withCredentials: true,
      }
    );
    return response.data;
  } catch (error) {
    throw new Error(error.response.data.message);
  }
};
```
Funkcija `addFridge` je zasnovana za pošiljanje podatkov o novem hladilniku na strežnik z uporabo `axios`.
Ustvari se FormData objekt za pošiljanje podatkov v obliki večdelnega obrazca (multipart/form-data), kar je potrebno za pošiljanje datotek (slik).
Pošlje POST zahtevo na strežnik z uporabo `axios.postForm`, kar omogoča prenos datoteke skupaj z drugimi podatki.

## Implementacija komponente Recipe [(TC-104)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-104)
Komponenta `Recipe` prikazuje podrobnosti o posameznem receptu. Glavne funkcionalnosti vključujejo nalaganje podatkov o receptu, prikaz informacij in omogočanje animacij ob prehodu na drugo stran. Komponenta uporablja `useParams` za pridobivanje ID-ja recepta iz URL-ja
```tsx
const { id } = useParams();
```
 in `useNavigate` za navigacijo med stranmi. 
```tsx
const navigate = useNavigate();
```
Vizualno komponenta razdeli vsebino na več delov. Glavni kontejner vsebuje podkontejner za sliko in osnovne informacije, kot so ime, opis, ocena in čas priprave recepta. Pod glavnim delom komponenta prikaže navodila za pripravo, sestavine in kuhinjske pripomočke. Navodila so prikazana v obliki seznama korakov, kjer vsak korak vsebuje naslov in opis. Oznake recepta so prikazane z animacijami ob premiku miške, ki jih omogoča `motion.div` iz knjižnice `framer-motion`. Komponenta prav tako prikaže seznam sestavin in kuhinjskih pripomočkov.
```tsx
<motion.div
  className={classes.tag}
  whileHover={{ scale: 1.06 }}
  key={index}
  whileTap={{ scale: 0.9 }}
>
  {tag}
</motion.div>
```
## Implementacija komponente TagsRecipes [(TC-112)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-112)
Komponenta `TagsRecipes` prikazuje recepte, filtrirane po določeni oznaki. Sprejema paramater `tag` in uporablja kljuko `useRecipesTags` za pridobitev receptov, ki ustrezajo tej oznaki. Glavni kontejner vsebuje recepte, ki se prikažejo z uporabo komponente Slide.
```tsx
{recipes?.map((recipe, i) => (
  <motion.div key={i} className={classes.embla__slide} variants={variants}>
    <div className={classes.embla__slide__number}>
      <Slide slide={recipe} className={classes.slide} />
    </div>
  </motion.div>
))}
```
Implementacija je zelo podobna komponenti AllRecipes, le da tukaj filtriramo recepte glede na izbrano oznako

**Funkciji za pridobivanje receptov z določeno oznako**

Funkcija `getRecipesTags` omogoča asinhrono pridobivanje receptov s specifično oznako iz podatkovne baze. Uporablja `axios` za pošiljanje HTTP GET zahteve na strežnik, kjer se kot parameter pošlje vrednost oznake. Če je zahteva uspešna, vrne podatke o receptih. V primeru napake se napaka izpiše v konzolo.
```tsx
export const getRecipesTags = async (tag?: string) => {
  try {
    const response = await axios.get<RecipeSlide[]>(
      `http://${process.env.REACT_APP_URL}:3001/recipes/tag/${tag}`
    );
    console.log(response.data);
    return response.data || [];
  } catch (error) {
    console.log(error);
  }
};
```
Kljuka `useRecipesTags` omogoča uporabo pridobljenih podatkov v React komponentah s pomočjo knjižnice TanStack Query. Sprejema parameter `tag` in uporablja funkcijo `getRecipesTags` za pridobivanje receptov. `queryKey` zagotavlja, da TanStack Query pravilno predpomni podatke, `enabled: !!tag` pa zagotavlja, da se poizvedba izvede le, če je `tag` podan.
```tsx
export const useRecipesTags = (tag?: string) => {
  return useQuery({
    queryKey: [QueryKeys.RECIPES_TAG],
    queryFn: () => getRecipesTags(tag),
    enabled: !!tag,
  });
};
```
Skupaj omogočata dinamično pridobivanje in upravljanje podatkov o receptih, filtriranih po specifični oznaki, v React aplikaciji.

## Implementacija komponente AddRecipes za dodajanje receptov [(TC-189)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-189)
Komponenta `AddRecipe` omogoča uporabnikom ustvarjanje novega recepta preko uporabniškega vmesnika. Uporabniki lahko vnesejo podatke o receptu, kot so ime, opis, slika, čas priprave, porcije, sestavine, pripomočki, postopek in oznake. Cilj je ustvariti enostavno in intuitivno možnost za dodajanje receptov v aplikacijo.

Komponenta uporablja knjižnice, kot so Framer Motion za animacije, TanStack Query za upravljanje podatkov o receptih in Classnames za dinamično dodeljevanje razredov elementom.

**Stanje in sklici (Refs)**

Komponenta uporablja `useState` kljuke za sledenje stanju slike, časa, korakov, sestavin, pripomočkov in oznak. Poleg tega `useRef` kljuke pridobijo vrednosti vnosa za ime recepta, porcijo in opis.
```tsx
const [imageUploaded, setImageUploaded] = useState(false);
const [image, setImage] = useState<string>("");
const [file, setFile] = useState("");
const nameRef = useRef<HTMLInputElement>(null);
const [timeWindow, setTimeWindow] = useState(false);
const [hourState, setHour] = useState("00");
const [minuteState, setMinute] = useState("00");
const [selectedTags, setSelectedTags] = useState<string[]>([]);
const portionRef = useRef<HTMLInputElement>(null);
const descriptionRef = useRef<HTMLTextAreaElement>(null);
```
**Ravnanje z dogodki**

Funkcija `onImageChange` obravnava nalaganje slike in nastavi stanje slike ter datoteke. Funkcije `handleInputChange`, `handleIngredientChange` in `handleToolChange` obravnavajo spremembe vnosnih polj za korake, sestavine in pripomočke. Funkcija `handleTagClick` obravnava dodajanje in odstranjevanje oznak iz seznama izbranih oznak.
```tsx
const onImageChange = (event) => {
  if (event.target.files && event.target.files[0]) {
    setImage(URL.createObjectURL(event.target.files[0]));
    setFile(event.target.files[0]);
  }
  setImageUploaded(true);
};

const handleInputChange = (index, field) => (event) => {
  let newInstructions = [...instructions];
  if (field === "title") {
    newInstructions[index][0] = event.target.value;
  } else if (field === "description") {
    newInstructions[index][1] = event.target.value;
  }
  setInstructions(newInstructions);
};

const handleTagClick = (tag: string) => {
  setSelectedTags((prevTags) => {
    const tagExists = prevTags.includes(tag);
    return tagExists ? prevTags.filter((t) => t !== tag) : [...prevTags, tag];
  });
};
```
**Obrazec in oddaja**

Funkcija `onsubmit` prepreči privzeto vedenje obrazca, pripravi časovni niz, zbere vse podatke in pokliče funkcijo `addRecipe`, ki pošlje podatke na strežnik za dodajanje novega recepta.
```tsx
const convertTime = (hourState: string, minuteState: string) => {
  let result = "";
  if (hourState !== "00") {
    result += `${parseInt(hourState)} h `;
  }
  if (minuteState !== "00") {
    result += `${parseInt(minuteState)} min`;
  }
  return result.trim();
};

const onsubmit = (e) => {
  e.preventDefault();
  let time = convertTime(hourState, minuteState);
  addRecipe({
    name: nameRef.current?.value,
    image: file,
    estimatedTime: time,
    portion: portionRef.current?.value,
    tools: tools,
    ingredients: ingredients,
    instructions: instructions,
    description: descriptionRef.current?.value,
    tags: selectedTags,
  });
};
```
**Animacije**

Komponenta uporablja `AnimatePresence` in `motion` za animacijo elementov, kot so nalaganje slike, dodajanje korakov, sestavin in pripomočkov. Elementi se prikažejo, izginejo ali animirajo glede na uporabniško interakcijo.
```tsx
<AnimatePresence>
  {imageUploaded && (
    <motion.div
      className={classes.removePhoto}
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      whileTap={{ scale: 0.9 }}
      whileHover={{ scale: 1.1 }}
      onClick={() => {
        setImageUploaded(false);
        setImage("");
        setFile("");
      }}
    >
      <i className="fa-solid fa-xmark"></i>
    </motion.div>
  )}
</AnimatePresence>
```
**Dinamično ustvarjanje elementov**

Uporabnik lahko dodaja nova navodila, sestavine in pripomočke, ki so dinamično prikazani in obravnavani v stanju `instructions`, `ingredients` in `tools`.
```tsx
const [instructions, setInstructions] = useState<[string, string][]>([["", ""]]);

const [ingredients, setIngredients] = useState([""]);

const [tools, setTools] = useState([""]);

const addInstruction = () => setInstructions([...instructions, ["", ""]]);

const addIngredient = () => setIngredients([...ingredients, ""]);

const addTool = () => setTools([...tools, ""]);
```
**Način uporabe**

* Nalaganje slike: Klik na gumb za nalaganje slike odpre datotečni izbirnik. Ko uporabnik izbere sliko, se ta prikaže v obrazcu.
* Vnos podatkov: Uporabnik vnese ime, opis, čas priprave, porcijo, sestavine, pripomočke in navodila za recept. Vsako polje ima svoj ustrezni vnosni element.
* Dodajanje korakov, sestavin in pripomočkov: Klik na gumb za dodajanje omogoča uporabniku, da doda nove vnose za korake, sestavine ali pripomočke.
* Izbira oznak: Uporabnik lahko izbere oznake s seznama, ki se prikaže ob kliku na gumb za oznake.
* Oddaja obrazca: Uporabnik klikne gumb za oddajo, kar pošlje vse zbrane podatke na strežnik za ustvarjanje novega recepta.

Komponenta AddRecipe omogoča uporabnikom enostavno in intuitivno dodajanje novih receptov v aplikacijo, hkrati pa zagotavlja vizualno privlačno in interaktivno uporabniško izkušnjo.

## Implementacija zemljevida [(TC-135)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-135)
Komponenta `Map` omogoča prikaz zemljevida z označenimi lokacijami trgovin. Namenjena je prikazovanju uporabnikom, kje so različne trgovine, ter omogoča interaktivno iskanje. Komponenta uporablja `react-leaflet` za prikaz zemljevida in `leaflet` za ustvarjanje ikon in določanje meja. Knjižnica `react-leaflet-cluster` se uporablja za združevanje markerjev. Podatki o trgovinah se pridobijo z uporabo `useStores` kljuke, ki vrača stanje podatkov, vključno z informacijami o trgovinah, statusom nalaganja in morebitnimi napakami.
```tsx
const { data: stores, isFetching, isError } = useStores();
```
**Prikaz zemljevida**

Komponenta `MapContainer` iz react-leaflet omogoča ustvarjanje in prikaz zemljevida. `TileLayer` se uporablja za prikaz slojev zemljevida.
```tsx
<MapContainer
  center={[46.55458, 15.64388]}
  zoom={13}
  scrollWheelZoom={true}
  className={classes.mapContainer}
>
  <TileLayer
    url={`https://tile.jawg.io/jawg-streets/{z}/{x}/{y}{r}.png?access-token={accessToken}`}
    accessToken={accessTokenMap}
/>
</MapContainer>
```
**Uporaba ikon in označevalcev (markerjev)**

Ustvari se prilagojena ikona za označevanje lokacij trgovin z uporabo `Icon` iz `leaflet`. Nato se za vsako trgovino ustvari `Marker`, ki uporablja prilagojeno ikono in vsebuje `Popup` z imenom trgovine.
```tsx
const customIcon = new Icon({
  iconUrl: require("./maps-and-flags.png"),
  iconSize: [40, 40],
});

{stores?.map((store, i) => (
  <Marker
    key={i}
    position={[store.location.coordinates[1], store.location.coordinates[0]]}
    icon={customIcon}
  >
    <Popup>{store.name}</Popup>
  </Marker>
))}
```
Komponenta `MarkerClusterGroup` iz `react-leaflet-cluster` omogoča združevanje markerjev, kar izboljša preglednost zemljevida pri večjem številu markerjev.
```tsx
<MarkerClusterGroup showCoverageOnHover={false}>
  {stores?.map((store, i) => (
    <Marker
      key={i}
      position={[store.location.coordinates[1], store.location.coordinates[0]]}
      icon={customIcon}
    >
      <Popup>{store.name}</Popup>
    </Marker>
  ))}
</MarkerClusterGroup>
```
**Sprememba pogleda na podlagi trgovin**

Komponenta `ChangeView` uporablja `useMap` kljuko za dostop do zemljevida in `useEffect` za samodejno nastavitev pogleda zemljevida tako, da prikazuje vse trgovine.
```tsx
function ChangeView({ stores }) {
  const map = useMap();

  useEffect(() => {
    if (stores && stores.length > 0) {
      const bounds = new LatLngBounds(
        stores.map((store) => [store.location.coordinates[1], store.location.coordinates[0]])
      );
      map.fitBounds(bounds);
    }
  }, [stores, map]);

  return null;
}
```
Komponenta `Map` omogoča uporabnikom enostavno in interaktivno iskanje trgovin, prikazovanje informacij o trgovinah in prilagajanje pogleda zemljevida glede na lokacije trgovin.

## Implementacija prijave in registracije [(TC-139)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-139)
Komponenti `Login` in `Register` omogočata uporabnikom prijavo in registracijo na spletni strani. Komponenta `Login` omogoča uporabnikom, da se prijavijo v svoj račun, medtem ko komponenta `Register` omogoča ustvarjanje novega uporabniškega računa.

**Komponenta Login**

Komponenta uporablja `framer-motion` za animacije in `useLoginMutation` kljuko za prijavo uporabnika. Komponenta prejme dva parametra, `setToggleLoginModule` in `setToggleRegisterModule`, za upravljanje vidljivosti modulov prijave in registracije. Uporablja se `useRef` za dostop do vrednosti vnosnih polj in `useState` za upravljanje stanja napak.
```tsx
interface LoginProps {
  setToggleLoginModule: (toggle: boolean) => void;
  setToggleRegisterModule: (toggle: boolean) => void;
}

const userRef = useRef<HTMLInputElement>(null);
const passwordRef = useRef<HTMLInputElement>(null);
const [error, setError] = useState("");
```
`useLoginMutation` kljuka se uporablja za prijavo uporabnika z vrednostmi iz vnosnih polj.
```tsx
const { mutate: loginUser, isError, isPending } = useLoginMutation({
  userRef,
  passwordRef,
  setError,
  setToggleLoginModule,
});
```
Funkcija `loginForm` upravlja oddajo obrazca in klic funkcije `loginUser` z ustreznimi podatki.
```tsx
const loginForm = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  loginUser({ username: userRef.current?.value, password: passwordRef.current?.value });
};
```
**Komponenta Register**

Komponenta uporablja `framer-motion` za animacije in `useAddUserMutation` kljuko za registracijo uporabnika in `ReCAPTCHA` za preverjanje uporabnikov.
Komponenta prejme parameter `setToggleRegisterModule` za upravljanje vidljivosti modula registracije. Uporablja `useRef` za dostop do vrednosti vnosnih polj in useState za upravljanje stanja napak, naloženih slik in datotek.
```tsx
interface RegisterProps {
  setToggleRegisterModule: (toggle: boolean) => void;
}
const userRef = useRef<HTMLInputElement>(null);
const passwordRef = useRef<HTMLInputElement>(null);
const mailRef = useRef<HTMLInputElement>(null);
const [error, setError] = useState("");
const [imageUploaded, setImageUploaded] = useState(false);
const [image, setImage] = useState<string>("");
const [file, setFile] = useState("");
const recaptchaRef = useRef<ReCAPTCHA | null>();
```
`useAddUserMutation` kljuka se uporablja za registracijo uporabnika z vrednostmi iz vnosnih polj.
```tsx
const { mutate: registerUser, isError } = useAddUserMutation({
  userRef,
  passwordRef,
  mailRef,
  setFile,
  setError,
  setToggleRegisterModule,
});
```
Funkcija `onImageChange` upravlja nalaganje slike in posodobitev stanja.
```tsx
const onImageChange = (event) => {
  if (event.target.files && event.target.files[0]) {
    setImage(URL.createObjectURL(event.target.files[0]));
    setFile(event.target.files[0]);
  }
  setImageUploaded(true);
};
```
Funkcija `loginForm` upravlja oddajo obrazca in klic funkcije `registerUser` z ustreznimi podatki, vključno z vrednostjo `reCAPTCHA`.
```tsx
const loginForm = async (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  const recaptchaValue = await recaptchaRef.current?.executeAsync();
  registerUser({
    username: userRef.current?.value,
    password: passwordRef.current?.value,
    email: mailRef.current?.value,
    file: file,
    recaptchaValue: recaptchaValue,
  });
};
```

## Implementacija dodajanje komentarjev in ocenjevanje receptov [(TC-148)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-148)
Vnosni obrazec za komentarje
V aplikaciji je implementiran obrazec, ki omogoča uporabnikom, da vnašajo komentarje k določenemu vsebinskemu elementu, kot je recept. Obrazec je oblikovan za intuitiven vnos besedila in enostavno objavo komentarja. 

Uporabljeni so razredi CSS `(className={classes.commentInput})`, ki zagotavljajo skladen videz in postavitev elementov na strani. Vsak komentar je povezan s sliko profila avtorja komentarja. Če uporabnik nima slike profila, se uporabi privzeta ikona. Uporabnikom je na voljo večvrstično besedilno polje `textarea`, ki omogoča udoben vnos daljših sporočil. Klik na gumb "Objavi" sproži oddajo komentarja. Gumb je oblikovan z animacijami `motion.button`, ki izboljšajo uporabniško izkušnjo med interakcijo.
```tsx
<form className={classes.commentInput} onSubmit={onSubmitComment}>
  <div className={classes.profileTextArea}>
    <div className={classes.commentProfile}>
      <img
        src={`http://localhost:3001` + user?.path}
        alt="profile"
        className={classes.commentProfile}
      />
    </div>
    <textarea ref={commentRef} placeholder="Dodaj komentar..." rows={5}></textarea>
  </div>
  <motion.button
    whileHover={{ scale: 1.08 }}
    whileTap={{ scale: 0.9 }}
    type="submit"
    className={classes.commentButton}
  >
    Objavi
    <i className="fa-solid fa-paper-plane"></i>
  </motion.button>
</form>
<Comments comments={recipe.comments} />
```
Komponenta `Comments` skrbi za prikaz že obstoječih komentarjev, ki so jih uporabniki dodali. Ta del aplikacije je ključen za pregled prejšnjih povratnih informacij in interakcij drugih uporabnikov Komentarji so prikazani v strukturi seznama, kjer vsak komentar vsebuje profilno sliko avtorja, čas objave, uporabniško ime in vsebino komentarja. Novi komentarji se pojavijo z animacijo, ki izboljšuje vizualno privlačnost uporabniške izkušnje. Ob dodajanju novega komentarja se stran samodejno pomakne navzdol, da je novi komentar takoj viden uporabnikom.
```tsx
interface CommentsProps {
  comments: Comment[];
}

function Comments({ comments }: CommentsProps) {
  const endOfCommentsRef = useRef<HTMLDivElement | null>(null);

  const [prevCommentsLength, setPrevCommentsLength] = useState(comments.length);

  useEffect(() => {
    if (comments.length > prevCommentsLength) {
      endOfCommentsRef.current?.scrollIntoView({ behavior: "smooth" });
    }
    setPrevCommentsLength(comments.length);
  }, [comments]);

  return (
    <div className={classes.container}>
      {comments.map((comment, index) => (
        <AnimatePresence key={index}>
          <motion.div
            className={classes.comment}
            initial={comments.length !== 1 ? { opacity: 0, y: -20 } : { opacity: 1 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0 }}
          >
            <img
              src={`http://localhost:3001` + comment.postedBy?.path}
              alt="profile"
              className={classes.commentProfile}
            />
            <div className={classes.mainContent}>
              <div className={classes.usernameAndTime}>
                <div className={classes.username}>{comment.postedBy.username}</div>
                <div className={classes.time}>
                  {formatDistanceToNow(new Date(comment.date), { addSuffix: true, locale: sl })}
                </div>
              </div>
              <div className={classes.text}>{comment.text}</div>
            </div>
          </motion.div>
        </AnimatePresence>
      ))}
      <div ref={endOfCommentsRef} />
    </div>
  );
}

export default Comments;
```
## Implementacija nakupovalnega seznama s komponento RightSidebar [(TC-166)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-166)
**RightSidebar komponenta**
RightSidebar komponenta predstavlja glavni vmesnik za upravljanje nakupovalnega seznama. Omogoča dodajanje, brisanje in spreminjanje artiklov ter prikazuje skupno ceno nakupa.

Komponenta uporablja več stanj (`articles, article, showArticle, showArticles, sum`) za upravljanje s podatki v nakupovalnem seznamu.
```tsx
const [articles, setArticles] = useState(ARTICLES);
const [article, setArticle] = useState({
  name: "",
  price: 0,
  path: "",
  store: "",
});
const [showArticle, setShowArticle] = useState(false);
const [showArticles, setShowArticles] = useState(true);
const [sum, setSum] = useState(articles.reduce((acc, curr) => acc + curr.price, 0));
```
Prejema tudi funkcije za upravljanje s stanji (`setShoppingCartSidebar, setShowMap`). Vključuje funkcije za dodajanje (setArticles), brisanje (handleDelete) in posodabljanje artiklov v seznamu. Spremembe se izvajajo na podlagi uporabnikovih interakcij z vmesnikom.
```tsx
const handleDelete = (index: number) => {
  const newArticles = articles.filter((_, i) => i !== index);
  console.log(newArticles);
  setArticles(newArticles);
};
```
Prikazuje sezname artiklov ter omogoča navigacijo med posameznimi artikli s pomočjo komponente `ArticleLine` in `Article`, ki sta vgrajeni znotraj `RightSidebar` komponente.

Vmesnik uporablja knjižnico Framer Motion za animacijo prehodov elementov (`AnimatePresence`), kar omogoča gladke prehode med prikazovanjem in skrivanjem posameznih komponent (`ArticleLine`, `Article`).

RightSidebar komponenta se uporablja kot glavni vmesnik za upravljanje in prikaz nakupovalnega seznama. Uporabnik lahko dodaja, briše, spreminja količino ter pregleduje posamezne artikle, pri čemer so vključene animacije za boljšo uporabniško izkušnjo.

**Article komponenta**

Article komponenta omogoča podrobnejši ogled posameznega artikla iz nakupovalnega seznama. Uporabnik lahko prek interaktivnih elementov prilagaja iskalne parametre za iskanje trgovin, ki prodajajo določen artikel, in si ogleda podrobnosti o lokaciji trgovin.

Komponenta prejema podatke o artiklu in funkcije za upravljanje stanja (`setShowArticle`, `setShowArticles`, `setShowMap`).

Uporablja `useRef` kljuko za referenco na HTML elemente (`maxDistanceRef`, `unitRef`) za spreminjanje iskalnih parametrov (npr. razdalja in enota). Omogoča pretvorbo med kilometri in metri glede na uporabnikovo izbiro.
```tsx
const handleUnitClick = (e) => {
  if (unitRef.current?.innerHTML && maxDistanceRef.current?.value) {
    let number = parseFloat(maxDistanceRef.current?.value);
    if (unitRef.current.innerHTML === "km") {
      unitRef.current.innerHTML = "m";
      maxDistanceRef.current.value = (number * 1000).toString();
    } else {
      maxDistanceRef.current.value = (number / 1000).toString();
      unitRef.current.innerHTML = "km";
    }
  }
};
```

Ob kliku na gumb "Poišči" izvede validacijo vnesenih podatkov (npr. razdalje) in pošlje zahtevo za iskanje trgovin s pomočjo `useQueryClient`.
```tsx
const onSubmit = async (e: { preventDefault: () => void }) => {
  e.preventDefault();
  if (!maxDistanceRef.current?.value) {
    setError("Vnesite razdaljo iskanja");
    return;
  }
  try {
    const data = await queryClient.fetchQuery({
      queryKey: [QueryKeys.STORES],
      queryFn: () =>
        getSearchStores({
          searchTerm: article.store,
          unit: unitRef.current?.innerHTML,
          maxDistance: parseFloat(maxDistanceRef.current?.value || "50"),
          latitude: 46.55458, // Replace with the actual latitude value
          longitude: 15.64388, // Replace with the actual longitude value
        }),
    });
    if (data) {
      setError("");
      setShowMap(true);
    }
  } catch (error) {
    console.log(error);
  }
  console.log(article.name);
};
```
Komponento Article integriramo znotraj nakupovalnega seznama (`RightSidebar`), ko uporabnik klikne na posamezen artikel. Omogoča mu podrobnejši pregled artikla, prilagajanje iskalnih parametrov za iskanje trgovin ter prikaz lokacij teh trgovin na zemljevidu.

**Komponenta ArticleLine**

`ArticleLine` komponenta je namenjena prikazu posameznega artikla v nakupovalnem seznamu. Omogoča uporabniku pregled informacij o artiklu, kot so ime, cena, trgovina ter omogoča tudi interakcijo z artiklom, kot so brisanje, spreminjanje količine itd.

Uporablja lokalno stanje `isHovered`, ki se uporablja za prikaz/izginjanje gumbov za brisanje ob lebdenju z miško nad artiklom.
```tsx
<AnimatePresence>
  {isHovered ? (
    <motion.div
      className={classes.removePhoto}
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      whileTap={{ scale: 0.9 }}
      whileHover={{ scale: 1.1 }}
      /* transition={{ duration: 1 }} */
      onClick={(e) => {
        e.stopPropagation();
        handleDelete(index);
        setSum(+(sum - article.price * article.quantity).toFixed(2));
      }}
    >
      <i className="fa-solid fa-xmark"></i>
    </motion.div>
  ) : null}
</AnimatePresence>
```
Ime artikla, če je predolgo, se skrajša s pomočjo logike v JSX.
```tsx
article.name.length > 15 ? article.name.substring(0, 8) + "..." : article.name
```
Omogoča spreminjanje količine artikla z ikonama plus in minus, pri čemer se posodobi tudi skupna cena (`sum`).
```tsx
<motion.i
  className="fa-solid fa-circle-minus"
  whileTap={{ scale: 0.9 }}
  whileHover={{ scale: 1.1 }}
  onClick={() => {
    if (article.quantity > 1) {
      article.quantity--;
      console.log(sum);
      console.log(article.price);
      setSum(+(sum - article.price).toFixed(2));
    }
  }}
/>
<div className={classes.quantity}>{article.quantity}</div>
<motion.i
  className="fa-solid fa-circle-plus"
  whileTap={{ scale: 0.9 }}
  whileHover={{ scale: 1.05 }}
  onClick={() => {
    article.quantity++;
    setSum(+(sum + article.price).toFixed(2));
  }}
/>
```
Ob kliku na ikono za brisanje, se sproži funkcija `handleDelete`, ki odstrani artikel iz seznama `articles` ter posodobi skupno ceno (`sum`).
```tsx
const handleDelete = (index: number) => {
  const deletedArticle = articles?.[index];
  removeArticle(deletedArticle as any);
};
```
Komponento `ArticleLine` uporabljamo znotraj seznama artiklov v komponenti `RightSidebar`. Vsak posamezni artikel se prikazuje kot samostojna kartica s sliko, osnovnimi informacijami in interaktivnimi elementi za upravljanje. Uporabnik lahko interaktivno manipulira s količino članka ter ga odstrani iz seznama.

## Implementacija dodajanja lastnih sestavin [(TC-190)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-190)
**Komponenta FridgeModal**

`FridgeModal` komponenta služi kot modalno okno za prikaz podrobnosti hladilnika, vključno s seznamom sestavin v hladilniku ter možnostjo dodajanja in odstranjevanja sestavin.

Uporabljamo `useRef` za referenco na vnosno polje, ki omogoča dostop do vrednosti v realnem času.
```tsx
const ref = useRef<HTMLInputElement>(null);
```
Uporabljamo `useFoodItems` kljuko za pridobivanje seznama sestavin glede na `fridgeId` hladilnika.
```tsx
const { data: foodItems } = useFoodItems({ fridgeId: fridge?._id });
```
Ob uporabnikovem vnosu in kliku na gumb "Dodaj sestavino" se uporabi `addFoodItem` mutacija za dodajanje nove sestavine v hladilnik.
```tsx
const { mutate: addFoodItem } = useAddFoodItemMutation({ fridgeId: fridge?._id });

const onSubmit = (e: React.FormEvent) => {
  e.preventDefault();
  if (ref.current?.value) {
    addFoodItem({ name: ref.current.value, fridgeRef: fridge?._id });
    ref.current.value = "";
  }
};
```
Za odstranjevanje sestavin se uporabi `removeFoodItem` mutacija, ki prejme `foodItemId` sestavine, ki jo je treba odstraniti.
```tsx
const { mutate: removeFoodItem } = useRemoveFoodItemMutation({ fridgeId: fridge?._id });

const handleDelete = (foodItemId: string) => {
  removeFoodItem({ foodItemId });
};
```
**Kljuka useFoodItems**

Kluka `useFoodItems` se uporablja za pridobivanje seznamov sestavin iz hladilnika glede na podan fridgeId.
```tsx
export const useFoodItems = ({ fridgeId }) => {
  return useQuery({
    queryKey: [QueryKeys.FOODITEMS, fridgeId],
    queryFn: () => getFoodItems(fridgeId),
  });
};
```
`useFoodItems` je kljuka, ki uporablja `useQuery` iz TanStack Query knjižnice za asinhrono pridobivanje podatkov.
`queryKey` je sestavljen iz `[QueryKeys.FOODITEMS, fridgeId]`, kjer `QueryKeys.FOODITEMS` identificira tip zahteve, povezan s sestavinami hrane.
`queryFn` je funkcija, ki kliče `getFoodItems(fridgeId)` za pridobivanje podatkov sestavin glede na določen `fridgeId`.

**Kljuka useAddFoodItemMutation**
Kljuka `useAddFoodItemMutation` omogoča dodajanje nove sestavine v hladilnik s pomočjo mutacije.
```tsx
export const useAddFoodItemMutation = ({ fridgeId }) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: addFoodItem,
    onSuccess: async (foodItem) => {
      await queryClient.cancelQueries({ queryKey: [QueryKeys.FOODITEMS, fridgeId] });
      const previousFoodItems = queryClient.getQueryData([QueryKeys.FOODITEMS, fridgeId]);
      queryClient.setQueryData([QueryKeys.FOODITEMS, fridgeId], (oldData: FoodItem[]) => {
        return [...oldData, foodItem];
      });
      return { previousFoodItems };
    },
  });
};
```
`mutationFn` je funkcija `addFoodItem`, ki izvaja dejansko dodajanje sestavine v hladilnik.

`onSuccess` je metoda, ki se kliče po uspešnem izvajanju mutacije. V tem primeru:
* Prekine prejšnje zahteve, povezane s seznamom sestavin za določen `fridgeId`.
* Pridobi prejšnje podatke sestavin iz `queryClient`.
* Posodobi lokalno kopijo podatkov sestavin v `queryClient` z dodano sestavino.

**Kljuka useRemoveFoodItemMutation**

Kljuka `useRemoveFoodItemMutation` omogoča odstranjevanje sestavin iz hladilnika s pomočjo mutacije.
```tsx
export const useRemoveFoodItemMutation = ({ fridgeId }) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: removeFoodItem,
    onMutate: async (foodItem) => {
      await queryClient.cancelQueries({ queryKey: [QueryKeys.FOODITEMS, fridgeId] });
      const previousFoodItems = queryClient.getQueryData([QueryKeys.FOODITEMS, fridgeId]);
      queryClient.setQueryData([QueryKeys.FOODITEMS, fridgeId], (oldData: FoodItem[]) => {
        return oldData.filter((item) => item._id !== foodItem.foodItemId);
      });
      return { previousFoodItems };
    },
  });
};
```
`mutationFn` je funkcija `removeFoodItem`, ki izvaja dejansko odstranjevanje sestavine iz hladilnika.
`onMutate` je metoda, ki se kliče pred izvedbo mutacije. V tem primeru:
* Prekine prejšnje zahteve, povezane s seznamom sestavin za določen f`ridgeId`.
* Pridobi prejšnje podatke sestavin iz `queryClient`.
* Posodobi lokalno kopijo podatkov sestavin v `queryClient` tako, da odstrani sestavino s podanim `foodItemId`.

## Implementacija predlaganja receptov [(TC-191)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-191)
Komponenta `IngredientsModal` omogoča prikazovanje modalnega okna z informacijami o najdenih sestavinah, ki se ujemajo z iskanim imenom sestavine. Uporabniku omogoča dodajanje sestavin na seznam za nakup in interakcijo z najdenimi sestavinami.

Uporabljeni sta kljuki `useSearchArticles` in `useAddToShoppingListMutation`
```tsx
const { data: articles } = useSearchArticles(ingredient);
const { mutate: addArticle } = useAddToShoppingListMutation();
```
```tsx
export const useSearchArticles = (searchTerm: string) => {
  return useQuery({
    queryKey: [QueryKeys.SEARCH_ARTICLES],
    queryFn: () => getSearchArticles(searchTerm),
  });
};
```
```tsx
export const getSearchArticles = async (searchTerm: string) => {
  console.log("searchTerm", searchTerm);
  const url = `http://${process.env.REACT_APP_URL}:3001/articles/search`;
  try {
    const response = await axios.get<Article[]>(url, {
      params: {
        name: searchTerm,
      },
    });
    return response.data;
  } catch (error) {
    console.log(error);
  }
};
```
# Izpopolnjevanje spletne storitve
## Implementacija Unit testov [(TC-209)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-209)
Unit testi za `Sidebar` komponento so bili napisani z uporabo knjižnice `@testing-library/react` in `@testing-library/jest-dom`. Cilj testov je preveriti pravilno delovanje in prikazovanje različnih elementov znotraj `Sidebar` komponente. Tukaj bodo prikazani samo testi za komponento `Sidebar`, saj so vsi ostali testi napisani po enakem principu.

**Test - renders sidebar buttons**

Namen tega testa je preveriti, ali so gumbi za navigacijo (Domov, Recepti, Zemljevid) pravilno prikazani v `Sidebar` komponenti. Implementacija testa vključuje prikazovanje `Sidebar` komponente in preverjanje prisotnosti gumbov z ustreznimi besedili.
```tsx
test("renders sidebar buttons", () => {
  render(
    <Wrapper>
      <Sidebar />
    </Wrapper>
  );

  // Assert that the sidebar buttons are rendered
  expect(screen.getByText("Domov")).toBeInTheDocument();
  expect(screen.getByText("Recepti")).toBeInTheDocument();
  expect(screen.getByText("Zemljevid")).toBeInTheDocument();
});
```
**Test - renders login and register buttons when user is not logged in:**

Namen tega testa je preveriti, ali se gumba za prijavo in registracijo prikažeta, ko uporabnik ni prijavljen. Implementacija testa vključuje prikazovanje `Sidebar` komponente brez uporabniških podatkov v `UserContext` in preverjanje prisotnosti gumbov "Prijava" in "Registracija".
```tsx
test("renders login and register buttons when user is not logged in", () => {
  render(
    <Wrapper>
      <Sidebar />
    </Wrapper>
  );

  // Assert that the login and register buttons are rendered
  expect(screen.getByText("Prijava")).toBeInTheDocument();
  expect(screen.getByText("Registracija")).toBeInTheDocument();
});
```
**Test - renders logout button when user is logged in:**

Namen tega testa je preveriti, ali se gumb za odjavo prikaže, ko je uporabnik prijavljen. Implementacija testa vključuje prikazovanje `Sidebar` komponente z uporabniškimi podatki v `UserContext` in preverjanje prisotnosti gumba "Odjava".
```tsx
test("renders logout button when user is logged in", () => {
  render(
    <Wrapper>
      <UserContext.Provider value={{ user: { id: 1, name: "John" } }}>
        <Sidebar />
      </UserContext.Provider>
    </Wrapper>
  );

  // Assert that the logout button is rendered
  expect(screen.getByText("Odjava")).toBeInTheDocument();
});
```
Testi so bistveni za zagotavljanje, da se elementi v `Sidebar` komponenti pravilno prikažejo glede na stanje prijave uporabnika.