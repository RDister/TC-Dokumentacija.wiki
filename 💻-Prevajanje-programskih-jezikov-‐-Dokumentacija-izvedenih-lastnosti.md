# Analiza in načrtovanje jezika

## Pisanje BNF [(TC-99)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-99)

Notacija BNF nam omogoča, da formalno definiramo strukturo jezika. Uporaba BNF zagotavlja, da so vsi elementi jezika natančno definirani, kar olajša analizo, razvoj in vzdrževanje jezika.

BNF smo implementirali čez daljši postopek "trial & error", kjer smo se sklicevali na zahteve našega projekta, ter na naše želje in cilje. Za pisanje smo uporabljali papir in navadno beleženico. Da je bila gramatika `LL(1)`, smo potrebovali več revizij našega BNF, pri čemer smo si pomagali s spletnimi orodji za računanje FIRST, FOLLOW in PREDICT množic za dano gramatiko v BNF obliki. Primarna stran, s katero smo si pomagali je dostopna na: `http://hackingoff.com/compilers/predict-first-follow-set` [27.6.2024]. BNF smo nato uporabili kot osnovo za implementacijo leksikalne, sintaktične in semantične analize. Tekom razvoja je bil BNF večkrat posodobljen v skladu z dodanimi ali spremenjenimi konstrukti.

Končna verzija BNF:
```js
START -> PREDEF CITY
PREDEF -> PROCEDURE PREDEF | EPSILON
PROCEDURE -> procedure variable lparen ARGUMENTS rparen lcurly COMPONENTS rcurly
ARGUMENTS -> EXP ARGUMENTS' | EPSILON
ARGUMENTS' -> comma EXP ARGUMENTS' | EPSILON
CITY -> city colon string lparen COMPONENTS rparen
COMPONENTS -> INFRASTRUCTURE COMPONENTS | CONTAINERS COMPONENTS | STMTS COMPONENTS | SPECS COMPONENTS |EPSILON
INFRASTRUCTURE -> INFNAMES colon TAG colon lparen RENDER rparen lcurly rcurly
INFNAMES -> building | road | rail | aqua | path | shop-tus | shop-mercator
CONTAINERS -> CONTNAMES colon TAG colon lparen RENDERCONT rparen lcurly rcurly
CONTNAMES -> building_complex | park
TAG -> EXP | EPSILON
RENDER -> STMTS RENDER | SPECS RENDER | EPSILON
RENDERCONT -> STMTS RENDERCONT | SPECS RENDERCONT | INFRASTRUCTURE RENDERCONT | EPSILON
SPECS -> box colon TAG colon lparen EXP comma EXP rparen lcurly rcurly | line colon TAG colon lparen EXP comma EXP comma EXP comma EXP rparen lcurly  rcurly | polygon colon TAG colon lparen POLYARGS rparen lcurly rcurly 
POLYARGS -> EXP comma EXP comma EXP POLYARGS'
POLYARGS' -> comma EXP POLYARGS' | EPSILON
STMTS -> var variable equals DATA semicol | variable ASSIGNS semicol | for lparen var variable equals EXP semicol EXP rparen lcurly COMPONENTS rcurly | print lparen EXP rparen semicol | call variable lparen ARGUMENTS rparen semicol| if lparen EXP rparen lcurly COMPONENTS rcurly IFELSE
IFELSE -> elif lparen EXP rparen lcurly COMPONENTS rcurly IFELSE | else lcurly COMPONENTS rcurly | EPSILON
ASSIGNS -> lsquare EXP rsquare equals EXP | equals DATA
CONSTRUCTNAMES -> INFNAMES | CONTNAMES
EXP -> OR
OR -> AND OR'
OR' -> or AND OR' | EPSILON
AND -> EQUAL AND'
AND' -> and EQUAL AND' | EPSILON
EQUAL -> COMPARE EQUAL'
EQUAL' -> equals equals COMPARE EQUAL' | negate equals COMPARE EQUAL' | EPSILON
COMPARE -> ADDITIVE COMPARE'
COMPARE' -> rangle COMPARE'' | langle COMPARE'' | EPSILON
COMPARE'' -> equals ADDITIVE COMPARE' | ADDITIVE COMPARE'
ADDITIVE -> MULTIPLICATIVE ADDITIVE'
ADDITIVE' -> plus MULTIPLICATIVE ADDITIVE' | minus MULTIPLICATIVE ADDITIVE' | EPSILON
MULTIPLICATIVE -> EXPONENTIAL MULTIPLICATIVE'
MULTIPLICATIVE' -> times EXPONENTIAL MULTIPLICATIVE' | divide EXPONENTIAL MULTIPLICATIVE' | integer_divide EXPONENTIAL MULTIPLICATIVE' | EPSILON
EXPONENTIAL -> UNARY EXPONENTIAL'
EXPONENTIAL' -> pow UNARY EXPONENTIAL' | EPSILON
UNARY -> plus PRIMARY | minus PRIMARY | negate PRIMARY | PRIMARY
PRIMARY -> real | variable PRIMARY1 | lparen EXP PRIMARY2 | string | BOOL
PRIMARY1 -> lsquare EXP rsquare | EPSILON
PRIMARY2 -> rparen | comma EXP rparen
BOOL -> true | false
DATA -> LIST | EXP
LIST -> lsquare LISTITEM rsquare
LISTITEM -> EXP LISTITEM' | EPSILON
LISTITEM' -> comma EXP LISTITEM' | EPSILON


```

# Implementacija jezika

## Vzpostavitev ogrodja leksikalnega analizatorja [(TC-151)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-151)

Leksikalni analizator nam omogoča, da tok znakov razčlenimo na ustrezne terminalne simbole. Da je implementacija čim bolj modularna in preprosta za razširitev, smo njegove komponente razdelili po več datotekah.

Osnova za leksikalni analizator je dostopna na: `https://gist.github.com/brokenpylons/71fdd4f07aed8e3f212250946a00d3bf` [27.6.2024]. Od tam smo kodo razdelili na 5 delov, ki jih najdemo v paketu `LexAnalysis`:
- DFA.kt
- ForForeachFFFAutomaton.kt
- Lexer.kt
- Symbol.kt
- Token.kt

**DFA.kt**

Vsebuje vmesnik z lastnostmi. Iz njega je izpeljan razred v `ForForeachFFFAutomaton.kt`
```js

package LexAnalysis

interface DFA {
    val states: Set<Int>
    val alphabet: IntRange
    fun next(state: Int, code: Int): Int
    fun symbol(state: Int): Symbol
    val startState: Int
    val finalStates: Set<Int>
}

```
**ForForeachFFFAutomaton.kt**

Vsebuje singleton razred ForForeachFFFAutomaton, kjer so definirane komponente za delo pri leksikalni analizi.
Ključne strukture za lastno implementacijo so:
- instančna spremenljiva `states`

Tukaj definiramo vsa stanja našega avtomata v obliki set-a. Zgled:
```js
    override val states = (1 .. 194).toSet()
```
- instančna spremenljiva `finalStates`

Tukaj definiramo vsa končna stanja našega avtomata v obliki set-a. Zgled:
```js
    override val finalStates = normalStates + extraVariableStates
```
- `init blok`

Tukaj lahko s funkcijo `setTransition` definiramo prehode med stanji glede na prebran znak, ter s funkcijo `setSymbol` asociiramo neko končno stanje z ustreznim simbolom. Zgled:
```js
    setTransition(1, 'e', 189)

    setSymbol(27, Symbol.CITY)

```

**Lexer.kt**

Vsebuje razred Lexer. Konstruktor sprejema objekt tipa DFA in objekt tipa Stream (tok byte-ov / znakov). Je razred, ki dejansko poganja leksikalno analizo, na osnovi tranzicij DFA objekta iz katerega je konstruiran. Ključna metoda je `getToken`, ki iz vhodnega toka prebere naslednji terminal. Imamo tudi metodo `printTokens`, ki glede na vhodni tok na formatiran način izpiše vse terminale in njihove lekseme (primerno za namene testiranja).

**Symbol.kt**

Vsebuje enum razred Symbol. Vsak enum predstavlja en terminalni simbol. Razred ima tudi metodo `value`, ki definira format izpisa pri uporabi funkcije `printTokens`iz Lexer.kt

**Token.kt**

Vsebuje podatkovni razred Token, ki definira obliko terminala, ki ga vrne metode `getToken` iz Lexer.kt. Definiran je njegov pripadajoči simbol (Symbol enum), njegov leksem, ter mesto prepoznave v datoteki:

```js
package LexAnalysis

data class Token(val symbol: Symbol, val lexeme: String, val startRow: Int, val startColumn: Int)

```

