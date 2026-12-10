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
