# Podatki

## Uvod v strganje podatkov(scraping) in Implementacija v Kotlinu [(TC-29)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-29)

Strganje podatkov, oziroma "scraping", je postopek pridobivanja informacij s spletnih strani. V kontekstu razvoja programske opreme je strganje podatkov uporabno orodje za avtomatizacijo zbiranja podatkov, ki jih potrebujemo za nadaljnjo obdelavo ali analizo. V našem projektu smo uporabili "scraping" za pridobivanje podatkov iz dveh različnih spletnih mest, Mercator in Tuš, ki sta glavna trgovska centra v Sloveniji.

V Kotlinu smo za implementacijo strganje podatkov uporabili knjižnico `it.skrape`, ki omogoča enostavno in učinkovito pridobivanje podatkov iz HTML vsebine spletnih strani. Ta knjižnica ponuja različne metode za poizvedovanje po HTML elementih in ekstrakcijo podatkov.

## Proces ustvarjanja funkcij za strganje Podatkov [(TC-35)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-35)


**Izbira spletnih strani**

Za naš projekt smo izbrali spletni strani Mercator in Tuš, ker ponujata bogato bazo živilskih izdelkov, ki so ključni za našo aplikacijo. Poleg tega sta obe strani dobro strukturirani, kar olajša postopek strganja podatkov.

**Priprava okolja in knjižnic**

Začeli smo z integracijo knjižnic, potrebnih za strganje podatkov. Uporabili smo knjižnico `it.skrape`, ki omogoča poizvedovanje po HTML dokumentih in ekstrakcijo podatkov. Prav tako smo uporabili knjižnico `kotlinx.coroutines` za asinhrono obdelavo podatkov, kar je ključno za izboljšanje učinkovitosti naše aplikacije.


**Implementacija funkcij za strganje podatkov**

Strganje podatkov Mercator:
```js
suspend fun scrapeIngredientsMercator(): List<String> = withContext(Dispatchers.IO) {
    val urls = arrayOf(
        Pair("mleko-jajca-in-mlecni-izdelki", 13),
        Pair("meso-mesni-izdelki-in-ribe", 7),
        Pair("svez-kruh-in-pecivo", 4),
        Pair("delikatesni-izdelki-in-pripravljene-jedi", 3),
        Pair("zamrznjena-hrana", 5),
        Pair("osnovna-zivila-shramba", 11),
        Pair("vse-za-zajtrk", 9),
        Pair("testenine-juhe-riz-in-omake", 7),
        Pair("konzervirana-hrana", 9),
        Pair("cokolada-in-drugi-sladki-program", 12),
        Pair("diabeticna-dieteticna-in-druga-posebna-prehrana", 9),
        Pair("ekoloska-zivila", 3),
        Pair("sadje-in-zelenjava", 6),
    )
    val scrapedData = mutableListOf<String>()

    for (oneUrl in urls) {
        for (i in 1..oneUrl.second) {
            var urlMercator = "https://www.mercatoronline.si/sl/${oneUrl.first}?ipp=75&page=$i"

            val ExtractedDataPage = skrape(HttpFetcher) {
                request {
                    url = urlMercator
                    timeout = 60000
                }
                extractIt<ExtractedDataArticleMercator> {
                    htmlDocument {
                        div {
                            withClass = "grid.grid--stretch.product-list"
                            "product-item" {
                                var products: MutableList<ArticlesMercator> = mutableListOf()
                                span {
                                    withClass = "product-item__name.js-product-item__name"
                                    findAll {
                                        for (str in eachText.indices) {
                                            products.add(ArticlesMercator(eachText[str], 0.0, ""))
                                        }
                                    }
                                }
                                a {
                                    withClass = "product-item__overlay.js-product-item__link-detail-page"
                                    "lazy-image" {
                                        noscript {
                                            img {
                                                findAll {
                                                    for (index in this.indices) {
                                                        val imgSrc = this[index].attribute("src")
                                                        products[index].imgSrc = imgSrc
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                                div {
                                    withClass = "product-item__footer"
                                    div {
                                        withClass = "product-item__footer-right"
                                        div {
                                            withClass = "product-item__price.is-hidden-sm-only"
                                            div {
                                                withClass = "product-item__price"
                                                div {
                                                    withClass = "loyalty-price__original-price"
                                                    span {
                                                        withClass = "loyalty-price__amount"
                                                        withAttribute = "data-qa" to "main-price--desktop"
                                                        findAll {
                                                            for (j in eachText.indices) {
                                                                products[j].price = eachText[j].replace(",", ".").replace(Regex("[^0-9.]"), "").toDouble()
                                                            }
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                                for (product in products) {
                                    scrapedData.add("Title: ${product.title}, Price: ${product.price}, Image: ${product.imgSrc}")
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    return@withContext scrapedData
}

```
Strganje podatkov Tuš:
```js
suspend fun scrapeIngredientsTus(): List<String> = withContext(Dispatchers.IO) {
    val scrapedData = mutableListOf<String>()

    for (i in 1..24) {
        var urlTus = "https://www.tus.si/trgovina/" + "page/" + i + "/?swoof=1&product_cat_m=hlajeni-in-mlecni-izdelki,kruh-in-pekovski-izdelki,mednarodna-hrana,shramba,meso-delikatesa-in-ribe,sadje-in-zelenjava,zamrznjeno"

        val ExtractedDataPage = skrape(HttpFetcher) {
            request {
                url = urlTus
                timeout = 60000
            }

            extractIt<ExtractedDataArticleTus> {
                htmlDocument {
                    ul {
                        var products: MutableList<ArticlesTus> = mutableListOf()
                        withClass = "products.columns-4"
                        li {
                            noscript {
                                img {
                                    findAll {
                                        for (index in this.indices) {
                                            val imgSrc = this[index].attribute("src")
                                            products.add(ArticlesTus("", 0.0, imgSrc))
                                        }
                                    }
                                }
                            }
                            var product: MutableList<String> = mutableListOf()
                            h3 {
                                findAll {
                                    for (str in eachText.indices) {
                                        products[str].title = eachText[str]
                                    }
                                }
                            }
                            span {
                                withClass = "price"
                                findAll {
                                    for (j in eachText.indices) {
                                        products[j].price = eachText[j].replace(",", ".").replace(Regex("[^0-9.]"), "").toDouble()
                                    }
                                }
                            }
                        }
                        for (product in products) {
                            scrapedData.add("Title: ${product.title}, Price: ${product.price}, Image: ${product.imgSrc}")
                        }
                    }
                }
            }
        }
    }
    return@withContext scrapedData
}

```