## Implementacija leksikalnega analizatorja [(TC-154)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-154)

Za namen razčlenitve, znakov iz vhodne datoteke na ustrezne terminalne simbole v skladu z definirano gramatiko, ter kasnejšo uporabo pri sintaktični analizi smo implementirali leksikalni analizator.

Najprej smo v `Symbol.kt` definirali vse potrebne terminalne simbole, nato pa smo v ForForeachFFFAutomaton.kt definirali tranzicije, končna stanja in njihove pripadajoče simbole za naš avtomat. Postopka smo se lotili po en terminalni simbol naenkrat, tako da smo mu najprej definirali vmesna in končna stanja s funkcijo `setTransition`, nato asociirali njegovo končno stanje z ustreznim simbolom, ter nato ažurirali množici `states` in `finalStates`.
Primer za terminal `procedure`:

- definiranje vmesnih in končnega stanja s tranzicijami

```js
        //PROCEDURE(procedure)
        setTransition(1,'p', 10)
        setTransition(10,'r', 11)
        setTransition(11,'o', 12)
        setTransition(12,'c', 13)
        setTransition(13,'e', 14)
        setTransition(14,'d', 15)
        setTransition(15,'u', 16)
        setTransition(16,'r', 17)
        setTransition(17,'e', 18)
```

- asociacija končnega stanja z ustreznim simbolom:

```js
        //PROCEDURE(procedure)
        setSymbol(18, Symbol.PROCEDURE)
```

- ažuriranje `states` in `finalStates`

 -> states povečamo tako, da zajame vsa stanja do zdaj (npr. vsaj 18)
 -> v množico finalStates dodamo stanje 18


V primeru, da si terminalni simboli delijo začetne znake, moramo poskrbeti, da za skupni del uporabimo skupna stanja in jih nato razvejimo. V kodi je s komentarji izpostavljena vsaka taka situacija. Npr.:

```js
        //PARK(Park)
        //Pa dobi od PATH
        setTransition(49,'r', 75)
        setTransition(75,'k', 76)
```
Terminal za Park se začne z "Pa", isto pa velja za terminal Path, ki je definiran nekje prej v kodi. To rešimo, tako da Park razcepimo iz že definiranih vmesnih stanj od Path in nato uporabimo prvo oz. poljubno še neuporabljeno stanje za nadaljevanje verige stanj.

**Delo s terminalom za variable**

Za variable potrebujemo drugačen pristop, saj ga lahko dobimo iz večine preostalih stanj.
Implementacija tranzicij:


```kt
        val canGoToVariableMaps = groupPairs(canGoToVariable)

        for(map in canGoToVariableMaps){
            //pazimo na 1. stanje -> variable rabi vsaj neki alpha znak
            if(map.first == 1){
                for (char in alpha - map.second) {
                    setTransition(map.first, char, 170)
                }
            }
            else {
                for (char in alphaNum - map.second) {
                    setTransition(map.first, char, 170)
                }
            }
        }

        for(char in alphaNum){
            setTransition(170, char, 170)
        }
```
`alpha` je seznam abecednih znakov angleške abecede (mali in veliki)

`alphaNum` je `alpha` z dodatkom števk 

`canGoToVariable` se nanaša na vmesna stanja, ki lahko z nekim branjem grejo v variable (prvi znak je stanje in drugi znak je alfanumerični znak, ki ga ne smemo prebrati, da gre v variable stanje)

```kt
    private val canGoToVariable = listOf(
        Pair(1,'S'),// Pair(4,'C'), Pair(5,'H'), Pair(6,'E'), Pair(7,'M'), Pair(8,'A'), // schema(SCHEMA)
        Pair(1,'p'), Pair(10,'r'), Pair(11,'o'), Pair(12,'c'), Pair(13,'e'), Pair(14,'d'), Pair(15,'u'), Pair(16,'r'), Pair(17,'e'), // PROCEDURE(procedure)
        Pair(1,'C'), Pair(24,'i'), Pair(25,'t'), Pair(26,'y'), // CITY(City)
        Pair(1,'B'), Pair(29,'u'), Pair(30,'i'), Pair(31,'l'), Pair(32,'d'), Pair(33,'i'), Pair(34,'n'), Pair(35,'g'), // BUILDING(Building)
        Pair(1,'R'), Pair(37,'o'), Pair(38,'a'), Pair(39,'d'),// ROAD(Road)
        Pair(37,'a'), Pair(41,'i'),Pair(42,'l'), // RAIL(Rail)
        Pair(1,'A'), Pair(44,'q'), Pair(45,'u'), Pair(46,'a'), // AQUA(Aqua)
        Pair(1,'P'), Pair(48,'a'), Pair(49,'t'), Pair(50,'h'), // PATH(Path)
        Pair(4,'h'), Pair(52,'o'), Pair(53,'p'), Pair(54,'-'), Pair(55,'T'), Pair(56,'u'), Pair(57,'s'), // SHOP-TUS(Shop-Tus)
        Pair(55,'M'), Pair(59,'e'), Pair(60,'r'), Pair(61,'c'), Pair(62,'a'), Pair(63,'t'), Pair(64,'o'), Pair(65, 'r'), // SHOP-MERCATOR(Shop-Mercator)
        Pair(36,'-'), Pair(67,'C'), Pair(68,'o'), Pair(69,'m'), Pair(70,'p'), Pair(71,'l'), Pair(72,'e'),Pair(73,'x'), // BUILDING-COMPLEX(Building-Complex)
        Pair(49,'r'), Pair(50,'k'), // PARK(Park)
        //Pair(1,'s'), Pair(79,'e'), Pair(80,'t'), Pair(81,'L'), Pair(82,'o'), Pair(83,'c'), Pair(84,'a'), Pair(85,'t'), Pair(86,'i'), Pair(87,'o'), Pair(88,'n'), // SET_LOCATION(setLocation)
        Pair(1,'t'), Pair(91,'r'),// Pair(92,'a'), Pair(93,'n'), Pair(94,'s'), Pair(95,'l'), Pair(96,'a'), Pair(97,'t'), Pair(98, 'e'),// TRANSLATE(translate)
        Pair(1,'r'), Pair(100,'o'), Pair(101,'t'), Pair(102,'a'), Pair(103,'t') , Pair(104,'e'), // ROTATE(rotate)
        //Pair(81,'M'), Pair(106,'a'), Pair(107,'r'), Pair(108,'k'), Pair(109,'e'), Pair(110,'r'), // SET_MARKER(setMarker)
        Pair(29,'o'), Pair(112,'x'),// BOX(Box)
        Pair(1,'L'), Pair(114,'i'), Pair(115,'n'), Pair(116,'e'),// LINE(Line)
        Pair(48,'o'), Pair(118,'l'), Pair(119,'y'), Pair(120,'g'), Pair(121,'o'),  Pair(122,'n'), // POLYGON(Polygon)
        //Pair(25,'r'), Pair(124,'c'), Pair(125,'l'), Pair(126,'e'),// CIRCLE(Circle)
        //Pair(127,'L'), Pair(171,'i'), Pair(172,'n'), Pair(173,'e'), // CIRCLELINE(CircleLine)
        Pair(1,'v'), Pair(128,'a'), Pair(129,'r'),// VAR(var)
        Pair(1,'f'), Pair(132,'o'), Pair(133,'r'),// FOR(for)
        Pair(11,'i'), Pair(135,'n'), Pair(136,'t'),// PRINT(print)
        Pair(1,'c'), Pair(138,'a'), Pair(139,'l'), Pair(140,'l'), // CALL(call)
        //Pair(1,'d'), Pair(142,'i'), Pair(143,'s'), Pair(144,'p'), Pair(145,'l'), Pair(146,'a'), Pair(147,'y'), Pair(148,'M'), Pair(149,'a'), Pair(150,'r'), Pair(151,'k'), Pair(152,'e'), Pair(153,'r'), Pair(154,'s'), // DISPLAY_MARKERS(displayMarkers)
        Pair(92, 'u'), Pair(176, 'e'), // true
        Pair(132, 'a'), Pair(178, 'l'), Pair(179, 's'), Pair(180, 'e'), // false
        Pair(1, 'i'), Pair(187, 'f'), // IF(if
        Pair(188, 'e'), Pair(189, 'l'), Pair(190, 'i'), Pair(191, 'f'), // ELIF(elif)
        Pair(190, 's'), Pair(193, 'e'), // ELSE(else)

    )
```

Funkcija `groupPairs` pa je pomožna funkcija, katere namen je, da `canGoToVariable` pretvori v map, kjer je ključ neko stanje, vrednost pa
seznam znakov, ki jih ne smemo prebrati, da gremo v variable stanje

