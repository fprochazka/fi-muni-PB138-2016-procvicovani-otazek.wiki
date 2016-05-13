Projekt bude rozdělen na dvě samostatné části, API a Client. API bude napsané v Javě, pro persistenci bude používat dokumentovou databázi MongoDB a bude poskytovat [HTTP RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API pro Clienta. Client bude kompletně javascriptová aplikace psaná pomocí ReactJS a Redux, která bude využívat API přes jeho REST API.

## API - entity

![api erd](https://raw.githubusercontent.com/wiki/fprochazka/fi-muni-PB138-2016/api_erd.png)

## API - HTTP REST API

* Zdokumentováno pomocí [nástroje Apiary ZDE](http://docs.fimunipb1382016.apiary.io/)

## Client

Client poběží pouze v prohlížeči, protože nepotřebujeme, aby byla aplikace indexovatelná prohlížeči.
A bude konzumovat HTTP REST API pomocí [Fetch api](https://davidwalsh.name/fetch).

V kompilační fázi, kterou obstarává [Webpack](https://webpack.github.io/docs/) se nejprve celá aplikace překompiluje z [ECMAScript 6](http://es6-features.org/) a z [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html) do starších verzí JavaScriptu s [polyfilly](https://en.wikipedia.org/wiki/Polyfill). Takový kód už zvládnou zpracovat majoritní prohlížeče několik posledních verzí bez problémů.

Při otevření stránky s aplikací se stáhne do prohlížeče HTML soubor, který naloaduje styly a script s aplikací a ta se spustí.

Následně aplikace na základě zadané URL adresy naroutuje správný view, načte potřebná data a vykreslí stránku uživateli. Díky tomu, že celá logika vykreslování je již načtená v prohlížeči, tím jak se přenáší pouze data bude aplikace působit dojmem extrémní rychlosti odezvy a bude velice příjemné s ní pracovat.

Ukládání odpovědí se bude snažit odkládat a posílat je v dávkách, které nebudou blokovat práci uživatele.