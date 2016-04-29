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

Uživateľ aplikácie má možnosť vytvoriť nový odpovedník, čo je sada otázok, na začiatku prázdna. Všetci uživatelia môžu upravovať všetky odpovedníky, teda upravovať otázky a ich odpovede a pridávať nové otázky (aplikácia si pamätá, kto vykonal poslednú zmenu na otázke/odpovedníku?). Uživateľ má taktiež možnosť vytvoriť nový odpovedník/pridať otázky do už vytvoreného odpovedníku z otázok uložených vo formáte .qref, používaného IS MUNI.   

### Odpovedanie

Cieľom aplikácie je hlavne naučiť, preto má uživateľ možnosť opakovane otvárať odpovedníky a trénovať svoje vedomosti na danej sade otázok. Pri prvom otvorení odpovedníku sa pre daného uživateľa vytvorí štruktúra, ktorá si pamätá, ako uživateľ odpovedal. Tým sa udržiavajú štatistiky správnych a nesprávnych odpovedí pre každú otázku, na základe ktorých je generované poradie otázok pri ďalšom priechode. Generátor poradia teda primárne vyberá tie otázky, na ktoré uživateľ odpovedal menší početkrát, sekundárne tie, na ktoré odpovedal najviackrát nesprávne. Generátor môže pri určovaní poradia využiť aj to, ako odpovedali iní uživatelia.

Pri odpovedaní uživateľ vyberá jednu alebo viac správnych odpovedí (pri otázke/odpovedníku môže byť špecifikované, koľko odpovedí je správnych). Nie je možné otázku preskočiť (???). Priechod odpovedníku sa priebežne ukladá, preto môže uživateľ odpovedanie kebykoľkve prerušiť a pokračovať neskôr bez toho, aby sa mu stratili štatistiky o priechode. 

### Štatistiky

(Skryté/verejné? Využité iba na generovanie poradia otázok, či si ich môžu prezerať aj uživatelia?) Pre vybraný odpovedník zobrazíme štatistiky, teda ako uživatelia odpovedajú na otázky, z čoho vieme určiť ich náročnosť. Uživateľ má možnosť zobraziť si štatistiky svojich priechodov, a teda kontrolovať svoje zlepšovanie (napríklad na aké percento otázok už zvládol odpovedať aspoň 5-krát/50%-krát správne?)

### Autentizácia

(Prebieha jedine pomocou cookies?) Existuje databáza uživateľov, jedine autentizovaní uživatelia majú právo upravovať odpovedníky. Všetci môžu odpovedať na odpovedníky, jedine autentizovaným uživateľom sa ukladajú štatistiky (existuje "guest account", štatistiky neautentizovaných uživateľov?). Autentizácia pomocou UČO (heslo?).

## Použité technologie

* uživatelské rozhranní
   *  v [ReactJS](https://facebook.github.io/react/)
   * server bude poskytovat pouze API (XML?json?)

__todo__