```kt

    private fun groupPairs(pairs: List<Pair<Int, Char>>): List<Pair<Int, List<Char>>> {
        return pairs.groupBy({ it.first }, { it.second })
            .map { Pair(it.key, it.value) }
    }

```

Poleg tega moramo še iz vsakega ustreznega končnega stanja, omogočiti, da lahko preide v variable (stanje 170). Npr.: Procedure123 je validno ime za spremenljivko

```kt
        for(char in alphaNum){
            setTransition(18, char, 170)
        }
```

Asociacija končnih stanj

```kt
        //VARIABLE(alpha+alphanum*)
        setSymbol(170, Symbol.VARIABLE)

        //zagotovimo da so ustrezna vmesna stanja tudi lahko spremenljivke
        for (state in extraVariableStates){
            setSymbol(state, Symbol.VARIABLE)
        }
```
Nastavimo privzeto končno stanje za spremenljivke: 170

Nastavimo še, da se vsa ustrezna vmesna stanja (`extraVariableStates`) končajo kot spremenljivka.

Implementacija `extraVariableStates`:

```kt

    //vsa stanja iz katerih lahko preidemo na variable z branjem ustreznega znaka -> set vseh stanj od canGoToVariable
    val canGoToVatriableStates = canGoToVariable.map { it.first }.toSet()


    //vsa stanja v katerih ce koncamo dobimo variable -> to so stanja ki lahko grejo v varibale in hkrati niso koncna stanja nekih drugih konstruktov ali zacetno stanje 1
    val extraVariableStates = canGoToVatriableStates - normalStates - setOf(1)


```
`normalStates` vsebuje seznam vseh siceršnjih končnih stanj (vsa končna stanja, če ne bi imeli spremenljivk) z dodatkom privzetega stanja 170 za spremenljivke

Posledično moramo zaradi te implementacije, spremeniti množico finalStates:

```kt
    //KONCNA STANJA
    override val finalStates = normalStates + extraVariableStates
```


## Implementacija sintaktičnega analizatorja [(TC-155)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-155)

Da bi bila implementacija grajenja AST, čim lažja smo se odločili, da sprva implementiramo čisto osnovni navzdolnji rekurzivni razpoznavalnik, ki zgolj pove ali je stavek sintaktično pravilen ali ne. Prednost je tudi, da je takšen razpoznavalnik veliko lažje razhroščevati zaradi manjše kompleksnosti.

Za implementacijo smo uporabili osnovo iz laboratorijskih vaj:
```kt

class Recognizer(private val lexer: Lexer) {
    private var currentSymbol: Token? = null


    fun recognizeStart(): Boolean {
        currentSymbol = lexer.getToken()
        //println("Current symbol: "+currentSymbol)
        val result = recognizePROGRAM();

        return when (currentSymbol?.symbol) {
            Symbol.EOF -> result
            else -> false
        }
    }

    private fun recognizeTerminal(symbol: Symbol): Boolean {

        if (currentSymbol?.symbol == symbol) {
            println("Recognized: $currentSymbol")
            currentSymbol = lexer.getToken()
            return true
        }
        else {
            return false
        }
    }
}
```

Razred Recognizer je konstruiran in Lexer-ja, ki ga uporablja za to, da lahko prepozna terminala (uporablja njegovo funkcijo `getToken`)
Ima 2 privzeti metodi:
- `recognizeStart`

Metoda je vhodno in izhodno mesto razpoznave. Ob klicu pokliče definirano začetno produkcijsko funkcijo. Po obhodu skozi celotno rekurzivno drevo pa pogleda ali je končni terminal EOF ali ne (na kar vrže izjemo).

- `recognizeTerminal`

Kot argument prejme nek terminal, ter ga primerja s trenutnim znakom v toku. Če se ujemata vrne true in se pomakne v toku naprej za en znak, sicer vrne false.

Metodama nato sledijo produkcijske funkcije našega jezika.

Pri implementiranju le teh smo se držali napisanega BNF-ja. Za vsak neterminal smo zapisali po eno produkcijsko funkcijo, ki je vračala logično vrednost, ki je povedala ali je bila razpoznava uspešna ali ne.

Implementacija funkcije za posamezen neterminal poteka sledeče:
1. funkcijo poimenujemo po imenu neterminala
2. Za vsako produkcijo, ki pripada temu neterminalu dodamo v funkcijo if vejo, katere pogoj za izvedbo je, da je v trenutni terminal v PREDICT množici te produkcije, prav tako pa naredimo še dodatno else vejo iz katere vračamo false. `Če imamo opravka z neterminalom, ki ima zgolj eno produkcijo, ni treba pisati if stavka in gremo kar na 3. korak`
3. V vsaki veji if stavka kličemo razpoznavalne funkcije za vsak terminal in neterminal, ki je na desni strani te produkcije v ustreznem vrstnem redu (od leve proti desni) ter si njihove vračilne vrednosti shranimo v spremenljivke. `Če imamo slučajno opravka z produkcijo, kjer je desna stran epsilon oz. prazni niz, lahko v tisti veji kar direktno vračamo true.`
4. Vrnemo logični izraz, kjer damo med vsako spremenljivko, ki shranjuje vračano vrednost logični operator &&

Za izračunavo PREDICT množic smo uporabljali spletno orodje: `http://hackingoff.com/compilers/predict-first-follow-set` [27.6.2024]

Primer implementacije iz BNF v produkcijsko funkcijo:

BNF:
```kt

ASSIGNS -> lsquare EXP rsquare equals EXP | equals DATA

```

Produkcijska funkcija:
```kt
    fun recognizeASSIGNS(): Boolean {
        println("Recognizing ASSIGNS")
        if (currentSymbol!!.symbol in setOf( Symbol.LSQURE)) {
            val v1 = recognizeTerminal(Symbol.LSQURE)
            val v2 = recognizeEXP()
            val v3 = recognizeTerminal(Symbol.RSQURE)
            val v4 = recognizeTerminal(Symbol.EQUALS)
            val v5 = recognizeEXP()

            println("ASSIGNS RETURN: "+(v1 && v2 && v3 && v4 && v5))
            return v1 && v2 && v3 && v4 && v5
        } else if (currentSymbol!!.symbol in setOf( Symbol.EQUALS)) {
            val v1 = recognizeTerminal(Symbol.EQUALS)
            val v2 = recognizeDATA()

            println("ASSIGNS RETURN: "+(v1 && v2))
            return v1 && v2
        } else {

            println("ASSIGNS RETURN: "+false)
            return false
        }
    }

```

## Implementacija razčlenjevalnika, ki sproti gradi AST [(TC-161)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-161)

Da bi si lahko program dejansko shranili kot objekt, ki se ga da ovrednotiti smo iz prej vzpostavljenega osnovnega sintaktičnega analizatorja naredili dejanski razčlenjevalnik, ki med sprehodom skozi rekurzivno drevo sproti gradi abstraktno sintaktično drevo. Ta nam omogoča, da program kasneje dejansko pomensko ovrednotimo.

**Pretvorba gramatike v AST ekvivalent**
Pred samo implementacijo smo iz že obstoječega BNF-ja ustvarili abstraktno sintaktično gramatiko, katere namen je poenostaviti analizo in razumevanje jezika, olajšati implementacijo prevajalnikov in orodij za obdelavo jezika ter izboljšati modularnost in ponovno uporabnost kode.

Končna verzija gramatike v AST obliki:

