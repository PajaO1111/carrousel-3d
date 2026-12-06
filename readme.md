# 3D galerie fotografií

Statická webová galerie s animovaným 3D carousel-em, přehledem fotografií a stránkami pro jejich detailní zobrazení. Projekt používá HTML a CSS; běh webu nevyžaduje JavaScript ani instalaci závislostí.

## Funkce

- Úvodní stránka zobrazuje automaticky rotující 3D carousel.
- Carousel je umístěn v samostatném rámečku a přizpůsobuje se velikosti okna.
- Na menších obrazovkách se používá pozadí `assets/ha1.png`.
- Galerie nabízí mřížku fotografií a odkaz na úvodní stránku.
- Detailní stránky používají přechody mezi dokumenty a pojmenované přechody obrázků v prohlížečích, které tuto funkci podporují.
- Při zapnutém omezení pohybu se dekorativní přechody vypnou.

## Spuštění

Projekt nevyžaduje sestavení. Otevřete `index.html` v prohlížeči nebo spusťte složku přes libovolný jednoduchý lokální HTTP server. HTTP server je vhodnější pro ověření navigačních přechodů; při otevření přes `file://` mohou být omezené.

## Stránky

| Soubor | Obsah |
| --- | --- |
| `index.html` | Úvodní stránka s 3D carouselem |
| `gallery.html` | Galerie fotografií |
| `view/1.html` až `view/12.html` | Detailní zobrazení fotografií |

Galerie v současnosti obsahuje 15 položek, ale detailní HTML stránky jsou vytvořené pouze pro položky 1–12. Odkazy na položky 13–15 proto zatím nemají odpovídající stránky v `view/`.

## Struktura projektu

```text
index.html       Úvodní stránka
gallery.html     Galerie
style.css        Společné styly a animace
view/            Detailní stránky fotografií
assets/          Fotografie, pozadí a ikony
PLAN.md          Plán implementace
SPEC.md          Specifikace a rozhodnutí
```

## Úprava obsahu

- Položky carouselu upravte v `index.html`. Hodnota `--quantity` u `.slider` musí odpovídat počtu prvků `.item`; jejich `--position` začíná jedničkou a postupně se zvyšuje.
- Miniatury a cílové odkazy upravte v `gallery.html`.
- Pro novou fotografii v detailním zobrazení vytvořte odpovídající `view/N.html`. Použijte stejnou strukturu jako v ostatních stránkách, relativní cesty k `style.css` a obrázku a shodný název přechodu v CSS, pokud má být přechod sdílený s miniaturou.
- Styly carouselu, responzivní pravidla, galerii a detailní zobrazení najdete v `style.css`.

## Technologie a kompatibilita

Projekt je tvořen statickým HTML a CSS. Písma ICA Rubrik a Poppins se načítají z externího CDN, takže jejich zobrazení závisí na připojení k internetu; prohlížeč použije náhradní systémové písmo, pokud se je nepodaří načíst.

Cross-document View Transitions jsou progresivní vylepšení. Animace se zobrazí jen v prohlížečích, které API podporují; jinde navigace funguje běžným způsobem.
