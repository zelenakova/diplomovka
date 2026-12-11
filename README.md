Téma: Agentovo orientované prostredie pre modelovanie na SŠ

Meno: Ivana Zeleňáková

Vedúci práce: prof. RNDr. Ivan Kalaš, PhD.

Anotácia: Modelovanie prírodných a spoločenských javov hrá od 80-tych rokov až dodnes dôležitú úlohu v stredoškolskej informatike v mnohých západných krajinách. V českom a slovenskom vzdelávacom kontexte (na úrovni SŠ) si však nikdy nevyslúžilo zodpovedajúcu pozornosť, ani záujem výskumu v oblasti vyučovania informatiky. Táto práca sa preto zameria na oblasť školského modelovania pomocou agentovo orientovaného softvérového prostredia, v ktorom žiaci skúmajú javy typu dopravná situácia na diaľnici, život okolo mraveniska alebo dynamiku piesočných dún. Definujú k tomu jednoduché pravidlá správania a závislostí elementárneho prvku a pozorujú vývoj systému s tisícmi takýchto prvkov v čase, vznikajúce emergentné javy a pod.

Cieľ: Cieľom práce bude charakterizovať agentovo orientované modelovanie vo vzdelávacom kontexte, preskúmať niektoré jestvujúce prostredia a podobné prostredie s podporou masívnych paralelných procesov aj experimentálne implementovať. Ďalej navrhnúť z dôvodov overenia tohto prostredia vzdelávací obsah na 2 alebo 3 vyučovacie hodiny na SŠ a realizovať ich v reálnej školskej situácii. Zhodnotiť priebeh hodín, prácu žiakov, správanie svojho softvérového prostredia a vhodnosť pripraveného obsahu. Analyzovať, ako prípadne ďalej prostredie upraviť alebo rozšíriť.

<br>

Videoukážka: https://zelenakova.github.io/diplomovka/ukazka_aplikacie.mp4

Zdrojové kódy: https://github.com/zelenakova/agent-simulation

Aplikácia: https://agent-simulation-mauve.vercel.app/

Prezentácia: https://canva.link/uyi3xg97vopst1c

<br>

Plán práce

Hotové

•	Vytvoriť webové prostredie na agentové modelovanie a nasadiť ho na Vercel

•	Navrhnúť vlastný jazyk na zápis pravidiel agentov a prostredia

•	Implementovať lexer, parser a interpreter navrhnutého jazyka

•	Integrovať editor kódu CodeMirror a vizualizáciu simulácie pomocou PixiJS

•	Pripraviť štyri ukážkové modely: Ants, Forest Fire, Slime a Game of Life

•	Uskutočniť tri iterácie overovania a úprav prostredia

<br>

Najbližšie kroky

•	Vyhodnotiť pozorovania a spätnú väzbu z posledného overovania

•	Zdokumentovať konkrétne zmeny prostredia, jazyka a editora, ktoré vyplynuli z overovania

<br>

Ďalší plán

•	Dopísať kapitoly Metodika, Návrh softvéru, Implementácia, Výskum a Záver

•	Pokračovať v overovaní a vylepšovaní aplikácie 

•	Dokončiť a opraviť formálny opis syntaxe jazyka v EBNF

•	Formálne opísať sémantiku jazyka

•	Vyhodnotiť výskumné otázky a hypotézy

<br>

Použité knižnice a technológie

- https://pixijs.com/ - vykresľovanie simulácie
- https://codemirror.net/ - editor zdrojového kódu modelov
- https://www.typescriptlang.org/ - jazyk, v ktorom je aplikácia implementovaná
- https://vite.dev/ - nástroj na lokálny vývoj a zostavenie aplikácie

Aplikácia je nasadená na platforme Vercel - https://vercel.com/.


### Prvé overovanie

**Účastníci:** 9 gymnazistov s minimálnymi skúsenosťami s programovaním.

**Zameranie:**

- Orientácia v prostredí a ovládanie simulácie.
- Čítanie pripraveného kódu.
- Zmena parametrov modelov Ants a Forest Fire.

**Zistenia:**

- Niektorí žiaci po načítaní programu očakávali automatické spustenie simulácie.
- Žiaci uvádzali, že pripravenému kódu rozumejú, ale podobný program by samostatne nenapísali. Išlo o ich vlastné hodnotenie.
- Žiaci navrhli doplnenie tlačidiel undo, redo a obnovenie pôvodného kódu.

**Následné úpravy:**

- Presunutie tlačidla „Načítať program“ bližšie ku kódu.
- Doplnenie pomocníka so syntaxou jazyka, vstavanými funkciami a premennými.
- Pridanie tlačidiel undo, redo a obnovenie pôvodného kódu.
- Automatické zachovanie odsadenia pri prechode na nový riadok.
- Úprava zápisu konštrukcie `ask` s cieľom jasnejšie vyjadriť poradie vykonávania operácií. Táto zmena vychádzala z vlastného posúdenia návrhu.
- Zjednodušenie kódu modelov Forest Fire a Game of Life: namiesto ukladania nasledujúceho stavu si políčka najskôr uložia počet susedov a následne aktualizujú svoj stav. Aj táto zmena vychádzala z vlastného posúdenia kódu.

### Druhé overovanie

**Účastníci:** 5 vysokoškolských študentov. Išlo o doplnkové overovanie mimo cieľovej skupiny stredoškolákov.

**Zameranie:**

- Rozsiahlejšie úpravy pravidiel pripravených modelov.
- Práca s editorom pri čítaní a úprave dlhšieho kódu.
- Možnosti jazyka pri rozširovaní modelov.

**Aktivity:**

- Rozšírenie modelu Ants o prieskumníkov, úmrtie mravcov a obnovovanie potravy.
- Úprava modelu Game of Life na varianty HighLife a Seeds.
- Účastníci sa v dostupnom čase dostali po variant Seeds. Plánované úlohy Brian’s Brain a tvorba vlastného modelu epidémie sa neuskutočnili.

**Zistenia a podnety:**

- Objavili sa pripomienky k veľkosti a prehľadnosti editora kódu.
- Vyplynuli podnety na doplnenie čísel riadkov, farebného zvýrazňovania a zobrazenia editora na celú obrazovku.
- Objavila sa potreba podporiť skrátené priradenia, napríklad `+=` a `-=`.
- Ako ďalšia podpora pri čítaní modelov bolo navrhnuté doplnenie krátkych vysvetľujúcich komentárov.

**Následné úpravy:**

- Doplnenie skrátených priradení, napríklad `+=` a `-=`.
- Nahradenie pôvodného textového poľa editorom CodeMirror.
- Doplnenie čísel riadkov a farebného zvýrazňovania kódu.
- Zväčšenie editora a pridanie možnosti zobrazenia na celú obrazovku.
- Doplnenie krátkych vysvetľujúcich komentárov do ukážkových modelov.