```kt

PROGRAM -> program(PREDEF, CITY)

PREDEF -> 
	procedure(ARGUMENTS, COMPONENTS, PREDEF) |
 	end()

ARGUMENTS -> 
	arguments(EXP, ARGUMENTS) |
	end()

CITY -> 
	city(COMPONENTS)

COMPONENTS -> 
	infrastructure(INFNAMES, TAG, RENDER, COMPONENTS) | 
	containers(CONTNAMES, TAG, RENDERCONT, COMPONENTS) | 
	statements(STMTS, COMPONENTS) | 
	specifications(SPECS, COMPONENTS) | 
	end()

INFNAMES -> 
	building(String) | 
	road(String) | 
	rail(String) | 
	aqua(String) | 
	path(String) | 
	shop-tus(String) | 
	shop-mercator(String)

CONTNAMES -> 
	building_complex(String) | 
	park(String)

TAG -> 
	tag(EXP) | 
	end()

RENDER -> 
	renderStmts(STMTS, RENDER) | 
	renderSpecs(SPECS, RENDER) | 
	end()

RENDERCONT -> 
	renderContStmts(STMTS, RENDERCONT) | 
	renderContSpecs(SPECS, RENDERCONT) | 
	renderContInfra(INFRASTRUCTURE, RENDERCONT) | 
	end()

SPECS -> 
	box(TAG, EXP, EXP) | 
	line(TAG, EXP, EXP, EXP, EXP) | 
	polygon(TAG, POLYARGS) | 


POLYARGS -> 
	polyargs(EXP, EXP, EXP, POLYARGS) | 
	end()

STMTS -> 
	define(variable, DATA) | 
	assign(variable, DATA) | 
	forloop(variable, EXP, EXP, COMPONENTS) | 
	print(EXP) | 
	call(variable, ARGUMENTS) | 
	listItemAssign(variable, EXP, DATA) |
	ifstatement(EXP, COMPONENTS, IFELSE)

IFELSE -> 
	elifstatement(EXP, COMPONENTS, IFELSE) |
	elsestatement(COMPONENTS)

CONSTRUCTNAMES -> 
	infName(INFNAMES) | 
	contName(CONTNAMES)

EXP -> 
	or(EXP,EXP) |
	and(EXP,EXP) |
	equal(EXP,EXP) |
	inequal(EXP,EXP) |
	greater(EXP,EXP) |
	lesser(EXP,EXP) |
	greaterequal(EXP,EXP) |
	lesserequal(EXP,EXP) |
	
	plus(EXP,EXP) | 
	minus(EXP,EXP) | 
	times(EXP,EXP) | 
	divides(EXP,EXP) | 
	integer-divides(EXP,EXP) | 
	pow(EXP,EXP) | 
	unary-plus(EXP) | 
	unary-minus(EXP | 

	negate(EXP) |

	real(Double) | 
	variable(String) | 
	point(EXP, EXP) | 
	string(String) | 
	list(LISTITEMS) |
	listIndex(EXP)


DATA -> 
	list(LISTITEMS) | 
	EXP

LISTITEMS -> 
	listItems(EXP, LISITEMS) | 
	end()

​
``` 

**Vzpostavitev vmesnikov in razredov za razčlenjevalnik**

V paketu `AST` smo vzpostavili `ASTNodeClasses.kt`, kjer smo za vsako levo stran produkcije v AST gramatiko ustvarili en vmesnik z enakim imenom, ter za vse, ki so na desni strani te produkcije razrede, ki implementirajo dan vmesnik, imajo v konstruktorju ustrezene elemente kot piše v gramatiki, ter imajo ustrezno ime.

Npr:

```kt

EXP -> 
	or(EXP,EXP) |
	and(EXP,EXP) |
	equal(EXP,EXP) |
	inequal(EXP,EXP) |
	greater(EXP,EXP) |
	lesser(EXP,EXP) |
	greaterequal(EXP,EXP) |
	lesserequal(EXP,EXP) |
	
	plus(EXP,EXP) | 
	minus(EXP,EXP) | 
	times(EXP,EXP) | 
	divides(EXP,EXP) | 
	integer-divides(EXP,EXP) | 
	pow(EXP,EXP) | 
	unary-plus(EXP) | 
	unary-minus(EXP | 

	negate(EXP) |

	real(Double) | 
	variable(String) | 
	point(EXP, EXP) | 
	string(String) | 
	list(LISTITEMS) |
	listIndex(EXP)

```

<img width="177" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/b011bf3a-a0f5-41f3-b878-6cea2358197c">


<img width="408" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/d5b83653-1096-4a4d-908a-6a43c4fa61b5">


**Pretvorba navzdoljnjega rekurzivnega razpoznavalanika v razčlenjevalnik **

Kodo za razpoznavalnik smo skopirali in premaknili v `AST` paket, kjer smo ga preimenovali v Parser.kt in ga zečeli metoda po metodo pretvarjati v razčlenjevalnik. Najprej smo zamenjali osnovo, podobno kot že na laboratorijskih vajah.

- Zastarela verzija osnovnega razpoznavalnika `Recognizer.kt` je še vedno dostopna v paketu `SyntaxAnalysis`


Stara osnova:
 
```kt
class Recognizer(private val lexer: Lexer) {
    private var currentSymbol: Token? = null


    fun recognizeStart(): Boolean {
        currentSymbol = lexer.getToken()
        //println("Current symbol: "+currentSymbol)
        val result = recognizePROGRAM();

        return when (currentSymbol?.symbol) {
            Symbol.EOF -> result
            else -> false
        }
    }

    private fun recognizeTerminal(symbol: Symbol): Boolean {

        if (currentSymbol?.symbol == symbol) {
            println("Recognized: $currentSymbol")
            currentSymbol = lexer.getToken()
            return true
        }
        else {
            return false
        }
    }

```


Nova osnova:

```kt

class Parser(private val lexer: Lexer) {
    private var currentSymbol: Token? = null

    private fun panic(): Nothing =
        currentSymbol?.let { throw ParseException(it.symbol, it.lexeme, it.startRow, it.startColumn) } ?: error("cannot happen")


    private fun parseTerminal(symbol: Symbol): String =
        if (currentSymbol?.symbol == symbol) {
            //println("Recognized: $currentSymbol")
            val lexme = currentSymbol!!.lexeme
            currentSymbol = lexer.getToken()
            lexme
        } else {
            panic()
        }

    fun parseStart(): Program {
        currentSymbol = lexer.getToken()
        val result = parsePROGRAM();

        return when (currentSymbol?.symbol) {
            Symbol.EOF -> result
            else -> panic()
        }
    }
```
recognizeTerminal smo posodobili v parseTerminal, ki zdaj, namesto da vrača token vrača njegov leksem v obliki string-a. recognizeStart pa spremenimo v parseStart, ki ne vrača logične vrednosti, temveč objekt. V primeru obeh metod se v primeru napake kliče nova metoda `panic()`, ki vrača tip Nothing in vrže izjemo implementirano v `ParseException`

Nato smo posodobili še ostale produkcijske funkcije:

Zgled:

Funkcija pred spremembo:
```kt
    fun recognizeASSIGNS(): Boolean {
        println("Recognizing ASSIGNS")
        if (currentSymbol!!.symbol in setOf( Symbol.LSQURE)) {
            val v1 = recognizeTerminal(Symbol.LSQURE)
            val v2 = recognizeEXP()
            val v3 = recognizeTerminal(Symbol.RSQURE)
            val v4 = recognizeTerminal(Symbol.EQUALS)
            val v5 = recognizeEXP()

            println("ASSIGNS RETURN: "+(v1 && v2 && v3 && v4 && v5))
            return v1 && v2 && v3 && v4 && v5
        } else if (currentSymbol!!.symbol in setOf( Symbol.EQUALS)) {
            val v1 = recognizeTerminal(Symbol.EQUALS)
            val v2 = recognizeDATA()

            println("ASSIGNS RETURN: "+(v1 && v2))
            return v1 && v2
        } else {

            println("ASSIGNS RETURN: "+false)
            return false
        }
    }

```

Funkcija po spremembi:

```kt
fun parseASSIGNS(variable: String): Stmts {
        //println("Recognizing ASSIGNS")
        if (currentSymbol!!.symbol in setOf( Symbol.LSQURE)) {
            val t1 = parseTerminal(Symbol.LSQURE)
            val exp1 = parseEXP()
            val t2 = parseTerminal(Symbol.RSQURE)
            val t3 = parseTerminal(Symbol.EQUALS)
            val exp2 = parseEXP()

            var res = ListItemAssign(variable, exp1, exp2)

            //println("ASSIGNS RETURN: "+res)
            return res


        } else if (currentSymbol!!.symbol in setOf( Symbol.EQUALS)) {
            val t1 = parseTerminal(Symbol.EQUALS)
            val data = parseDATA()

            var res = Assign(variable, data)

            //println("ASSIGNS RETURN: "+res)
            return res
        } else {

            //println("ASSIGNS RETURN: "+ "panic")
            return panic()
        }
    }


```

Vsako recognize funkcijo bodisi za terminal ali za neterminal spremenimo v ekvivalentno parse verzijo. PREDICT množice ostanejo enake. Po tem ko smo, razbrali vse podatke in jih shranili v spremenljivkah pa iz njih kostruiramo objekt na kasterega se dana produkcija navezuje v gramatiki AST in le tega vrnemo kot rezultat. Primere v katerih bi prej vrnili false sedaj zamenjamo z vrnitvijo fukcije panic().

Izjema so produkcijske funkcije za izraze (Exp) in funkcija parseAssgigns, kjer si moramo informacije za konstruiranje ustreznih objektov poslate od staršev kot argument

