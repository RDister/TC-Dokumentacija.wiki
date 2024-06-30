# Namen projekta
Ta projekt se osredotoča na izboljšanje uporabniške izkušnje pri kuhanju in nakupovanju sestavin. Glavni namen aplikacije je, da uporabnikom omogoči, da na enostaven način upravljajo svoj inventar živil doma. Z vnosom seznamov sestavin v spletno aplikacijo lahko uporabniki preverijo, katere jedi lahko pripravijo glede na tisto, kar že imajo na razpolago. Aplikacija lahko identificira manjkajoče sestavine za želene recepte in uporabnikom ponudi možnost, da te sestavine poiščejo v najbližjih trgovinah v Mariboru. To pomeni, da lahko uporabniki načrtujejo nakupovanje bolj premišljeno, saj vedo, kaj točno potrebujejo za pripravo izbranih jedi. S tem se zmanjšuje nakupovanje na slepo in nepotrebni nakupi ter posledično tudi manjša količina zavržene hrane. Ta aplikacija uporabnikom omogoča še dodatne možnosti za izboljšanje njihove kulinarične izkušnje. Uporabniki lahko izbirajo med različnimi kategorijami receptov, kot so vegetarijanski, hitri obroki, peka, itd., kar omogoča prilagajanje izbire receptov glede na njihove prehranjevalne navade in trenutne preference. Poleg tega lahko uporabniki sami objavljajo svoje recepte v skupnostni del aplikacije, kjer drugi uporabniki lahko ocenjujejo in komentirajo recepte. Ta funkcionalnost spodbuja izmenjavo kulinaričnih idej in izkušenj med uporabniki ter omogoča gradnjo skupnosti okoli ljubiteljev kuhanja in dobrote. Možnost ocenjevanja receptov in komentiranja dodatno izboljšuje uporabniško izkušnjo, saj uporabniki lahko na podlagi ocen in mnenj drugih lažje izberejo recepte za preizkus.

# Opis rešitve
**Zakaj je ta izdelek potreben?**

S to aplikacijo bodo uporabniki lahko bolj premišljeno načrtovali nakupovanje, kar bo zmanjšalo nepotrebne nakupe in količino zavržene hrane. Aplikacija bo prav tako omogočala prilagajanje izbire receptov glede na prehranjevalne navade in preference uporabnikov, s čimer bo izboljšala njihovo kulinarično izkušnjo.

**Ciljna skupina**

Izdelek je namenjen vsem, ki želijo izboljšati svojo kuhinjsko organizacijo in optimizirati nakupovanje hrane. Primarni uporabniki so posamezniki, ki živijo sami in želijo boljše upravljanje s svojimi živili. Sekundarni uporabniki so lahko tudi gospodinjstva, ki redno kuhajo doma in želijo zmanjšati količino zavržene hrane.

**Je to nov izdelek?**

Da, to je povsem nov izdelek, ki ne temelji na nobenem obstoječem izdelku. Gre za samostojno aplikacijo, ki bo razvita od začetka.

## Potrebe uporabnikov

**Primarni uporabniki**

* Gospodinjstva: Potrebujejo orodje za upravljanje zalog hrane in načrtovanje obrokov. Aplikacija jim bo omogočila pregled nad tem katere sestavine imajo doma in ki jedi lahko pripravijo.
* Posamezniki: Potrebujejo orodje za optimizacijo nakupovanja in zmanjšanje zavržene hrane.

**Sekundarni uporabniki**

* Ljubitelji kuhanja: Želijo deliti svoje recepte in izmenjati kulinarične ideje z drugimi uporabniki.

**Potrebe uporabnikov**

* Enostaven vnos in pregled inventarja živil.
* Možnost iskanja receptov glede na razpoložljive sestavine.
* Identifikacija manjkajočih sestavin in njihovo iskanje v lokalnih trgovinah.
* Prilagajanje izbire receptov glede na prehranjevalne navade in preference.
* Možnost deljenja in ocenjevanja receptov z drugimi uporabniki.

## Predpostavke in odvisnosti
**Predpostavke**

