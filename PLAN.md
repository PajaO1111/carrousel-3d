# Plán: přechody mezi stránkami galerie

Tento dokument popisuje cílové řešení přechodů mezi mřížkou galerie a detailním zobrazením fotografií. Přechody mezi dokumenty využívají View Transitions API v CSS, bez JavaScriptu.

## Cíl

- Kliknutí na miniaturu v `gallery.html` otevře vlastní HTML stránku s fotografií.
- Při přechodu z galerie do detailu a zpět se na podporovaných prohlížečích vykreslí animace.
- V prohlížečích bez podpory API zůstane běžná navigace funkční.

## Architektura

| Součást | Účel |
| --- | --- |
| `index.html` | Úvodní stránka s responzivním 3D carouselem |
| `gallery.html` | Mřížka miniatur odkazujících na detailní stránky |
| `view/N.html` | Samostatná HTML stránka s jednou fotografií a odkazem zpět |
| `style.css` | Společné styly, responzivní rozvržení a konfigurace přechodů |

Všechny cesty jsou relativní, aby projekt fungoval při lokálním spuštění i po nasazení do podadresáře statického hostingu.

## Současný stav

- Detailní stránky `view/1.html` až `view/12.html` jsou vytvořené.
- Galerie obsahuje 15 položek a míří na `view/1.html` až `view/15.html`. Stránky 13–15 zatím chybí a je nutné je doplnit, nebo odpovídající položky z galerie odstranit.
- Pojmenované přechody jsou v CSS definované pro položky 1–12.
- Úvodní carousel je samostatně orámovaný, přizpůsobuje se velikosti obrazovky a na telefonech používá pozadí `assets/ha1.png`.

## Kroky a stav

### 1. Detailní stránky

- [x] Vytvořit samostatné HTML stránky pro fotografie 1–12.
- [x] Použít na všech stránkách společnou strukturu, sdílený `style.css` a relativní cestu k obrázku.
- [x] Přidat odkaz zpět do galerie a sémantický hlavní obsah.
- [ ] Doplnit nebo odebrat položky 13–15 tak, aby každá miniatura vedla na existující detail.

### 2. Odkazy galerie

- [x] Miniatury odkazují na HTML stránky v `view/`, nikoli přímo na soubory obrázků.
- [ ] Ověřit a opravit cíle posledních tří položek galerie.

### 3. View Transitions

- [x] Zapnout navigační přechody pomocí `@view-transition { navigation: auto; }` ve společném CSS.
- [x] Přidat meta tag `view-transition` do galerie a detailních stránek.
- [x] Nastavit animaci kořenového dokumentu s délkou 300 ms a funkcí `ease-in-out`.
- [x] Pojmenovat sdílené přechody miniatur a velkých obrázků pro položky 1–12.
- [x] Respektovat preferenci omezeného pohybu.

### 4. Ověření a nasazení

- [ ] Otestovat navigaci galerie → detail → galerie přes lokální HTTP server.
- [ ] Ověřit chování v aktuálním prohlížeči Chromium a potvrdit běžnou navigaci jako záložní chování.
- [ ] Po nasazení ověřit relativní cesty a navigaci tam i zpět.
- [ ] Ověřit odkazy všech 15 položek a doplnit chybějící detailní stránky.

## Kritéria dokončení

- Každá položka galerie vede na existující HTML stránku.
- Každá detailní stránka načte správný obrázek a obsahuje funkční návratový odkaz.
- Pojmenované přechody odpovídají mezi miniaturou a příslušným detailem.
- Omezení pohybu vypne dekorativní animace.
- Projekt zůstává použitelný bez View Transitions API a bez JavaScriptu.

## Odkazy

- [MDN: View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
- [Chrome: přechody mezi dokumenty](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document)