Zgled:
```kt
    fun parseAND2(iexp: Exp): Exp{

        if(currentSymbol!!.symbol in setOf(Symbol.AND)) {
            var t1 = parseTerminal(Symbol.AND)
            var equal = parseEQUAL()
            var and2 = parseAND2(equal)

            var subres = And(iexp, and2)
            var res = parseAND2(subres)

            //println("AND2 RETURN: "+res)
            return res

        }
        else if(currentSymbol!!.symbol in setOf(Symbol.OR, Symbol.COMMA, Symbol.RPAREN, Symbol.RSQURE, Symbol.SEMICOL, Symbol.COLON)){
            var res = iexp
            //println("AND2 RETURN: "+res)
            return res
        }
        else{
            return panic()
        }

    }
```

Zgled v staršu:

```kt

    fun parseAND(): Exp{

        var equal = parseEQUAL()
        var and2 = parseAND2(equal)

        var res = and2
        //println("AND RETURN: "+and2)
        return and2

    }


```

**Zagon v glavnem programu**

```kt
    val AST = Parser(Lexer(ForForeachFFFAutomaton,  input.byteInputStream())).parseStart()
```
Da zgradimo AST in ga shranimo v objekt enostavno ustvarimo Parser objket, ki ga konstruiramo iz Lexer-ja, nad katerim nato pokličemo metodo parseStart.


## Implementacija semantične analize [(TC-172)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-172)

Zato, da naš program dejansko dobi pomen oz. da lahko programsko besedilo neke vhodne datoteke pretvorimo v geoJson, smo morali implementirati semantično analizo. Z njeno implementacijo smo dosegli, da naš programski jezik ni le formalno pravilen, ampak tudi funkcionalno uporaben za pretvorbo podatkov v geoJson, kar je bil naš končni cilj.

**Environment**

Kot environment za shranjevanje vrednosti spremenljivk in defincij procedur smo uporabili sledeči konstrukt:

```kt
typealias Environment = MutableMap<EnvType, MutableMap<String, Any>>
````

```kt
enum class EnvType {
    VARIABLE, PROCEDURE, SCHEMA
}
````
Pozor!
SCHEMA, trenutno nima uporabe!

**Hranjene vrednosti**