Pri ustvarjanju funkcij za strganje podatkov smo poskrbeli, da so naši algoritmi robustni in da se prilagajajo strukturi HTML dokumentov. Pomembno je bilo tudi obvladovanje časovne omejitve in drugih možnih napak, ki se lahko pojavijo med postopkom pridobivanja podatkov.


# Vmesnik

## Implementacijo uporabniškega vmesnika [(TC-77)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-77)

Za naš projekt smo uporabili `Jetpack Compose` za izdelavo namizne aplikacije z grafičnim vmesnikom. Cilj je bil izdelati uporabniški vmesnik, ki bo služil kot upravljavec podatkovne baze. V tem delu projekta še nismo imeli funkcionalnosti za upravljanje podatkovne baze preko spletnih storitev, zato smo uporabljali lokalne spremenljivke za prikazovanje in urejanje podatkov.

**Struktura projekta**

Najprej smo vzpostavili osnovno strukturo projekta in definirali glavne komponente vmesnika. To vključuje zavihke za različne kategorije podatkov in pripadajoče ikone. Zagon aplikacije in definiranje glavnega okna sta izvedena z naslednjo kodo:
```js
fun main() = application {
    Window(onCloseRequest = ::exitApplication, title = "Compose Database Admin", resizable = true) {
        App()
    }
}
```

**Implementacija stranskega menija (sidebar) z ikonami**

Ena prvih stvari, ki smo jih implementirali, je bil stranski meni (sidebar) z ikonami za vsak zavihek. To uporabnikom omogoča premikanje med različnimi vrstami podatkov. 
```js
 Column {
                IconButtonWithText(
                    icon = Icons.Default.PersonAdd,
                    text = "Add User",
                    onClick = { selectedTab = "Add User" },
                    selected = selectedTab == "Add User"
                )
                IconButtonWithText(
                    icon = Icons.Default.Person,
                    text = "Users",
                    onClick = { selectedTab = "Users" },
                    selected = selectedTab == "Users"
                )
                IconButtonWithText(
                    icon = Icons.Outlined.AddBusiness,
                    text = "Add Store",
                    onClick = { selectedTab = "Add Store" },
                    selected = selectedTab == "Add Store"
                )
}
```

