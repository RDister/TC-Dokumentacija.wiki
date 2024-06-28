# Podatki

## Uvod v strganje podatkov(scraping) in Implementacija v Kotlinu

Strganje podatkov, oziroma "scraping", je postopek pridobivanja informacij s spletnih strani. V kontekstu razvoja programske opreme je strganje podatkov uporabno orodje za avtomatizacijo zbiranja podatkov, ki jih potrebujemo za nadaljnjo obdelavo ali analizo. V našem projektu smo uporabili "scraping" za pridobivanje podatkov iz dveh različnih spletnih mest, Mercator in Tuš, ki sta glavna trgovska centra v Sloveniji.

V Kotlinu smo za implementacijo strganje podatkov uporabili knjižnico `it.skrape`, ki omogoča enostavno in učinkovito pridobivanje podatkov iz HTML vsebine spletnih strani. Ta knjižnica ponuja različne metode za poizvedovanje po HTML elementih in ekstrakcijo podatkov.

## Proces ustvarjanja funkcij za strganje Podatkov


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

Pri ustvarjanju funkcij za strganje podatkov smo poskrbeli, da so naši algoritmi robustni in da se prilagajajo strukturi HTML dokumentov. Pomembno je bilo tudi obvladovanje časovne omejitve in drugih možnih napak, ki se lahko pojavijo med postopkom pridobivanja podatkov. Z uporabo asinhronih operacij smo zagotovili, da naša aplikacija ostane odzivna, medtem ko čakamo na podatke s spletnih strani.


# Vmesnik

# Integracija