Za shranjevanje vrednosti v spremenlivke smo uporabili sledeč konstrukt:
```kt
enum class Type {
    REAL, STRING, LIST, POINT, BOOLEAN ,undefined
}

data class Value(val type: Type, val value: MutableList<String>) {
}
````
Tip spremenljivke hranimo v lastnosti type, vrednost pa kot seznam stringov (v primerih ko ne uporabljamo tipa LIST imamo seznam z enim elementom).

**Evalvacije**

*Program razredi*

- Razred `Start` implementira vmesnik `Program` in vsebuje objekte `predef` tipa `Predef` ter `city` tipa `City`. Metoda `eval(environment: Environment)` tega razreda izvaja evaluacijo programa, pri čemer najprej izvaja `predef` za dano okolje (`environment`) in nato vrne rezultat evalvacije `city` objekta z začetnim zamikom 0.


*Predef razredi*

- Razred `SeqPredef` združuje dva objekta tipa `Predef` in omogoča zaporedno evalvacijo obeh objektov v podanem okolju. Metoda `eval(environment)` najprej pokliče evalvacijo za `predef1` in nato za `predef2`.

- Razred `Procedure` predstavlja proceduro z imenom, parametri in komponentami. Ob evalvaciji razred doda proceduro v okolje pod tipom `EnvType.PROCEDURE` z uporabo podanega imena.

- Razred `Schema` predstavlja shemo z infrastrukturo. Med evalvacijo razred pridobi oznako iz infrastrukture in nato shemo doda v okolje pod tipom `EnvType.SCHEMA` z uporabo te oznake.

- Razred `EndPredef` je prazen in pri evalvaciji ne opravi nobene operacije. Njegova metoda `eval(environment)` je prazna implementacija, ki ne vpliva na podano okolje.

*Parameters razredi*

- Razred `SeqParameters` združuje dva objekta tipa `Parameters` in omogoča združevanje njunih rezultatov v eno samo mapo. Metoda `eval(index)` najprej pokliče evalvacijo za `param1` z danim indeksom, nato pa pokliče evalvacijo za `param2` z indeksom povečanim za ena. Nato združi rezultate obeh evalvacij v eno mapo in jo vrne.

- Razred `Parameter` predstavlja posamezen parameter z imenom argumenta. Metoda `eval(index)` vrne mapo, ki vsebuje dani indeks kot ključ in ime argumenta kot vrednost. S tem se omogoča ohranjanje vrstnega reda parametrov in njihovo enostavno pridobivanje.

- Razred `EndParameter` je prazen in predstavlja konec seznama parametrov. Metoda `eval(index)` vrne prazno mapo, kar signalizira konec seznama parametrov brez dodajanja novih elementov.

*Arguments razredi*

- Razred `SeqArguments` združuje dva objekta tipa `Arguments` in omogoča združevanje njunih rezultatov v eno mapo. Metoda `eval(env, index)` najprej pokliče evalvacijo za `arguments1` z danim indeksom, nato pa evalvacijo za `arguments2` z indeksom povečanim za ena. Nato združi rezultate obeh evalvacij v eno mapo in jo vrne.

- Razred `Argument` predstavlja posamezen argument z izrazom. Metoda `eval(env, index)` vrne mapo, ki vsebuje dani indeks kot ključ in evalvirano vrednost izraza kot vrednost. To omogoča ohranjanje vrstnega reda argumentov in njihovo enostavno pridobivanje.

- Razred `EndArgument` signalizira konec seznama argumentov. Metoda `eval(env, index)` vrne prazno mapo, kar označuje konec seznama brez dodajanja novih elementov.

*City razredi*

- Razred `CityComponents` implementira vmesnik `City` in vsebuje objekt tipa `Components`. Metoda `eval(env: Environment, indent: Int)` tega razreda generira geoJSON niz, ki predstavlja zbirko značilnosti mesta. Metoda začne z evalvacijo `components`, ki je tipa `Components`, s podanim okoljem (`env`) in začetnim zamikom (`indent`). Nato sestavi geoJSON niz, ki vsebuje informacije o značilkah mesta in jih pravilno oblikuje z ustrezno uporabo okolja.


*Components razredi*

- Razred `SeqComponents` združuje rezultate evalvacij dveh objektov tipa `Components` v en niz. Metoda `eval(env, indent)` najprej evalvira `components1` z okoljem `env` in zamikom `indent`, nato `components2`. Rezultate združi z ustreznim zamikom med njimi, če sta oba rezultata neprazna, sicer vrne neprazen rezultat.

- Razred `Infrastructure` evalvira informacije o infrastrukturi iz `infnames` in `tag`, nato pa uporabi `render` za generiranje rezultata. Metoda `eval(env, indent)` vrne rezultat generiranja kot niz.

- Razred `Containers` evalvira informacije o kontejnerjih iz `contnames` in `tag`, nato pa uporabi `rendercont` za generiranje rezultata. Metoda `eval(env, indent)` vrne rezultat generiranja kot niz.

- Razred `Statements` evalvira izjave iz `stmts` v podanem okolju. Metoda `eval(env, indent)` vrne rezultat evalvacije kot niz.

- Razred `Specifications` evalvira specifikacije iz `specs` v podanem okolju z dodatnim zamikom za oblikovanje. Metoda `eval(env, indent)` vrne rezultat generiranja specifikacij kot niz.

- Razred `EndComponents` označuje konec seznama komponent. Metoda `eval(env, indent)` vrne prazen niz, kar signalizira konec brez dodajanja novih elementov.


*Infnames razredi*

- Razred `Building` v evalvaciji vrne niz `"Building"`, ki predstavlja ime infrastrukture.

- Razred `Road` v evalvaciji vrne niz `"Road"`, ki predstavlja ime infrastrukture.

- Razred `Rail` v evalvaciji vrne niz `"Rail"`, ki predstavlja ime infrastrukture.

- Razred `Aqua` v evalvaciji vrne niz `"Aqua"`, ki predstavlja ime infrastrukture.

- Razred `Path` v evalvaciji vrne niz `"Path"`, ki predstavlja ime infrastrukture.

- Razred `ShopTus` v evalvaciji vrne niz `"Shop-Tus"`, ki predstavlja ime infrastrukture.

- Razred `ShopMercator` v evalvaciji vrne niz `"Shop-Mercator"`, ki predstavlja ime infrastrukture.


*Contnames razredi*

- Razred `BuildingComplex` v evalvaciji vrne niz `"BuildingComplex"`, kar predstavlja ime kontejnerja.

- Razred `Park` v evalvaciji vrne niz `"Park"`, kar predstavlja ime kontejnerja.

*Tag razredi*

- Razred `TagExp` uporablja izraz `exp`, ki ga evalvira v okolju `environment`. Metoda `eval(environment)` vrne prvo črko vrednosti izraza, če je ta tipa `STRING`. V primeru tipnega neujemanja vrže izjemo.

- Razred `EndTag` predstavlja konec oznake. Metoda eval vrne prazen niz `""`.


*Render razredi*

- Razred `SeqRender`  združuje rezultate evalvacij dveh objektov `Render`, `render` in `render1`. Metoda `eval(env, indent, parent)` najprej evalvira `render` z okoljem `env`, zamikom `indent+1` in starševskim seznamom `parent`, nato pa `render1` z okoljem `env`, zamikom `indent` in istim starševskim seznamom. Rezultate združi v en niz z ustreznim zamikom med njimi, če sta oba rezultata neprazna.

- Razred `RenderStmts` evalvira izjave iz objekta `stmts` v podanem okolju `env`. Metoda `eval(env, indent, parent)` vrne rezultat evalvacije izjav kot niz.

- Razred `RenderSpecs` evalvira specifikacije iz objekta `specs` v podanem okolju `env` s povečanim zamikom `indent+1` in istim starševskim seznamom `parent`. Metoda `eval(env, indent, parent)` vrne rezultat evalvacije specifikacij kot niz.

- Razred `EndRender` predstavlja konec renderiranja. Metoda `eval(env, indent, parent)` vrne prazen niz `""`.


*Rendercont razredi*

- Razred `SeqRendercont` združuje rezultate evalvacij dveh objektov `Rendercont`, `rendercont` in `rendercont1`. Metoda `eval(env, indent, parent)` najprej evalvira `rendercont` in `rendercont1` z okoljem `env`, zamikom `indent` in starševskim seznamom `parent`. Nato združi rezultate v en niz z ustreznim zamikom med njimi, če sta oba rezultata neprazna.

- Razred `RenderContStmts` evalvira izjave iz objekta `stmts` v podanem okolju `env`. Metoda `eval(env, indent, parent)` vrne rezultat evalvacije izjav kot niz.

- Razred `RenderContSpecs` evalvira specifikacije iz objekta `specs` v podanem okolju `env` s povečanim zamikom `indent+1` in istim starševskim seznamom `parent`. Metoda `eval(env, indent, parent)` vrne rezultat evalvacije specifikacij kot niz.

- Razred `RenderContInfra` evalvira informacije o infrastrukturi iz objekta `infrastructure` v podanem okolju `env` s povečanim zamikom `indent+1`. Metoda `eval(env, indent, parent)` vrne rezultat evalvacije infrastrukture kot niz.

- Razred `EndRendercont` predstavlja konec evalvacije render elementov kontejnerjev. Metoda `eval(env, indent, parent)` vrne prazen niz `""`.

*Specs razredi*

- Razred `Box` predstavlja operacijo za risanje pravokotnika v GeoJSON formatu. Metoda `eval(env, indent, parent)` evalvira izraze `exp1` in `exp2` v podanem okolju `env` ter preveri, ali sta rezultata točki (Type.POINT). Nato pretvori koordinate pravokotnika v seznam in ustvari GeoJSON zapis pravokotnika, vključno s tagom in informacijo o starševskem elementu.

- Razred `Line` predstavlja operacijo za risanje črte v GeoJSON formatu. Metoda `eval(env, indent, parent)` evalvira izraze `exp1` in `exp2` v podanem okolju `env` ter preveri, ali sta rezultata točki (Type.POINT). Nato pretvori koordinate črte v seznam in ustvari GeoJSON zapis črte, vključno s tagom in informacijo o starševskem elementu.

- Razred `Polygon` predstavlja operacijo za risanje poligona v GeoJSON formatu. Metoda `eval(env, indent, parent)` evalvira objekt `polyargs`, ki vsebuje koordinate poligona, v podanem okolju `env`. Nato pretvori koordinate poligona v seznam in ustvari GeoJSON zapis poligona, vključno s tagom in informacijo o starševskem elementu.

*Polyargs razredi*

- Razred `SeqPolyargs` omogoča združevanje dveh objektov tipa `Polyargs` v enoten seznam koordinat poligona. Metoda `eval(env)` najprej evalvira prvi `polyargs` v podanem okolju `env`, nato pa še `restOfPolyargs`. Nato združi rezultate obeh evalvacij v enoten seznam in ga vrne.

- Razred `PolyargsExp` predstavlja operacijo za evalvacijo izraza `exp` v kontekstu koordinat poligona. Metoda `eval(env)` evalvira izraz `exp` v podanem okolju `env` ter preveri, ali je rezultat točka (Type.POINT). Nato razčleni koordinate izraza in vrne seznam s parom koordinat.

- Razred `EndPolyargs` signalizira konec seznama koordinat poligona. Metoda `eval(env)` vrne prazen seznam, kar označuje konec seznama brez dodajanja novih elementov.

*Stmts razredi*

- Razred `Define` definira spremenljivko znotraj konteksta `environment`. Ko je klicana metoda `eval(environment)`, nastavi vrednost spremenljivke (`variable`) na evalvirani rezultat izraza `data`. Ta operacija zagotavlja inicializacijo ali posodobitev spremenljivke v okolju, kar omogoča uporabo spremenljivke v nadaljnjem izvajanju programa.

- Razred `Assign` predstavlja operacijo dodelitve, kjer se vrednost dodeli obstoječi spremenljivki (`variable`) v okolju `environment`. Metoda `eval(environment)` preveri obstoj spremenljivke v okolju. Če spremenljivka obstaja, posodobi njeno vrednost na evalvirani rezultat izraza (`exp`). Ta operacija omogoča spreminjanje vrednosti spremenljivke med izvajanjem programa.

- Razred `Forloop` omogoča zanko `for` z iteracijo čez določen obseg vrednosti. Metoda `eval(environment)` inicializira iterator (`variable`) in končno vrednost (`exp2`) na podlagi evalviranih rezultatov `exp1` in `exp2` v okolju. Nato iterativno evalvira vsebino zanke (`components`) za vsako iteracijo, po potrebi spreminja okolje. Ta konstrukt se uporablja za izvajanje ponavljajočih se nalog v določenem obsegu med izvajanjem programa.

- Razred `Print` omogoča izpis evalviranega rezultata izraza (`exp`) v okolju. Ko je klicana metoda `eval(environment)`, izračuna izraz v trenutnem kontekstu okolja in izpiše rezultirajočo vrednost. Ta operacija se običajno uporablja za namene odpravljanja težav ali prikazovanja izhodov med izvajanjem programa.

- Razred `Call` omogoča klic procedure, ki je določena s spremenljivko (`variable`) in določenimi argumenti (`args`). Metoda `eval(env)` pridobi postopek iz okolja (`env`), preveri število argumentov glede na pričakovane parametre procedure, ustvari novo izvajalno okolje za postopek, evalvira argumente, jih dodeli ustreznim parametrom in izvede telo procedure(`components`). Ta mehanizem podpira strukturiran programski tok in zaprto funkcionalnost v izvajanju programa.

- Razred `ListItemAssign` omogoča dodeljevanje vrednosti določenemu elementu seznama, shranjenemu v spremenljivki (`variable`), na podlagi indeksa (`exp1`). Metoda `eval(environment)` evalvira `exp1`, da določi indeks, pridobi element seznama iz okolja in dodeli evalvirani rezultat `exp2` identificiranemu elementu seznama. Ta funkcionalnost omogoča manipulacijo in posodabljanje podatkov seznama med izvajanjem programa.

- Razred `IfStatement` implementira pogojni stavek (`if-else`). Metoda `eval(environment)` evalvira pogojni izraz (`exp`) v okolju, preveri njegov tip (običajno boolean pogoj) in izvede ustrezni blok (`components`), če je pogoj resničen. Če pogoj ne drži, izvede alternativni blok (`ifElseStmts`). Ta konstrukt omogoča odločanje v programskem toku na podlagi evalviranih pogojev med izvajanjem.


*IfElseStmts razredi*

- Razred `Elif` predstavlja elif stavek znotraj strukture if-else. Metoda `eval(environment)` evalvira pogojni izraz (`exp`) v okolju. Če je izraz resničen (boolean vrednost `true`), se evalvira blok `components`. V nasprotnem primeru se izvede alternativni blok `ifElseStmts`. Ta konstrukt omogoča večstopenjsko razvejanje v pogojnih izjavah in odločanje na podlagi več pogojev.

- Razred `Else` predstavlja else stavek znotraj strukture if-else. Metoda `eval(environment)` neposredno evalvira blok `components` v okolju. Ta blok se izvede, če noben od prejšnjih pogojev v if-else strukturi ni bil izpolnjen. To omogoča izvajanje alternativnega dela kode, če noben od prejšnjih pogojev ni bil izpolnjen.

- Razred `EndIfelse` predstavlja konec strukture if-else. Metoda `eval(env)` preprosto vrne prazno vrstico (`""`). Uporablja se kot zaključek if-else strukture, ki ne izvaja nobenega dodatnega ukaza. Ta razred zagotavlja pravilno zapiranje strukture if-else in zaključek izvajanja pogojev.


*Constructnames razredi*

- Razred `InfName` predstavlja konstrukcijo imena infrastrukture (`Infnames`). Metoda `eval()` v tem razredu preprosto pokliče metodo `eval()` objekta `infnames`, ki je podan kot konstruktor. Tako se vrne evalvirano ime infrastrukture.

- Razred `ContName` predstavlja konstrukcijo imena kontejnerja (`Contnames`). Metoda `eval()` v tem razredu preprosto pokliče metodo `eval()` objekta `contnames`, ki je podan kot konstruktor. S tem se vrne evalvirano ime kontejnerja.


*Exp razredi*


- Razred `Plus` predstavlja seštevanje dveh izrazov tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Minus` predstavlja odštevanje dveh izrazov tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Times` predstavlja množenje dveh izrazov tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Divides` predstavlja deljenje dveh izrazov tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `IntegerDivides` predstavlja celoštevilsko deljenje dveh izrazov tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Pow` predstavlja potenciranje prvega izraza z drugim izrazom tipa `Exp`. Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `UnaryPlus` predstavlja unarno plus operacijo, ki vrne vrednost izraza tipa `Exp`. Metoda `eval` preveri, ali je izraz pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `UnaryMinus` predstavlja unarno minus operacijo, ki vrne negativno vrednost izraza tipa `Exp`. Metoda `eval` preveri, ali je izraz pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Real` predstavlja realno število podano kot konstanta. Metoda `eval` preprosto vrne podano realno število zavit v `Value` tip.

