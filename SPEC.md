# Specifikace: galerie a přechody mezi stránkami

Tento dokument shrnuje požadavky, přijatá rozhodnutí a známé nedokončené části projektu. Plán práce je v souboru [PLAN.md](PLAN.md).

## 1. Rozsah a omezení

| ID | Téma | Požadavek / rozhodnutí |
| --- | --- | --- |
| C1 | JavaScript | Stránky jsou statické HTML a CSS; běhový JavaScript se nepoužívá. |
| C2 | Stránky s přechody | Přechodů se účastní galerie a stránky v `view/`. |
| C3 | Úvodní stránka | `index.html` obsahuje samostatný responzivní 3D carousel; jeho karty vedou do galerie. |
| C4 | Mobilní zobrazení | Při šířce do 700 px se na úvodní stránce používá pozadí `assets/ha1.png`. |

## 2. Struktura obsahu a cesty

| ID | Téma | Požadavek / současný stav |
| --- | --- | --- |
| IA1 | Galerie | `gallery.html` zobrazuje miniatury a jejich odkazy vedou do `view/`. |
| IA2 | Stránky detailu | Stránky `view/1.html` až `view/12.html` jsou vytvořené a používají relativní cesty. |
| IA3 | Počet položek | Galerie nyní obsahuje 15 položek. Detailní stránky 13–15 chybí; je třeba doplnit stránky, nebo upravit galerii. |
| IA4 | Miniatura a odkaz | `src` obrázku určuje miniaturu, `href` odkazuje na HTML stránku detailu. |
| IA5 | Sdílené styly | Stránky používají společný `style.css`; stránky v `view/` načítají stylesheet přes `../style.css`. |

## 3. Struktura stránky detailu

| ID | Téma | Požadavek / rozhodnutí |
| --- | --- | --- |
| V1 | Jazyk dokumentu | Stránky deklarují `lang="en"`; lokalizace samotného webového rozhraní není součástí tohoto dokumentačního úkolu. |
| V2 | Název stránky | Název odpovídá vzoru `Gallery — {N} · Carousel 3D`. |
| V3 | Meta tag | Galerie a stránky detailu obsahují `<meta name="view-transition" content="same-origin" />`. |
| V4 | Navigace zpět | Stránka detailu obsahuje skutečný odkaz zpět do `../gallery.html` s přístupným popisem. |
| V5 | Hlavní obsah | Fotografie je v prvku `<main>` a používá společné třídy `.viewer`, `.viewer__figure` a `.viewer__img`. |
| V6 | Velikost fotografie | Obrázek respektuje rozměry viewportu, používá `object-fit: contain` a nezkresluje poměr stran. |

## 4. Přechody mezi dokumenty

| ID | Téma | Požadavek / rozhodnutí |
| --- | --- | --- |
| VT1 | Aktivace | Ve společném CSS je `@view-transition { navigation: auto; }`. |
| VT2 | Přechod stránky | Pseudo-elementy kořenového dokumentu používají délku animace 300 ms a funkci `ease-in-out`. |
| VT3 | Sdílený obrázek | CSS přiřazuje shodná jména `gallery-1` až `gallery-12` miniaturám a odpovídajícím obrázkům v detailu. |
| VT4 | Omezení pohybu | Při `prefers-reduced-motion: reduce` se animace téměř vypne a pojmenované přechody obrázků se odstraní. |
| VT5 | Záložní chování | Pokud prohlížeč API nepodporuje, navigace funguje standardně bez animace. |

## 5. Přístupnost a responzivita

- Obrázky mají alternativní text a odkazy lze ovládat jako standardní HTML odkazy.
- Odkazy v galerii a tlačítko návratu mají viditelný stav `:focus-visible`.
- Responzivní pravidla carouselu upravují rozměry karet a rámečku pro menší obrazovky.
- Respektují se systémové preference omezení pohybu.
- Ověřit, že na šířce telefonu nevzniká vodorovné přetékání stránky.

## 6. Prohlížeče a nasazení

- View Transitions jsou progresivní vylepšení; dostupnost animací závisí na podpoře prohlížeče.
- Pro ověření navigačních přechodů se doporučuje spouštět stránky přes lokální HTTP server, nikoli pouze přes `file://`.
- Odkazy na stránky a obrázky musí zůstat relativní, aby fungovaly v kořenové složce i v podadresáři statického hostingu.
- Před nasazením ověřit cestu galerie → detail → zpět a zkontrolovat cíle všech položek.

## 7. Kritéria přijetí

- Všechny položky galerie mají existující cílové stránky, případně je jejich absence jasně vyřešena úpravou obsahu.
- Každá stránka detailu načítá správnou fotografii a obsahuje funkční odkaz zpět.
- Jména sdílených přechodů souhlasí mezi miniaturou a detailem.
- Uživatelé s preferencí omezeného pohybu nejsou vystaveni dekorativním animacím.
- Web zůstává funkční bez JavaScriptu a bez podpory View Transitions API.
- Mobilní úvodní stránka používá `assets/ha1.png` a její obsah se vejde do viewportu.

## 8. Dokumentace

- `readme.md` popisuje spuštění, stránky, strukturu a známý rozsah galerie.
- `PLAN.md` uvádí stav implementace a zbývající ověření.

## Odkazy

- [MDN: View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
- [Chrome: přechody mezi dokumenty](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document)