**Definiranje vsebinskih zavihkov**

Vsak zavihek smo zasnovali tako, da prikazuje različne podatke, kot so uporabniki, trgovine, recepti itd. Spodaj je primer, kako smo definirali vsebino za zavihek `Users`:
```js
@Composable
fun UsersContent(users: MutableList<User>) {
    var selectedUserIndex by remember { mutableStateOf<Int?>(null) }

    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 200.dp),
        modifier = Modifier.fillMaxSize().padding(16.dp)
    ) {
        items(users.size) { index ->
            UserCard(
                user = users[index],
                isSelected = index == selectedUserIndex,
                onClick = { selectedUserIndex = index },
                onSave = { newUsername ->
                    val updatedUser = users[index].copy(username = newUsername)
                    users[index] = updatedUser
                    selectedUserIndex = null
                }
            )
        }
    }
}

```

**Oblikovanje kartic za prikaz podatkov**

Za prikaz podatkov smo uporabili kartice. Kartice smo zasnovali tako, da omogočajo ogled in urejanje podatkov. 
```js
@Composable
fun UserCard(user: User, isSelected: Boolean, onClick: () -> Unit, onSave: (String) -> Unit) {
    val nameParts = user.username.split(" ")
    val firstNameInitial = if (nameParts.isNotEmpty()) nameParts[0] else ""
    val lastNameInitial = if (nameParts.size > 1) nameParts[1] else ""

    var firstName by remember { mutableStateOf(firstNameInitial) }
    var lastName by remember { mutableStateOf(lastNameInitial) }

    Card(
        modifier = Modifier
            .size(230.dp)
            .padding(8.dp)
            .clickable { onClick() },
        shape = RoundedCornerShape(8.dp),
        elevation = 4.dp
    ) {
        if (isSelected) {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(16.dp),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                OutlinedTextField(
                    value = firstName,
                    onValueChange = { firstName = it },
                    label = { Text("First Name") },
                    modifier = Modifier.width(160.dp)
                )
                Spacer(modifier = Modifier.height(8.dp))
                OutlinedTextField(
                    value = lastName,
                    onValueChange = { lastName = it },
                    label = { Text("Last Name") },
                    modifier = Modifier.width(160.dp)
                )
                Spacer(modifier = Modifier.height(8.dp))
                Button(onClick = { onSave("$firstName $lastName") }) {
                    Text("Save")
                }
            }
        } else {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(16.dp),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                Icon(Icons.Default.Person, contentDescription = null, tint = Color(0xFF00796B))
                Spacer(modifier = Modifier.height(8.dp))
                Text(user.username, style = MaterialTheme.typography.h6, color = Color.Black)
            }
        }
    }
}

```

**Dodajanje in urejanje podatkov**

V uporabniškem vmesniku smo omogočili dodajanje in urejanje podatkov z uporabo obrazcev in gumbov.
```js
@Composable
fun AddUserContent(onAddUser: (User) -> Unit) {
    var firstName by remember { mutableStateOf("") }
    var lastName by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }

    val isFormValid = firstName.isNotEmpty() && lastName.isNotEmpty() && email.isNotEmpty() && password.isNotEmpty()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(text = "Add User", style = MaterialTheme.typography.h5, color = Color.Gray)
        Spacer(modifier = Modifier.height(16.dp))
        OutlinedTextField(
            value = firstName,
            onValueChange = { firstName = it },
            label = { Text("First Name") }
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = lastName,
            onValueChange = { lastName = it },
            label = { Text("Last Name") }
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email Address") }
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Password") },
            visualTransformation = PasswordVisualTransformation()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(
            onClick = {
                if (isFormValid) {
                    val newUser = User(
                        _id = UUID.randomUUID().toString(),
                        username = "$firstName $lastName",
                        email = email,
                        password = password,
                        path = "",
                        fridges = emptyList(),
                        __v = 0
                    )
                    onAddUser(newUser)
                    firstName = ""
                    lastName = ""
                    email = ""
                    password = ""
                }
            },
            enabled = isFormValid,
            colors = ButtonDefaults.buttonColors(
                backgroundColor = if (isFormValid) MaterialTheme.colors.primary else Color.Gray,
                contentColor = Color.White
            )
        ) {
            Text("Add")
        }
    }
}

```

**Prikazovanje generatorja podatkov**