- Razred `Variable` predstavlja spremenljivko. Metoda `eval` poišče vrednost spremenljivke v podanem okolju `Environment` in vrne vrednost v obliki `Value`.

- Razred `Point` predstavlja koordinato točke s pomočjo dveh izrazov tipa `Exp` (x in y koordinata). Metoda `eval` izračuna vrednosti izrazov v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `StringExp` predstavlja niz podan kot konstanta. Metoda `eval` vrne podani niz zavit v `Value` tip.

- Razred `ListIndex` predstavlja dostop do elementa seznama po indeksu. Metoda `eval` najprej poišče indeks v podanem okolju `Environment`, nato dostopa do ustreznega elementa seznama in vrne rezultat v obliki `Value`.

- Razred `BooleanExp` predstavlja logično vrednost (True ali False) podano kot konstanta. Metoda `eval` vrne podano logično vrednost zavit v `Value` tip.

- Razred `Or` predstavlja logično operacijo "ali" med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (BOOLEAN) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `And` predstavlja logično operacijo "in" med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (BOOLEAN) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Equal` predstavlja operacijo primerjanja enakosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza enakega tipa (razen LIST) in vsebujeta enaki vrednosti ter vrne rezultat v obliki `Value`.

- Razred `Inequal` predstavlja operacijo primerjanja neenakosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza enakega tipa (razen LIST) in vsebujeta različne vrednosti ter vrne rezultat v obliki `Value`.

- Razred `Greater` predstavlja operacijo primerjanja večje vrednosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `GreaterEqual` predstavlja operacijo primerjanja večje ali enake vrednosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Lesser` predstavlja operacijo primerjanja manjše vrednosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `LesserEqual` predstavlja operacijo primerjanja manjše ali enake vrednosti med dvema izrazoma tipa `Exp`. Metoda `eval` preveri, ali sta izraza pravilnega tipa (REAL) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.

- Razred `Negate` predstavlja operacijo negacije logičnega izraza. Metoda `eval` preveri, ali je izraz pravilnega tipa (BOOLEAN) v podanem okolju `Environment` in vrne rezultat v obliki `Value`.


*Data razredi*

- Razred `ListData` se nanaša na seznam. Metoda eval najprej prejme elemente seznama, ki jih zapakira v `Value` tipa LIST in ga nato vrne

- Razred `ExpData` se nanaša na normalen `Exp` oziroma izraz, ki ni seznam. Metoda eval ta izraz vrne kot `Value`. 


*Listitems razredi*

- Razred `SeqListItems` predstavlja zaporedje elementov seznama . V evalvaciji se najprej evaluira 1. element, nato pa se temu doda še preostanek. Kot rezultat se nato vrne združen seznam.

- Razred `EndListitems` se nanaša na konec seznama. Evalvacija vrača prazen seznam.

# Izpopolnjevanje jezika

## Dodajanje boolovih izrazov [(TC-200)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-200)

Da bi jeziku še dodatno povečali ekspresivno moč smo se odločili, da podpremo še boolove izraze. Prav tako, bi to omogočilo, da bi lahko potencialno dodali tudi pogojne stavke ali vejitve v prihodnosti.

**Posodobitev BNF**

Zaradi številnih logičnih operacij smo morali popolnoma spremeniti naš del gramatike za izraze. Pri tem smo morali določiti prioriteto željenih operacij pri čemer smo se zgledovali po Kotlin-ovi dokumentaciji. V skladu z tem smo nato dodali željene operacije:
- logični in
- logični ali
- negacija
- enakost / neenakost
- relacija večji/manjši oz. večji ali enak / manjši ali enak

Posodobljena sekcija za izraze:
```kt
EXP -> OR
OR -> AND OR'
OR' -> or AND OR' | EPSILON
AND -> EQUAL AND'
AND' -> and EQUAL AND' | EPSILON
EQUAL -> COMPARE EQUAL'
EQUAL' -> equals equals COMPARE EQUAL' | negate equals COMPARE EQUAL' | EPSILON
COMPARE -> ADDITIVE COMPARE'
COMPARE' -> rangle COMPARE'' | langle COMPARE'' | EPSILON
COMPARE'' -> equals ADDITIVE COMPARE' | ADDITIVE COMPARE'
ADDITIVE -> MULTIPLICATIVE ADDITIVE'
ADDITIVE' -> plus MULTIPLICATIVE ADDITIVE' | minus MULTIPLICATIVE ADDITIVE' | EPSILON
MULTIPLICATIVE -> EXPONENTIAL MULTIPLICATIVE'
MULTIPLICATIVE' -> times EXPONENTIAL MULTIPLICATIVE' | divide EXPONENTIAL MULTIPLICATIVE' | integer_divide EXPONENTIAL MULTIPLICATIVE' | EPSILON
EXPONENTIAL -> UNARY EXPONENTIAL'
EXPONENTIAL' -> pow UNARY EXPONENTIAL' | EPSILON
UNARY -> plus PRIMARY | minus PRIMARY | negate PRIMARY | PRIMARY
PRIMARY -> real | variable PRIMARY1 | lparen EXP PRIMARY2 | string | BOOL
PRIMARY1 -> lsquare EXP rsquare | EPSILON
PRIMARY2 -> rparen | comma EXP rparen
BOOL -> true | false
```

**Dodajanje v Leksikalno analizo**

Večino terminalov potrebnih za implmentacijo logičnih izrazov smo že imeli definirane, potrebovali smo zgolj dodati terminale za:
- !
- true
- false
- &&
- ||

Držali smo se postopka opisanega pri poglavju `implementacija leksikalne analize`, kjer najprej v `Symbol.kt` definiramo simbol nato pa definiramo tranzicije z `setTransition`, asociiramo končno stanjes simbolom z `setSymbol` in nato posodobimo množico stanj in končnih stanj (ter tudi dodamo tranzicije iz končnega stanja v spremenljivko in posodobimo množico `canGoToVariable`)

Zgled dodane kode v `ForForeachFFFAutomaton.kt`

```kt
//true
        //tr dobi od translate
        setTransition(92, 'u', 175)
        setTransition(175, 'e', 177)

        for(char in alphaNum){
            setTransition(177, char, 170)
        }

        //false
        //f dobi od for
        setTransition(132, 'a', 178)
        setTransition(178, 'l', 179)
        setTransition(179, 's', 180)
        setTransition(180, 'e', 181)

        for(char in alphaNum){
            setTransition(181, char, 170)
        }

        //AND(&&)
        setTransition(1, '&', 182)
        setTransition(182, '&', 183)

        //OR(||)
        setTransition(1, '|', 184)
        setTransition(184, '|', 185)

```

```kt

    //TRUE(true)
        setSymbol(177, Symbol.TRUE)

        //FALSE(false)
        setSymbol(181, Symbol.FALSE)

        //AND(&&)
        setSymbol(183, Symbol.AND)

        //OR(||)
        setSymbol(185, Symbol.OR)

        //NEGATE(!)
        setSymbol(186, Symbol.NEGATE)

```

