# Zpráva o přístupnosti

Posouzení se týká této jednostránkové osobní prezentace. Kritéria níže jsem
zkontroloval podle HTML/CSS a v integrovaném prohlížeči. Nejde o nezávislou
certifikaci: Lighthouse poskytl výsledek pro nasazenou stránku, ale WAVE report
se nedočetl a W3C Nu Validator neposkytl výsledek. Čtečka NVDA/VoiceOver nebyla
spuštěna.

## Výsledky kontrol

| Kontrola | Před opravami | Aktuální výsledek |
| --- | --- | --- |
| Lighthouse (Accessibility) | Není zaznamenán | 95/100 na nasazené stránce při mobilním auditu 8. 12. 2026; audit označil nedostatečný kontrast. Po lokální opravě popisku tabulky zatím nebyl audit znovu spuštěn. [Zpráva PageSpeed Insights](https://pagespeed.web.dev/analysis/https-vojtando1-github-io-osobni-stranka/aa6y899svt0z99qvhv1pc4?form_factor=mobile) |
| WAVE (Errors a Contrast Errors) | Není zaznamenán | Stránka WAVE se otevřela, ale souhrn zůstal ve stavu načítání a místo počtů zobrazoval „?“; výsledek proto nelze poctivě vyhodnotit. [Otevřít WAVE report](https://wave.webaim.org/report#/https://vojtando1.github.io/osobni-stranka/) |
| W3C Nu Validator | Bez strojově čitelného výsledku | W3C Nu Validator v tomto běhu vrátil 403 a alternativní validator.nu 502; vzdálenou validaci se nepodařilo dokončit. HTML bylo zkontrolováno ručně, ale to nenahrazuje výsledek validátoru. |
| Klávesnice | Tab prochází přeskočovací odkaz, navigaci a odkazy v obsahu; fokus je viditelný | Stejný průchod po opravách, bez pasti fokusu |
| Reflow a textové rozestupy | Při šířce 320 CSS px bez vodorovného přetékání | Po aplikaci rozestupů WCAG bez přetékání a ořezu |

Průchod klávesnicí a změny velikosti/rozestupů byly ověřeny v prohlížeči.
NVDA/VoiceOver nebyly spuštěny; odečet úvodu a tabulky proto čeká na ruční
ověření čtečkou obrazovky. Šířka 320 CSS px ověřuje reflow odpovídající 400 %
zvětšení při výchozí šířce 1280 CSS px. Lighthouse byl spuštěn a WAVE report
otevřen pro nasazenou adresu; její obsah nemusí odpovídat právě upravovaným
lokálním souborům. Výsledky po nasazení oprav je potřeba znovu ověřit.

## Nálezy a opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Barva odkazů měla nedostatečný kontrast vůči světlému pozadí | Kontrola barev v historii CSS | `24bf46f` – tmavší barva odkazu | 1.4.3 |
| Dva projektové články obsahovaly prázdné nadpisy a popisy | Kontrola osnovy nadpisů a obsahu HTML | `66f79e5` – prázdné články nahradil skutečný obsah | 2.4.6 |
| Popisek tabulky byl pouze zástupný text | Kontrola přístupného názvu tabulky | `a1ced29` – doplněn popisný popisek | 1.3.1 |
| Lighthouse na nasazené stránce hlásil problém s kontrastem | Mobilní report PageSpeed Insights; v lokálním náhledu byl ověřen kontrast popisku tabulky | Lokálně přidáno explicitní tmavé pozadí popisku; naměřený kontrast textu je nyní 11,54:1. Lighthouse po této změně zatím nebyl znovu spuštěn. | 1.4.3 |
| Text motta měl kontrast 3,83:1 | Výpočet kontrastu textu a pozadí | `710e9f2` – odstín `--muted` změněn; motto nyní 5,01:1 | 1.4.3 |
| Nadpis a popisek dovedností měly v tmavém režimu kontrast 1,31:1 | Emulace tmavého barevného schématu a výpočet kontrastu | `73de97f` – text v sekci přepnut na světlou barvu; nyní 10,10:1 | 1.4.3 |

## Emulace media rules

| Nastavení | Co jsem pozoroval | Výsledek |
| --- | --- | --- |
| `prefers-color-scheme: dark` | Tmavá paleta, text zůstává čitelný; měřené dvojice text/pozadí mají nejméně 8,28:1 | V pořádku |
| `prefers-contrast: more` | Světlá i tmavá varianta používá černobílou paletu a výrazné okraje | V pořádku |
| `prefers-reduced-motion: reduce` | Přechody mají nulovou dobu, plynulé rolování je vypnuto | V pořádku |
| `prefers-reduced-transparency: reduce` | Emulace nastaví neprůhledné pozadí karet a vypne rozostření | V pořádku |
| `forced-colors: active` | Pozadí, text, odkazy, tabulka a fokus používají systémové barvy | V pořádku |
| Tmavý režim + vyšší kontrast | Černé pozadí a světlý text; zachována čitelnost obsahu i tabulky | V pořádku |
| Tmavý režim + omezený pohyb | Tmavá paleta zůstává a přechody jsou vypnuté | V pořádku |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/. Tabulka obsahuje 55 kritérií úrovní
A a AA. Kritérium 4.1.1 Parsing bylo ve WCAG 2.2 odstraněno.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Tři projektové obrázky mají alternativní text popisující jejich obsah. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje zvukové ani video nahrávky. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené audio ani video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Nadpisy a sekce jsou sémantické; tabulka má popisek a záhlaví řádků i sloupců. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá čtení: úvod, projekty, dovednosti a kontakt. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny nezávisí pouze na barvě, tvaru, velikosti ani poloze. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení nemá zámek orientace a přizpůsobuje se šířce okna. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a tučné; význam obsahu není sdělen pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Vzorkované texty ve světlém i tmavém režimu splňují 4,5:1; nejnižší naměřený poměr je 5,01:1 u textu motta. |
| 1.4.4 | Resize Text | AA | Splněno | Při simulaci CSS zoom 200% a 400% se obsah nepřelévá vodorovně; skutečné zvětšení v prohlížeči nebylo samostatně ověřeno. |
| 1.4.5 | Images of Text | AA | Splněno | Nadpisy a text jsou skutečný HTML text; obrázky projektů nenahrazují textová sdělení. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 CSS px není vodorovný posuvník ani ztráta obsahu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys `:focus-visible` kontrastuje vůči okolnímu pozadí nejméně 3:1 (ve světlém režimu 3,32:1); jiné netextové ovladače stránka nemá. |
| 1.4.12 | Text Spacing | AA | Splněno | Po aplikaci požadovaného řádkování, rozestupů písmen/slov a odstavců se obsah neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Hover mění pouze podtržení navigačního odkazu; nezobrazuje další obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy a přeskočovací odkaz lze aktivovat klávesnicí; Tab prochází stránku. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce nejsou ovládací prvky, které by zachytily fokus. |
| 2.1.4 | Character Key Shortcuts | A | Splněno | Stránka nedefinuje klávesové zkratky tvořené jedním znakem. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Obsah ani interakce nemají časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Není zde automaticky se pohybující, blikající ani aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přeskočí opakovanou navigaci. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný český titulek. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí odkazů a obsahu v DOM. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkaz obsahuje název repozitáře a okolní text „Odkaz na github projekt“ určuje jeho účel; kontakt má popisný text. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web obsahuje jedinou stránku; více cest k nalezení stránky není třeba. |
| 2.4.6 | Headings and Labels | AA | Splněno | Stránka má jeden hlavní nadpis a popisné nadpisy sekcí i projektů. |
| 2.4.7 | Focus Visible | AA | Splněno | Odkazy mají při klávesnicovém fokusu viditelný obrys. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá překrývající se pevné prvky; fokusovaný odkaz zůstává viditelný. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotykové ani kreslicí gesto. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Akce odkazů se provedou běžnou aktivací, nikoli při pouhém stisku tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů obsahují jejich viditelný text. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neobsahuje ovládání aktivované pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není funkce vyžadující přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají výšku alespoň 44 px; textové odkazy v odstavcích jsou výjimkou kritéria. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element dokumentu má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Cizojazyčné výrazy jsou názvy technologií, produktů nebo vlastní jména; souvislý cizojazyčný text zde není. |
| 3.2.1 | On Focus | A | Splněno | Samotné zaměření odkazu nemění kontext ani nespouští navigaci. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní prvky. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jedinou stránku, mezi níž by se opakovaná navigace porovnávala. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy se stejnou funkcí mají konzistentní vizuální a textové označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nenabízí mechanismus nápovědy opakovaný napříč stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formulář ani vstup, při kterém by vznikaly chyby. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje ovládací vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulářová pole ani validační chyby. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový formulář ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlášení ani autentizaci. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se nativní odkazy, nadpisy, navigace a tabulka se záhlavími. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nevytváří dynamická stavová hlášení. |
