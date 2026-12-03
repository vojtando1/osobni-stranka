# Osobní stránka

Základní kostra osobní webové stránky v HTML a CSS.

## Spuštění

Otevřete soubor `index.html` v prohlížeči.

## Úpravy

V `index.html` nahraďte texty `TODO` vlastními informacemi. Vzhled stránky
upravujte v `style.css`. Pokyny k přístupnosti a její vyhodnocení jsou v
`ACCESSIBILITY.md`.

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna | Tři zlomové body upravují šířku obsahu a navigaci skládají pod sebe na úzkých displejích, aby stránka zůstala čitelná bez vodorovného posuvníku. |
| Tmavý režim | `prefers-color-scheme` přepíná barevné proměnné a `color-scheme`, takže obsah i systémové ovládací prvky odpovídají tmavému prostředí. |
| Vyšší kontrast | `prefers-contrast` používá černobílou paletu, výrazné okraje a podtržené odkazy bez obrázků a přechodů v pozadí. |
| Omezený pohyb | `prefers-reduced-motion` vypne plynulé rolování, přechody a pohyb karet, aby stránka respektovala nastavení uživatele. |
| Omezená průhlednost | `prefers-reduced-transparency` odstraní průhlednost a rozostření karet a nahradí je plnou barvou. |
| Vynucené barvy | `forced-colors` přepne karty, okraje, odkazy a fokus na systémové barvy, aby zůstaly viditelné ve vysokém kontrastu. |

Kombinace tmavého režimu a vyššího kontrastu má samostatné černobílé schéma.
