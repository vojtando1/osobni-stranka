# Osobní stránka

Vytvořil jsem tuto jednostránkovou prezentaci v HTML a CSS. Představuji v ní
svoje projekty, dovednosti a kontakt. Rozvržení jsem navrhl jako responzivní
a styly jsem přizpůsobil systémovým nastavením barev, kontrastu, pohybu,
průhlednosti a vynucených barev.

## Odkazy

- **Moje nasazená stránka:** https://vojtando1.github.io/osobni-stranka/
- **Můj veřejný repozitář:** https://github.com/Vojtando1/osobni-stranka

## Spuštění lokálně

Pro spuštění nepotřebuji instalovat závislosti ani stránku sestavovat.
Repozitář si naklonuji a `index.html` otevřu v prohlížeči:

```sh
git clone https://github.com/Vojtando1/osobni-stranka.git
cd osobni-stranka
```

Hlavní obsah jsem vytvořil v `index.html`, styly jsem připravil v `style.css`
a ilustrace jsem uložil do složky `img/`. Výsledky kontroly přístupnosti jsem
zaznamenal v `ACCESSIBILITY.md`.

## Media rules

| Pravidlo | Co se mění | Ověření v DevTools |
| --- | --- | --- |
| Šířka viewportu: `36em`, `52em`, `72em` | Při širší obrazovce jsem navigaci uspořádal do řádku; šířku obsahu, mezery a velikost nadpisu jsem přizpůsobil dostupnému prostoru. | V režimu Responsive jsem měnil šířku přes jednotlivé breakpointy a ověřil, že obsah nepřetéká vodorovně. |
| `prefers-color-scheme: dark` | Tmavou paletu jsem nastavil pomocí barevných proměnných a `color-scheme`. | V panelu Rendering jsem emuloval `prefers-color-scheme: dark`. |
| `prefers-contrast: more` | Použil jsem kontrastní paletu, výrazné okraje a podtržení odkazů; pro kombinaci s tmavým režimem jsem připravil vlastní černobílé schéma. | V panelu Rendering jsem emuloval `prefers-contrast: more` a také tmavé barevné schéma. |
| `prefers-reduced-motion: reduce` | Vypnul jsem plynulé rolování a přechody. | V panelu Rendering jsem emuloval `prefers-reduced-motion: reduce`. |
| `prefers-reduced-transparency: reduce` | Nastavil jsem neprůhledné pozadí karet a vypnul rozostření. | V panelu Rendering jsem emuloval `prefers-reduced-transparency: reduce`. |
| `forced-colors: active` | Pro pozadí, text, odkazy, okraje a fokus jsem použil systémové barvy. | V panelu Rendering jsem emuloval `forced-colors: active`. |

Volby emulace jsem použil v Chromium DevTools v **More tools → Rendering**;
breakpointy jsem ověřil změnou šířky v režimu Responsive.