**Posodobitev parserja in dodatek novih razredov**

V parser smo morali nato dodati nove produkcijske funkcije. Preden smo to storili smo posodobili še AST verzijo gramatike, ter nato v skladu z postopkoma opisanima pri `Implementacija sintaktičnega analizatorja` in `Implementacija razčlenjevalnika, ki sproti gradi AST`. Prav, tako smo morali posodobiti PREDICT množice v ostalih produkcijskih funkcijah, saj smo imeli opravka z novimi terminalnimi simboli. Da smo ohranili LL(1), lastnost naše gramatike smo bili primorani spremeniti strukturo tag-ov (prej so uporabljali trikotne oklepaje, ki so v kofliktu z primerjalnimi operacijami).

Zgled dodanih funkcionalnosti:
```kt

fun parseEXP(): Exp {
        //println("Recognizing EXP")
        val or = parseOR()

        var res = or
        //println("EXP RETURN: "+or)
        return or
    }

    //INH-EXP
    fun parseOR(): Exp{
        var and = parseAND()
        var or2 = parseOR2(and)

        var res = or2
        //println("OR RETURN: "+or2)
        return or2
    }

    fun parseOR2(iexp: Exp): Exp{
        if(currentSymbol!!.symbol in setOf(Symbol.OR)) {
            var t1 = parseTerminal(Symbol.OR)
            var and = parseAND()
            var or2 = parseOR2(and)

            var subres = Or(iexp, or2)
            var res = parseOR2(subres)

            //println("OR2 RETURN: "+res)
            return res

        }
        else if(currentSymbol!!.symbol in setOf(Symbol.COMMA, Symbol.RPAREN, Symbol.RSQURE, Symbol.SEMICOL, Symbol.COLON)){
            var res = iexp
            //println("OR2 RETURN: "+res)
            return res
        }
        else{
            return panic()
        }


    }


    //INH-EXP
    fun parseAND(): Exp{

        var equal = parseEQUAL()
        var and2 = parseAND2(equal)

        var res = and2
        //println("AND RETURN: "+and2)
        return and2

    }

```

**Evalvacija**

Nato smo dodanimo razredom še dodali evaluacijsko metodo. Implementirati smo jo morali za sledeče razrede:
- BooleanExp
- And
- Or
- Equal
- Inequal
- Greater
- GreaterEqual
- Lesser
- LesserEqual
- Negate

Kratek opis njihovih evalvacij najdete pod poglavjem `Implementacija semantične analize` pod točko *Exp razredi*

## Dodajanje if stavka [(TC-211)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-211)

If stavek smo dodali, da bi še dodatno povečali ekspresivno moč našega jezika, saj se z njegovo vključitvijo le ta drastično poveča. Številni algoritmi in izrazi namreč slonijo ravno na njem, in z dodatkom nenadoma postanejo mogoči.

**Posodobitev BNF**

V BNF-u smo enostavno dodali še eno produkcijo pri neterminalu STMTS, ki vodi v if stavek. Da pa smo še zagotovili možnost uporabe `elif` in `else` pa smo vpeljali nov terminal IFELSE

Dodani elementi v BNF:

```kt
STMTS -> if lparen EXP rparen lcurly COMPONENTS rcurly IFELSE

IFELSE -> elif lparen EXP rparen lcurly COMPONENTS rcurly IFELSE | else lcurly COMPONENTS rcurly | EPSILON

```

**Dodajanje v Leksikalno analizo**


Večino terminalov potrebnih za implmentacijo logičnih izrazov smo že imeli definirane, potrebovali smo zgolj dodati terminale za:
- if
- elif
- else

Držali smo se postopka opisanega pri poglavju `implementacija leksikalne analize`, kjer najprej v `Symbol.kt` definiramo simbol nato pa definiramo tranzicije z `setTransition`, asociiramo končno stanjes simbolom z `setSymbol` in nato posodobimo množico stanj in končnih stanj (ter tudi dodamo tranzicije iz končnega stanja v spremenljivko in posodobimo množico `canGoToVariable`)

Zgled dodane kode v `ForForeachFFFAutomaton.kt`

```kt

        //IF(if)
        setTransition(1, 'i', 187)
        setTransition(187, 'f', 188)

        for(char in alphaNum){
            setTransition(188, char, 170)
        }

        //ELIF(elif)
        setTransition(1, 'e', 189)
        setTransition(189, 'l', 190)
        setTransition(190, 'i', 191)
        setTransition(191, 'f', 192)

        for(char in alphaNum){
            setTransition(192, char, 170)
        }

        //ELSE(else)
        //el dobi od elif
        setTransition(190, 's', 193)
        setTransition(193, 'e', 194)

        for(char in alphaNum){
            setTransition(194, char, 170)
        }

```

```kt

        //IF(if)
        setSymbol(188, Symbol.IF)

        //ELIF(elif)
        setSymbol(192, Symbol.ELIF)

        //ELSE(else)
        setSymbol(194, Symbol.ELSE)


```

**Posodobitev parserja in razredov v ASTNodeClasses.kt**

V parser smo morali nato dodati nove produkcijske funkcije. Preden smo to storili smo posodobili še AST verzijo gramatike, ter nato v skladu z postopkoma opisanima pri `Implementacija sintaktičnega analizatorja` in `Implementacija razčlenjevalnika, ki sproti gradi AST`. Prav, tako smo posodobili PREDICT množice v ostalih produkcijskih funkcijah, vendar sprememb ni bilo prav veliko.

Zgled dodane if veje v parseSTMTS:
```kt
        else if(currentSymbol!!.symbol in setOf(Symbol.IF)){
            //println("If statement!!!")
            val t1 = parseTerminal(Symbol.IF)
            val t2 = parseTerminal(Symbol.LPAREN)
            val exp = parseEXP()
            val t3 = parseTerminal(Symbol.RPAREN)
            val t4 = parseTerminal(Symbol.LCURLY)
            val components = parseCOMPONENTS()
            val t5 = parseTerminal(Symbol.RCURLY)
            val ifelse = parseIFELSE()

            var res = IfStatement(exp, components, ifelse)
            //println("STMTS RETURN: "+res)
            return res
        }

```

Dodana produkcijska funkcija IFELSE

```kt

fun parseIFELSE(): IfElseStmts {
        //println("Recognizing IFELSE")
        if(currentSymbol!!.symbol in setOf(Symbol.ELIF)){
            val t1 = parseTerminal(Symbol.ELIF)
            val t2 = parseTerminal(Symbol.LPAREN)
            val exp = parseEXP()
            val t3 = parseTerminal(Symbol.RPAREN)
            val t4 = parseTerminal(Symbol.LCURLY)
            val components = parseCOMPONENTS()
            val t5 = parseTerminal(Symbol.RCURLY)
            val ifelse = parseIFELSE()

            var res = Elif(exp, components, ifelse)
            //println("IFELSE RETURN: "+res)
            return res
        }
        else if(currentSymbol!!.symbol in setOf(Symbol.ELSE)){
            //println("Else!!!")
            val t1 = parseTerminal(Symbol.ELSE)
            val t2 = parseTerminal(Symbol.LCURLY)
            val components = parseCOMPONENTS()
            val t3 = parseTerminal(Symbol.RCURLY)

            var res = Else(components)
            //println("IFELSE RETURN: "+res)
            return res
        }
        else if(currentSymbol!!.symbol in setOf(Symbol.VAR, Symbol.VARIABLE, Symbol.FOR, Symbol.PRINT, Symbol.CALL, Symbol.DISPLAY_MARKERS, Symbol.IF, Symbol.SET_LOCATION, Symbol.TRANSLATE, Symbol.ROTATE, Symbol.SET_MARKER, Symbol.BOX, Symbol.LINE, Symbol.POLYGON, Symbol.CIRCLE, Symbol.CIRCLELINE, Symbol.BUILDING, Symbol.ROAD, Symbol.RAIL, Symbol.AQUA, Symbol.PATH, Symbol.SHOP_TUS, Symbol.SHOP_MERCATOR, Symbol.BUILDING_COMPLEX, Symbol.PARK, Symbol.RCURLY, Symbol.RPAREN)){
            return EndIfelse()
        }
        else{
            return panic()
        }
    }

```


**Evalvacija**

Nato smo dodanimo razredom še dodali evaluacijsko metodo. Implementirati smo jo morali za sledeče razrede:
- IfStatement
- Elif
- Else
- EndIfelse

Kratek opis njihovih evalvacij najdete pod poglavjem `Implementacija semantične analize` pod točko *Stmts razredi*