# Activity čítačka kartičiek

Jednoduchá webová aplikácia na rozpoznávanie textov na kartičkách spoločenskej hry **Activity**. Je navrhnutá tak, aby sa dala pohodlne používať najmä na mobilnom telefóne a aby ju zvládli ovládať aj deti.

**Vyskúšať aplikáciu:** [https://dano-g.github.io/Activity-reader/](https://dano-g.github.io/Activity-reader/)

## Na čo slúži

Aplikácia pomáha prečítať názvy na kartičkách Activity:

1. Kartičku odfotíte fotoaparátom telefónu alebo vyberiete fotografiu z galérie.
2. Na fotografii nastavíte žltý rámček tak, aby pokrýval oblasť s názvami.
3. Aplikácia rozpozná texty a zobrazí ich v zozname.
4. Ťuknutím na tlačidlo prehrávania si môžete jednotlivé názvy vypočuť pomocou hlasového čítania v telefóne.

Rozpoznané názvy je možné pred prečítaním upraviť.

## Súkromie a spracovanie údajov

**Fotografie kartičiek ani rozpoznaný text aplikácia neodosiela na vlastný server.** Fotografia sa načíta v prehliadači, vybraná oblasť sa spracuje cez HTML canvas a OCR rozpoznávanie vykonáva Tesseract.js v zariadení používateľa.

Pri prvom použití OCR aplikácia dynamicky načíta knižnicu Tesseract.js z CDN `cdn.jsdelivr.net`. Tesseract.js následne potrebuje aj príslušné OCR súbory a jazykové dáta (v aplikácii sa používajú jazyky `slk+ces`). Na ich stiahnutie je potrebné internetové pripojenie. 

Hlasové čítanie používa vstavané rozhranie prehliadača `SpeechSynthesis` a dostupné hlasy v telefóne. Aplikácia neodosiela text na externú službu hlasového čítania.

Service Worker ukladá do vyrovnávacej pamäte statické súbory aplikácie z jej vlastnej webovej adresy, aby sa aplikácia načítavala rýchlejšie a jej základná časť bola dostupná aj bez pripojenia. **Samotné OCR však pri prvom načítaní knižnice a jazykových dát potrebuje internet.**

Aplikácia v aktuálnom zdrojovom kóde nepoužíva analytiku, reklamné skripty, prihlasovanie ani vlastný backend.

## Technológie

- **HTML, CSS a JavaScript** – používateľské rozhranie a logika aplikácie.
- **Tesseract.js 5** – OCR rozpoznávanie textu v prehliadači.
- **Jazykové dáta `slk+ces`** – slovenské a české rozpoznávanie.
- **HTML Canvas** – orezanie vybranej oblasti fotografie a príprava obrazu (odtiene sivej a zvýšenie kontrastu).
- **Web Speech API (`SpeechSynthesis`)** – hlasové čítanie názvov pomocou hlasov dostupných v zariadení.
- **Media capture cez HTML file input** – na podporovaných mobiloch umožňuje otvoriť fotoaparát zariadenia; dostupné ovládanie zaostrenia a priblíženia závisí od telefónu a prehliadača.
- **PWA manifest a Service Worker** – možnosť pridať aplikáciu na plochu a ukladať statické súbory do cache.

## Spustenie a nasadenie

Aplikácia je statická – nepotrebuje databázu ani serverovú aplikáciu.

## Štruktúra projektu

- `index.html` – celé používateľské rozhranie, štýly a aplikačný JavaScript vrátane OCR a hlasového čítania.
- `manifest.webmanifest` – názov, ikony a nastavenia PWA.
- `sw.js` – Service Worker a cache statických súborov aplikácie.
- `icon-192.png`, `icon-512.png` – ikony aplikácie.

## Používanie, úpravy a licencia

Vytvorené ako jednoduchá pomôcka na čítanie kartičiek hry Activity pre deti, ktoré nevedia čítať.
