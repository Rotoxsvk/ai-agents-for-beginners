# Sprievodca oprávneniami v Business bankingu

Jednosúborová webová aplikácia (`index.html`), ktorá klientom zrozumiteľne vysvetľuje,
aké oprávnenia si môžu vybrať a nastaviť používateľom vo firemnom elektronickom
bankovníctve (Business banking).

Obsah vychádza z oficiálneho dokumentu Tatra banky „Pomôcka pre jednoduchú
konfiguráciu používateľských práv v aplikácii" (Business BankingTB).

## Čo aplikácia obsahuje

- **Konfigurátor** – hlavná časť: pridáte používateľov (meno, čo majú robiť,
  ako podpisovať, limit), aplikácia priebežne validuje konfiguráciu (chýbajúci
  administrátor, nesplniteľné spoločné podpisovanie, platby bez podpisujúceho…)
  a vygeneruje presnú maticu na zadanie do systému: profily práv, podpisové
  roly s členmi a podpisové pravidlá s limitmi, vrátane exportu do textu a tlače.
  rola a podpisové pravidlo, plus prehľad hlavných funkcionalít aplikácie
  (účty, platby, karty, žiadosti, administrácia).
- **Profily práv** – tabuľka piatich profilov predpripravených bankou
  (Všetko vrátane administrácie, Všetko okrem administrácie, Zadávanie platieb,
  Obraty a výpisy, Korporátne žiadosti) s rozpisom aktívnych/pasívnych práv
  pre bežné účty, kartové účty, ostatné produkty a administráciu.
- **Podpisovanie** – štyri predpripravené podpisové roly (Samostatne/Dvaja
  spoločne × všetko/platby) a interaktívny simulátor podpisového pravidla
  (suma, počet podpisov, limit) s vizualizáciou toku platby.
- **Sprievodca výberom** – dotazník (5 otázok), ktorý odporučí predpripravený
  profil práv aj podpisovú rolu pre konkrétnu osobu.
- **Modelový príklad** – ilustračná konfigurácia firmy s 5 používateľmi
  (majiteľ, 2 štatutári, 2 účtovníci) vrátane podpisových pravidiel.
- **Slovník a dobré praxe** – vysvetlenie pojmov a bezpečnostné odporúčania
  (princíp najmenších práv, princíp štyroch očí, revízia prístupov).

## Spustenie

Stačí otvoriť `index.html` v prehliadači — aplikácia nemá žiadne závislosti,
je plne offline, responzívna a podporuje svetlý aj tmavý režim.

## Upozornenie

Ide o nezávislú edukačnú pomôcku, nie o oficiálnu aplikáciu banky. Presné
a záväzné podmienky upravujú obchodné podmienky konkrétnej banky k službe
Business banking.
