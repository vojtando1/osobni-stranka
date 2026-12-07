# Osobní stránka

Jednostránkové portfolio Vojtěcha Uhlíka vytvořené v HTML a CSS. Představuje
autora, jeho projekty, dovednosti a kontakt. Rozvržení je responzivní a styly
respektují systémová nastavení barev, kontrastu, pohybu, průhlednosti a
vynucených barev.

## Odkazy

- **Nasazená stránka:** https://vojtando1.github.io/osobni-stranka/
- **Veřejný repozitář:** https://github.com/Vojtando1/osobni-stranka

## Spuštění lokálně

Stránka nevyžaduje instalaci závislostí ani sestavení. Klonujte repozitář a
otevřete `index.html` v prohlížeči:

```sh
git clone https://github.com/Vojtando1/osobni-stranka.git
cd osobni-stranka
```

Hlavní obsah je v `index.html`, styly v `style.css` a ilustrace ve složce
`img/`. Výsledky kontroly přístupnosti jsou popsány v `ACCESSIBILITY.md`.

## Media rules

| Pravidlo | Co se mění | Ověření v DevTools |
| --- | --- | --- |
| Šířka viewportu: `36em`, `52em`, `72em` | Navigace se na širší obrazovce řadí do řádku; šířka obsahu, mezery a velikost nadpisu se přizpůsobují dostupnému prostoru. | V režimu Responsive měňte šířku přes jednotlivé breakpointy a ověřte, že obsah nepřetéká vodorovně. |
| `prefers-color-scheme: dark` | Přepne barevné proměnné a `color-scheme` do tmavé palety. | V panelu Rendering emulujte `prefers-color-scheme: dark`. |
| `prefers-contrast: more` | Použije kontrastní paletu, výrazné okraje a podtržení odkazů; kombinace s tmavým režimem má vlastní černobílé schéma. | V panelu Rendering emulujte `prefers-contrast: more`, případně také tmavé barevné schéma. |
| `prefers-reduced-motion: reduce` | Vypne plynulé rolování a přechody. | V panelu Rendering emulujte `prefers-reduced-motion: reduce`. |
| `prefers-reduced-transparency: reduce` | Karty dostanou neprůhledné pozadí a vypne se rozostření. | V panelu Rendering emulujte `prefers-reduced-transparency: reduce`. |
| `forced-colors: active` | Použije systémové barvy pro pozadí, text, odkazy, okraje a fokus. | V panelu Rendering emulujte `forced-colors: active`. |

Volby emulace jsou dostupné v Chromium DevTools v **More tools → Rendering**;
breakpointy ověřte změnou šířky v režimu Responsive.