Prav tako smo vključili generator podatkov, ki omogoča uporabnikom, da generirajo naključne podatke za različne tabele. To smo izvedli z uporabo knjižnice `Faker` in preprostih obrazcev za določanje števila in obsega generiranih podatkov.
```js
@Composable
fun GeneratorContent(
    generatedData: List<String>,
    amount: String,
    rangeStart: String,
    rangeEnd: String,
    selectedDataType: String,
    onAmountChange: (String) -> Unit,
    onRangeStartChange: (String) -> Unit,
    onRangeEndChange: (String) -> Unit,
    onGenerateData: () -> Unit,
    onSelectedDataTypeChange: (String) -> Unit
) {
    var isSaveButtonEnabled by remember { mutableStateOf(false) }
    val coroutineScope = rememberCoroutineScope()

    val dataTypes = mapOf(
        "Users" to "Users",
        "Recipes" to "Recipes",
        "Stores" to "Stores",
        "Articles" to "Articles",
        "Fridges" to "Fridges"
    )

    Column {
        Text("Data Generator", style = MaterialTheme.typography.h5)
        Spacer(modifier = Modifier.height(16.dp))
        DropdownMenuField(
            selectedItem = selectedDataType,
            items = dataTypes,
            onSelectedItemChange = onSelectedDataTypeChange
        )
        Spacer(modifier = Modifier.height(16.dp))
        OutlinedTextField(
            value = amount,
            onValueChange = onAmountChange,
            label = { Text("Amount") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = rangeStart,
            onValueChange = onRangeStartChange,
            label = { Text("Range Start") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = rangeEnd,
            onValueChange = onRangeEndChange,
            label = { Text("Range End") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Row {
            Button(onClick = {
                onGenerateData()
                isSaveButtonEnabled = true
            }) {
                Text("Generate Data")
            }
        }
        Spacer(modifier = Modifier.height(16.dp))
        LazyColumn {
            items(generatedData) { data ->
                Text(
                    text = data,
                    modifier = Modifier
                        .fillMaxWidth()
                        .border(1.dp, Color.DarkGray.copy(alpha = 0.5f), RoundedCornerShape(8.dp))
                        .padding(10.dp)
                )
            }
        }
    }
}

fun generateData(amount: Int, rangeStart: Int, rangeEnd: Int, dataType: String): List<String> {
    val faker = Faker()
    return List(amount) {
        when (dataType) {
            "Users" -> "User: ${faker.name.name()}, Age: ${Random.nextInt(rangeStart, rangeEnd)}"
            "Recipes" -> "Recipe: ${faker.food.dish()}, Time: ${Random.nextInt(rangeStart, rangeEnd)} mins"
            "Stores" -> "Store: ${faker.company.name()}, Rating: ${Random.nextInt(rangeStart, rangeEnd)}"
            "Articles" -> "Article: ${faker.food.ingredients()}, Price: ${Random.nextInt(rangeStart, rangeEnd)}"
            "Fridges" -> "Fridge: ${faker.commerce.productName()}, Capacity: ${Random.nextInt(rangeStart, rangeEnd)} L"
            else -> "Item: ${faker.commerce.productName()}, Value: ${Random.nextInt(rangeStart, rangeEnd)}"
        }
    }
}
```

# Integracija

## Integracija z ostalimi predmeti [(TC-78)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-78)

V zadnjem delu projekta smo integrirali funkcionalnosti za upravljanje z bazo podatkov preko spletne storitve. Uporabili smo knjižnico `OkHttp` za komunikacijo z našo `RESTful` spletno storitvijo, kar nam je omogočilo pošiljanje `HTTP` zahtev za pridobivanje, dodajanje in posodabljanje podatkov. Spodaj imamo bomo podrobno opisan postopek implementacije teh funkcij in njihove integracije v uporabniški vmesnik.

**Nastavitev odjemalca `OkHttp`**

Najprej smo ustvarili instanco `OkHttpClient`, ki jo bomo uporabili za vse naše HTTP zahteve. Prav tako smo definirali instanco `Gson` za pretvorbo `JSON` podatkov:
```js
val client = OkHttpClient()
val gson = Gson()

```

**Pridobivanje podatkov iz baze**

