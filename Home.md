# Projekt PB138: Procvičování otázek

* __Vedení:__
  * RNDr. Adam Rambousek, Ph.D., učo 60380
* __Studenti:__
  * Filip Procházka, učo 433457
  * Michaela Bamburová, učo 433732
  * Soňa Leitmanová, učo 423191
  * Viktória Vozárová, učo 433334

## Oficiální zadání

> Vytvořte webovou aplikaci pro procvičování otázek k předmětu. Aplikace umožní vkládání a editaci otázek a odpovědí, propojení s odpovědníky v ISu. Aplikace zajistí autentizaci a přístup k odpovědím uživatele, zobrazí statistiky odpovědí.

## Popis projektu a vlastností

Bližšie popíšeme funkcionalitu aplikácie:

### Vytváranie odpovedníkov

Uživateľ aplikácie má možnosť vytvoriť nový odpovedník, čo je sada otázok, na začiatku prázdna. Všetci uživatelia môžu upravovať všetky odpovedníky, teda upravovať otázky a ich odpovede a pridávať nové otázky. Aplikácia si pamätá, kto vykonal poslednú zmenu na otázke/odpovedníku, aby bylo možné zbavit se vandlů. Uživateľ má taktiež možnosť vytvoriť nový odpovedník/pridať otázky do už vytvoreného odpovedníku z otázok uložených vo formáte `.qdef`, používaného IS MUNI.   

### Odpovedanie

Cieľom aplikácie je hlavne naučiť, preto má uživateľ možnosť opakovane otvárať odpovedníky a trénovať svoje vedomosti na danej sade otázok. Pri prvom otvorení odpovedníku sa pre daného uživateľa vytvorí štruktúra, ktorá si pamätá, ako uživateľ odpovedal. Tým sa udržiavajú štatistiky správnych a nesprávnych odpovedí pre každú otázku, na základe ktorých je generované poradie otázok pri ďalšom priechode. Generátor poradia teda primárne vyberá tie otázky, na ktoré uživateľ odpovedal menší početkrát, sekundárne tie, na ktoré odpovedal najviackrát nesprávne. Generátor môže pri určovaní poradia využiť aj to, ako odpovedali iní uživatelia.

Pri odpovedaní uživateľ vyberá jednu alebo viac správnych odpovedí. Nie je možné otázku preskočiť, je však možné bez odpovídání zobrazit si správnou odpověď, což se bude počítat jako špatné zodpovězení. Priechod odpovedníku sa priebežne ukladá, preto môže uživateľ odpovedanie kebykoľkve prerušiť a pokračovať neskôr bez toho, aby sa mu stratili štatistiky o priechode. 

### Štatistiky

Pre vybraný odpovedník zobrazíme štatistiky, teda ako uživatelia odpovedajú na otázky, z čoho vieme určiť ich náročnosť.

Uživateľ má možnosť zobraziť si štatistiky svojich priechodov, a teda kontrolovať svoje zlepšovanie. Napríklad na aké percento otázok už zvládol odpovedať aspoň 5-krát/50%-krát správne.

### Autentizácia

Při přichodu do aplikaci bude návštěvníkovi přidělen identifikátor, který mu bude umožňovat odpovídat bez registrace. Pokud by však chtěl, aby se mu statistiky ukládaly trvale a aby mohl přidávat a upravovat odpovědníky, bude se muset registrovat. Jednou z možností přihlášení pak bude přes UČO.

## Zodpovědnosti v projektu

### Client - Filip Procházka

Uživateľské rozhranie psané v JavaScriptu pomocí ReactJS a Redux, které bude využívat veřejné API poskytované Java aplikací.

### REST API - Viktória Vozárová

Veřejně přístupné [HTTP RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API psané pomocí Spring Frameworku, využívající modelovou vrstvu, viz níže.

### Bussines logic - Michaela Bamburová

Modelová vrstva, která nebude závislá na Spring Frameworku. Bude využívat MongoDB jako persistenční vrstvu.

### Databáza - Soňa Leitmanová

Návrh a správa databáze, včetně přípravy všech schémat k XML použitých v aplikaci.

## Použité technologie

### API

* [Spring Framework](https://projects.spring.io/spring-framework/)
* [MongoDB](https://en.wikipedia.org/wiki/MongoDB)

### Client

* [ReactJS](https://facebook.github.io/react/)
* [Redux](http://redux.js.org/)
* [Webpack](https://webpack.github.io/docs/)

## Základní návrh aplikace

Projekt bude rozdělen na dvě samostatné části, API a Client. API bude napsané v Javě, pro persistenci bude používat dokumentovou databázi MongoDB a bude poskytovat [HTTP RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API pro Clienta. Client bude kompletně javascriptová aplikace psaná pomocí ReactJS a Redux, která bude využívat API přes jeho REST API.

### API - entity

![api erd](https://raw.githubusercontent.com/wiki/fprochazka/fi-muni-PB138-2016/api_erd.png)

### API - HTTP REST API

* Zdokumentováno pomocí [nástroje Apiary ZDE](http://docs.fimunipb1382016.apiary.io/)

### Client

Client poběží pouze v prohlížeči, protože nepotřebujeme, aby byla aplikace indexovatelná prohlížeči.
A bude konzumovat HTTP REST API pomocí [Fetch api](https://davidwalsh.name/fetch).

V kompilační fázi, kterou obstarává [Webpack](https://webpack.github.io/docs/) se nejprve celá aplikace překompiluje z [ECMAScript 6](http://es6-features.org/) a z [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html) do starších verzí JavaScriptu s [polyfilly](https://en.wikipedia.org/wiki/Polyfill). Takový kód už zvládnou zpracovat majoritní prohlížeče několik posledních verzí bez problémů.

Při otevření stránky s aplikací se stáhne do prohlížeče HTML soubor, který naloaduje styly a script s aplikací a ta se spustí.

Následně aplikace na základě zadané URL adresy naroutuje správný view, načte potřebná data a vykreslí stránku uživateli. Díky tomu, že celá logika vykreslování je již načtená v prohlížeči, tím jak se přenáší pouze data bude aplikace působit dojmem extrémní rychlosti odezvy a bude velice příjemné s ní pracovat.

Ukládání odpovědí se bude snažit odkládat a posílat je v dávkách, které nebudou blokovat práci uživatele.