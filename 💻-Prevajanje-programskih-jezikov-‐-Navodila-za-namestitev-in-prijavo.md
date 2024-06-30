Za uporabljanje te aplikacije si je treba namestiti [Intellij IDEA](https://www.jetbrains.com/idea/). IntelliJ IDEA je integrirano razvojno okolje, razvito s strani podjetja jetBrains, predvsem za potrebe Java razvijalcev programske opreme.

## Navodila za namestitev
1. Najprej je treba klonirati celoten projekt, ki pa ga lahko najdete [tukaj](https://github.com/RDister/TC-Prevajanje-Programskih-Jezikov)

Lahko uporabite tudi ta ukaz:
```sh
git clone https://github.com/RDister/TC-Prevajanje-Programskih-Jezikov.git
```
2. Uporabite poljuben način, da kodo prevedete v program

3. Zaženite program z dvema argumentoma. Prvi predstavlja vhodno datoteko v kateri je program napisan v jeziku, drugi pa izhodna datoteka v katero se izpiše geoJson.

## Osnove sintakse

**Oblika programa:**

*procedure*

City: "<ime mesta>" (

*stavki in konstrukti

)

**Konstrukti**

So osnovna enota za reprezentiranje infrastrukture. Oblika:

<ime konstrukta>:<ime(opcijsko)>:( <geo_specifikacije> & <stavki> ){}

Dovoljena imena konstruktov so: 

- Building
- Road
- Rail
- Aqua
- Path
- Shop-Tus
- Shop-Mercator

Posebna konstrukta sta še:

- Park
- BuildingComplex

Pri njima je posebnnost, da lahko v geo_specifikacijah vsebujeta še ostale konstrukte

Ime mora biti veljaven string.

**Geo specifikacije**

- Box:<ime (opcijsko)>:(p1,p2){} -> ustvari škatlo, kjer je diagonala definirana z p1 in p2
- Polygon:<ime (opcijsko)>:(p1,p2,p3...){} -> ustvari poligon, kjer so p1,p2,p3... njegova oglišča
- Line:<ime (opcijsko)>:(p1,p2){} -> ustvari črto med p1 in p2

p1,p2,p3... se morajo evalvirati kot Point

**Podprti stavki**
!Zaključiti se morajo z podpičjem!
- Deklaracija spremenljivke

Zgled: var <ime_spremenljivke> = <vrednost>;

- Asignment spremenljivke

Zgled: <ime_spremenljivke> = <vrednost>;

- print
Izpiše izraz podan v oklepajih

Zgled: print(<izraz>);

- for loop

Iterira čez obseg od vrednosti deklarirane spremenljivke do (ne vključno), specificirane vrednosti

Zgled:
for(var i = 0; 10){
}

- call

Pokliče in izvede specificirano proceduro. Argumenti morajo biti ločeni z vejico in v enakem vrstnem redu, kot je določeno v definiciji procedure.

Zgled:
call hello("Ana");

- If stavek

Če je pogoj resničen se blok, izvede sicer ne. Verižimo lahko še elif stavke (sekundarne pogojne bloke) ali else stavek (se izvede če se vsi prejšnji v verigi niso)

Zgled:

if(something){
}
elif(something_else){
}
else{
}

**Podprti tipi**

Podprti so naslednji tipi:
- bool (true/false)
- string ("<niz znakov>")
- real (realno število)
- point (koordinata) -> oblika je (real,real)
- list (seznam) -> oblika je [vrednost1, vrednost2,...]
  - vrednosti seznama so lahko različni tipi
  - do posameznega elementa dostopamo preko operatorja [index] -> listName[3] (evalvira se kot 4. element v seznamu)

**Definiranje procedur**

To storimo na začetku programa pred blokom City
Oblika je naslednja:

procedure <ime procedure>(<parameter1>,<parameter2>...){
 *vsebina procedure*
}

Parametrov je lahko poljubno veliko, ali pa jih sploh ni

**Matematični izrazi**
Podprte so osnovne matematične operacije: +,-,/,//,*,^

**Logični izrazi**
Podprte so osnovne logične operacije: ||, &&, !

**Primerjalni izrazi**
Podprti so naslednji primerjalni izrazi:
 - ==, != (delujeta nad vsemi tipi)
 - ```>=, >, <, <= (delujejo zgolj nad realnimi števili)```


**Prioriteta operatorjev (zgoraj najvišja)**

!,+(prefix),-(prefix)

^

*,/,//

+,-

<,<=,>,>=

==,!=

&&

||












