# V26 · Štart chôdze pri hlavnom vstupe

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-interior-walk-entry-v26  
Author: Master Chat Orchestrator  
Prepared: 2026-12-02, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/00_handout.md`  
Restoration readiness: PASS for handoff and local revalidation

## Cieľ a rozsah

Po otvorení novej odvodeniny v Blenderi sa má dať začať Walk Navigation tesne za prahom hlavného vstupu, vo výške očí a s pohľadom do chodby. Michal má mať pred sebou voľný prvý krok dovnútra. V23 pomenovala štart v obývačke ako obmedzenie a V25 potvrdila, že trasy do kúpeľne, B1 a na galériu fungujú. V26 rieši vstupný bod prehliadky.

Rozsah pokrýva uloženú polohu 3D pohľadu pri otvorení a najviac jednu pomenovanú kameru ako opakovateľný vstupný bod, ak ju plán zdôvodní. Zachovaj existujúcu scénovú renderovaciu kameru `Záber 07 | Obývačka a krb`, marker snímky 181 a ostatné markery. Úprava schodov, geometrie, materiálov, svetiel, ďalších izieb a exteriéru patrí mimo V26. Preferencie Blenderu a Git sú v réžii Michala.

## Východisko a pracovná cesta

| Položka | Referencia |
|---|---|
| Zdroj V25 | `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend`, 288 973 485 B, SHA-256 `294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a` podľa uzávierky V25 |
| Studené otvorenie V25 | 1 076 objektov, 20 kolekcií, nula externých knižníc. `01_report_03.md`, SHA-256 `148472f0963d63b5d7ce266482b7e24a0c910b882cbdf6c260a42703cd1e8fb0`. |
| Cieľ V26 | `work/v26/kysucka_chata_interier_walk_vstup_v26.blend`. V25 slúži ako priamy obnovovací bod pre V26. |
| Projekt a AP | Projektový HEAD v uzávierke V25 `3857e55f7b70fd4b6a0f40174457375f39e9eb57`. Posledný doložený AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Over ich pri otvorení celku. |
| Predchádzajúca uzávierka | `projects/kysucka_moderna_chata/00/25-bathroom-walk-transfer-v25/01_closure.md`. Master vychádza z kópie uzávierky, ktorú Michal dodal v chate. V uzávierke je zachytené jeho „PASS asi“. |

Ak uzávierka V25 ešte chýba v Meta, pri obnove použi dodanú kópiu a over presný zdrojový súbor aj doložený report, pokiaľ je dostupný. Verejný stav vetiev pri príprave handoutu nebol priamo overený. Verejná Git rovnosť nie je podmienka výberu V26. V23 zostáva historickou obnovou pred prenosom kúpeľne. Vizuálne prijatie kúpeľne z V24 a V25 je doložené, písomná uzávierka V22 je samostatná položka.

## Prvá plánovacia výmena

Obnov aktuálny kontext z koreňa projektu, jeho `AGENTS.md`, pripnutého AP a uzávierok. Do `00_notes.md` zaznamenaj `Handout Revalidation Record`. Over fyzický koreň, povolený spôsob práce s Blenderom, presný hash V25, aktuálnu polohu hlavného vstupu, uložený stav pracovného priestoru, kameru a markery. Stav pri uzávierke V25 bol bez aktívneho Workera a bez aktívnej mutácie. Pri obnove potvrď aktuálny stav a chráň prípadnú otvorenú, neuloženú prácu.

Prvú výmenu adresuj fresh Plannerovi `01/01` v natívnom Plan Mode s prístupom na čítanie. Prompt aj report sú v angličtine. Štandardný report začína `### Report for ORCHESTRATOR_CHAT`. Model vyberá Michal, odporúčam Medium. Pred realizáciou predlož jeden plán a vydaj samostatný grant až po jeho prijatí. Lokálna obnova má určiť, kto uloží presný report, podľa schopností klienta.

Plán musí zodpovedať tri otázky.

1. Kde presne je hlavný vstup, podlaha a voľný priestor pre prvý krok? Z čoho v scéne vychádza poloha, výška očí a smer pohľadu?
2. Ako sa po studenom otvorení obnoví štartovacia poloha 3D pohľadu pri zachovaní hlavnej renderovacej kamery a markerov? Je jedna pomenovaná kamera potrebná na opakovaný návrat k vstupu?
3. Ako overiť skutočný štart chôdze v bežnom okne Blenderu aj rozsah zapísaných zmien? Ak lokálny Worker nemá GUI prístup, dohodni, že chôdzu pred uzávierkou skúsi Michal.

## Kritériá prijatia

- **Presný súbor.** Nová odvodenina sa otvorí v novom procese. Zaznamenaj jej cestu, bajty, SHA-256, aktívny pracovný priestor a skutočnú polohu 3D pohľadu. Over hash pôvodnej V25 pred operáciou aj po nej.
- **Štart a prvý krok.** Po otvorení vidno chodbu zvnútra od hlavného vstupu. Michal spustí Walk Navigation a spraví prvý krok dovnútra bez kolízie so stenou, dverami alebo zárubňou. Krátkym prechodom do obývačky a kúpeľne potvrdí, že štart slúži prehliadke.
- **Zachovanie V25.** Porovnanie po studenom otvorení potvrdí pôvodnú renderovaciu kameru aj markery, geometriu a materiálové priradenia vrátane piatich slotov kúpeľne a prítomnosť oboch vnútorných schodísk. Výpis preukáže povolené zmeny uloženého 3D pohľadu a prípadnej jednej novej kamery. Over aj zachovanie nastavení modifikátorov pre viewport a hash súboru preferencií.

Po akceptácii Orchestrátorka celku zapíše `01_closure.md` s výsledným hashom, dôkazom studeného otvorenia, Michalovým prijatím a obnovovacou cestou. Handout je poradný podklad pre obnovu kontextu. Oprávnenie na zápis scény určuje až realizačný grant.

## Životný cyklus a mapa behov

Handout je do otvorenia celku predbežný. Po otvorení sa zmrazí a Orchestrátorka V26 uvedie odkaz v `00_notes.md`. Michal spravuje jeho archiváciu v Meta. Výslednú odvodeninu zachovaj počas využívania v ďalších celkoch. Priebežné technické doklady môže Orchestrátorka navrhnúť na upratanie po uzávierke a zapísaní dôkazov potrebných na obnovu. Odstránenie schvaľuje Michal.

```text
Run entry: 26 | kysucka-moderna-chata-interior-walk-entry-v26 | provisional | depends on: kysucka-moderna-chata-bathroom-walk-transfer-v25 | handout: projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/00_handout.md | evidence: V25 walk accepted; V23 documented the living-room start, so V26 scopes one verified entry-hall walk start while preserving the render camera
```