* Uporabniki bodo imeli dostop do interneta in bodo uporabljali naprave, kot so pametni telefoni ali računalniki.
* Aplikacija bo razvita z uporabo knjižnice React
* Podatki o zalogah in receptih bodo varno shranjeni na podatkovni bazi MongoDB Atlas in dostopni uporabnikom.

**Odvisnosti**

* Uporabniška izkušnja bo odvisna od natančnosti vnesenih podatkov o zalogah in receptih.
* Aplikacija bo tudi odvisna od zaloge artiklov v trgovinah Tuš in Mercator

# Funkcionalne zahteve projekta
## Funkcionalne zahteve
**Upravljanje inventarja živil**

* Uporabniki lahko ročno vnesejo sestavine, ki jih imajo doma
* Uporabniki lahko urejajo ali brišejo vnesene sestavine iz svojega hladilnika
* Uporabniki lahko ustvarijo seznam nakupov na podlagi manjkajočih sestavin za izbrane recepte

**Iskanje receptov**

* Aplikacija prikaže recepte, za katere imamo največ sestavin
* Recepti bodo razvrščeni v različne kategorije, kot so sladice, zajtrk, glavne jedi, priloge, itd.

**Identifikacija manjkajočih sestavin**

* Aplikacija bo primerjala razpoložljive sestavine z zahtevami receptov in identificirala manjkajoče sestavine.
* Uporabniki bodo dobili predloge za manjkajoče sestavine in možnost dodajanja teh sestavin na seznam nakupov.

**Iskanje trgovin**

* Aplikacija bo omogočala iskanje najbližjih trgovin Tuš in Mercator v Mariboru, kjer so na voljo manjkajoče sestavine.
* Povezava do zemljevida z lokacijami trgovin

**Skupnostni del za deljenje receptov**

* Uporabniki lahko objavljajo svoje recepte in jih delijo z drugimi člani skupnosti.

**Ocenjevanje z zvezdicami**

* Možnost ocenjevanja receptov z zvezdicami (od 1 do 5).
* Uporabniki lahko pustijo komentarje in povratne informacije o receptih

## Zahteve za zunanje vmesnike
**Uporabniški vmesnik**

* Aplikacija je dostopna preko spletnega brskalnika in mobilnih naprav.
* Enostaven in intuitiven uporabniški vmesnik, prilagojen za vse starostne skupine.

**Strojni vmesnik**

* Aplikacija bo delovala na standardnih računalnikih, tablicah in pametnih telefonih brez potrebe po posebni strojni opremi.

**Programski vmesnik**

* Aplikacija bo povezana z bazami podatkov o receptih
* Vmesnik za povezavo z zunanjimi storitvami in platformami za deljenje receptov.

**Komunikacija**

* Aplikacija bo potrebovala internetno povezavo za iskanje trgovin, sinhronizacijo podatkov.

## Sistemske zahteve

**Prijava in registracija uporabnikov**

Uporabniki morajo imeti možnost ustvariti račun z uporabniškim imenom, e-pošto in geslom.
Varna prijava v sistem z uporabo uporabniškega imena in gesla.

## Ne-funkcionalne zahteve

**Zahteve glede zmogljivosti**

* Aplikacija mora hitro odgovarjati na uporabniške zahteve, z odzivnim časom pod 2 sekundi.
* Sistem mora podpirati večje število uporabnikov hkrati brez opaznega zmanjšanja zmogljivosti.

**Zahteve glede varnosti**

* Uporabniški podatki morajo biti šifrirani in varno shranjeni.
* Sistem mora biti odporen na vdore in zagotavljati zaščito pred zlonamernimi napadi.

**Zahteve glede uporabnosti**

* Aplikacija mora biti enostavna za uporabo, z intuitivnim vmesnikom, ki je primeren za vse starostne skupine.

**Zahteve glede skalabilnosti**

* Sistem mora biti zasnovan tako, da omogoča enostavno dodajanje novih funkcionalnosti.
* Možnost integracije z več trgovinami in širitev storitev na druga mesta ali države.