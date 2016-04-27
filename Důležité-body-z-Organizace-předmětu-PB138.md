* [Organizace předmětu PB138 v IS](https://is.muni.cz/auth/el/1433/jaro2016/PB138/op/Hodnoceni_vyuky_a_organizace_projektu.html)

## Hodnocení

* _vlastní řešení_ (18 bodů) – jak byl projekt vyřešen, jestli byly použity adekvátní prostředky a zdali bylo dodrženy všechny požadavky zadání;
* _obhajoba_ (8 bodů) – jak pečlivě byla obhajova připravena a provedena;
* _dokumentace_ (8 bodů) – kvalita dokumentace k projektu, popisu a wiki stránek projektu a zpráv jednotlivých řešitelů;
* _řízení a organizace projektu_ (14 bodů) – jak kvalitně byl vývojový proces organizován; jde zejména o harmonogram a dodržení kontrolních bodů (za každý kontrolní bod náleží tři body), jestli byly správně a účelně používány podpůrné nástroje (Git, Github/Gitlab), apod.

## Realizace

* Maximální využití technologií: XPath, XQuery, nativní XML databáze, XSLT transformace, případně SOAP, REST využívající XML, atd.
* Pro každé XML musí existovat schéma.
* Všechny projekty musí mít webové nebo desktopové rozhraní (nebo obě), případně ještě rozhraní na příkazovém řádku.
* Pokud je někde požadováno generování tiskového výstupu, postačí vytvoření souboru ve formátu PDF nebo XHTML (nejlépe pomocí příslušné XSLT šablony).
* Výsledkem projektu je nejen plná GitHub/GitLab repository zdrojových kódů a wiki stránky, ale i binární distribuce (spustitelný kód, .jar, .war archív apod.).

## Kontrolní body

Pro kontrolu průběhu řešení projektů jsou stanoveny tři kontrolní body:

* __Zadání projektů__ – všichni studenti vybraný a založený projekt na GH, alespoň jednou aktivně použitou repozitory zdrojových kódů v GH (proveden aspoň jeden commit) a zveřejněnou první verzi wiki stránek projektu. Taktéž se ověřuje základní rozdělení rolí při řešení projektu, což musí být zřetelně rozepsáno na wiki a všichni řešitelé musejí být v projektu na GH vedeni jako vývojáři. Do projektu na GH je třeba jako "vývojáře" přidat i zadavatele projektu a přednášející (Tomáš Pitner, https://github.com/tpitner, https://gitlab.com/u/tpitner, Luděk Bártek, https://github.com/ludekbartek, Adam Rambousek https://github.com/rambousek). __Termín: 29. dubna 2016__
* __Zahájení řešení__ - tento kontrolní bod ověřuje, že tým už na projektu začal pracovat. Musí být hotový alespoň základní návrh aplikace a tento návrh musí být zdokumentován a zveřejněn na www stránkách projektu, pro něž lze využít integrovanou platformu na GH: https://pages.github.com/. __Termín: 13. května 2016__
* __Finalizace vývoje__ - tento kontrolní bod ověřuje, že tým dokončil hlavní vývoj a že probíhá už pouze ladění, odstraňování chyb a implementace různých pomocných funkcí a vylepšení. __Termín pro splnění těchto podmínek je 72 hodin před obhajobou projektu.__ Splnění se kontroluje při obhajobě.
* 

## Dokumentace

* Každý projekt musí mít vhodně zpracovanou dokumentaci, volně dostupnou na wiki stránkách projektu.
* Každý řešitel navíc samostatně vypracuje závěrečnou zprávu o svém podílu na řešení projektu v rozsahu cca jedné stránky.
* Za dokumentaci se považují také dobře komentované zdrojové kódy.
* Pokud je výstupem projektu nějaké obecně použitelné API, musí být dokumentováno pomocí systému JavaDoc.
* Závěrečné zprávy k projektu musí být primárně ve formátu DocBook, z něhož se potom generuje např. HTML nebo PDF, odkazovaný z webu projektu.

## Obhajoba

* 20 minut včetně dotazů i diskuse (vlastní prezentace by neměla přesáhnout 15 minut)
* Vedoucí týmu na začátku představí zadání projektu, řešitelský tým a stručně shrne dosažené výsledky. Poté vystoupí každý člen týmu s představením své části projektu, uvede použité technologie a nastíní architekturu své části systému.
* Na závěr proběhne diskuse.
* Součástí obhajoby by měla být elektronická prezentace výsledků (slidy, ukázky přístupné na síti, notebooku apod.).
* Před obhajobou projektu musí být na www stránky projektu umístěny aktuální informace, finální verze programové části, dokumentace a zprávy k projektům.
* Na stránkách nesmí chybět ani všechny použité knihovny a jiné nástroje, které jsou potřebné pro překlad či používání nástroje. Samozřejmě není nutné přidávat instalační balíky s JDK nebo JRE.