Za pridobivanje podatkov iz baze smo ustvarili funkcije, ki pošljejo `GET` zahtevo na našo spletno storitev in pridobijo podatke v `JSON` formatu. Tukaj je primer funkcije za pridobivanje izdelkov:
```js
fun fetchArticles(onResult: (List<Article>?) -> Unit) {
    val request = Request.Builder()
        .url("http://localhost:3001/articles")
        .build()

    client.newCall(request).enqueue(object : Callback {
        override fun onFailure(call: Call, e: IOException) {
            e.printStackTrace()
            println("Fetch articles failed: ${e.message}")
            onResult(null)
        }

        override fun onResponse(call: Call, response: Response) {
            if (response.isSuccessful) {
                response.body?.string()?.let { body ->
                    try {
                        val articles: List<Article> = gson.fromJson(body, object : TypeToken<List<Article>>() {}.type)
                        onResult(articles)
                    } catch (e: Exception) {
                        e.printStackTrace()
                        println("Error parsing JSON: ${e.message}")
                        onResult(null)
                    }
                } ?: run {
                    println("Response body is null")
                    onResult(null)
                }
            } else {
                println("Response not successful: ${response.message}")
                onResult(null)
            }
        }
    })
}
```

Podobno smo ustvarili funkcije za pridobivanje trgovin, receptov, hladilnikov in uporabnikov.

**Dodajanje podatkov v bazo**

Za dodajanje novih podatkov v bazo smo ustvarili funkcije, ki pošljejo `POST` zahtevo z `JSON` telesom, ki vsebuje podatke novega objekta.
```js
fun addArticle(article: Article, onResult: (Boolean) -> Unit) {
    val requestData = mapOf(
        "name" to article.name,
        "price" to article.price,
        "path" to article.path,
        "store" to article.store
    )

    val jsonBody = gson.toJson(requestData)
    val requestBody = jsonBody.toRequestBody("application/json; charset=utf-8".toMediaTypeOrNull())

    val request = Request.Builder()
        .url("http://localhost:3001/articles")
        .post(requestBody)
        .build()

    client.newCall(request).enqueue(object : Callback {
        override fun onFailure(call: Call, e: IOException) {
            e.printStackTrace()
            onResult(false)
        }

        override fun onResponse(call: Call, response: Response) {
            onResult(response.isSuccessful)
        }
    })
}
```

**Posodabljanje podatkov v bazi**

Za posodabljanje obstoječih podatkov v bazi smo ustvarili funkcije, ki pošljejo PUT zahtevo z JSON telesom, ki vsebuje posodobljene podatke.
```js
 fun updateUser(user: User, onResult: (Boolean) -> Unit) {
    val updateFields = mutableMapOf<String, Any>(
        "username" to user.username,
        "email" to user.email
    )

    val requestBody = gson.toJson(updateFields)
        .toRequestBody("application/json; charset=utf-8".toMediaTypeOrNull())

    val request = Request.Builder()
        .url("http://localhost:3001/users/${user._id}")
        .put(requestBody)
        .build()

    client.newCall(request).enqueue(object : Callback {
        override fun onFailure(call: Call, e: IOException) {
            e.printStackTrace()
            onResult(false)
        }

        override fun onResponse(call: Call, response: Response) {
            onResult(response.isSuccessful)
        }
    })
}

```

**Integracija funkcij z uporabniškim vmesnikom**

Zadnji korak je bila integracija teh funkcij z našim uporabniškim vmesnikom. Pri tem smo uporabili `LaunchedEffect` za pridobivanje podatkov ob zagonu aplikacije in `coroutineScope` za izvajanje asinhronih operacij pri dodajanju in posodabljanju podatkov.
```js
LaunchedEffect(Unit) {
    fetchArticles { fetchedArticles ->
          if (fetchedArticles != null) {
              articles.clear()
              articles.addAll(fetchedArticles)
          } else {
              println("Failed to fetch articles")
          }
     }
}
```

Pri dodajanju novih podatkov v bazi smo uporabili `coroutineScope.launch` za izvajanje funkcije za dodajanje omejeni zgoraj, in za dodajanje izdelkov(`addArticle`) to izgleda tako:
```js
"Add Article" -> AddArticleContent(onAddArticle = { article ->
                    coroutineScope.launch {
                        addArticle(article) { success ->
                            if (success) {
                                fetchArticles { fetchedArticles ->
                                    if (fetchedArticles != null) {
                                        articles.clear()
                                        articles.addAll(fetchedArticles)
                                    }
                                }
                            }
                        }
                    }
                })
```

Podobno smo integrirali funkcionalnosti za dodajanje in posodabljane vse ostale vrste podatkov v uporabniškem vmesniku.