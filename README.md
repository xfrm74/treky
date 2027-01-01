# treky

## Offline čtečka v telefonu

Adresa: https://xfrm74.github.io/treky/

1. Otevři adresu v telefonu (iPhone: Safari, Sdílet, Přidat na plochu; Android: Chrome, nabídka, Přidat na plochu).
2. Spusť z plochy a klepni na **Aktualizovat**. Texty se uloží do telefonu.
3. Bez signálu funguje všechno kromě odkazů na weby a mapy.

Soubory čtečky: `index.html`, `sw.js`, `manifest.webmanifest`, `marked.min.js` (knihovna marked, MIT). Při změně `index.html` zvedni číslo v `CACHE` v `sw.js`.

## Nový trek (skill `trek`)

Podklady k treku vytváří Claude Code podle `.claude/skills/trek/SKILL.md`. Otevři novou session nad tímto repem a napiš `/trek`, oblast a co o treku víš. Funguje i běžná věta („založ trek Julské Alpy“).

| Stupeň | Kdy | Příklad | Výsledek |
|---|---|---|---|
| Přehled | vybíráš, kam | `/trek Julské Alpy, září 2027, se psem, 5 dní` | `uvod.md` |
| Průvodce | trek myslíš vážně | `/trek ampezzo průvodce` | rozcestník, měsíce, rizika, celá trasa (jako `snp/`) |
| Trasa | chceš vlastní cestu | `/trek ampezzo trasa Braies → Cortina, červenec` | trasa po dnech v `3-casti/` |

- **Hotová rešerše:** napiš `/trek Ampezzo` a pod to vlož text. Claude ho zpracuje a upozorní na rozpory.
- **Doplnění:** `/trek ampezzo rozhodnuto: červenec, sám, 4 dny`.
- **Výchozí předpoklady** (z Prahy autem, se psem, tarp, bez ferrat) platí, dokud nenapíšeš jinak.
- **Do telefonu:** texty se ve čtečce objeví až po uložení do `main`. Řekni „dej to do main“ a pak klepni na **Aktualizovat**.
