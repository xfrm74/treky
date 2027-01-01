# treky

## Treky v kostce

Stav k 1. 1. 2027. Neověřené údaje jsou rozepsané u treku.

| Trek | Délka | TL;DR | Pes | Hlavní háček |
|---|---|---|---|---|
| [SNP](snp/00-rozcestnik.md) (Slovensko) | cca 770 km, 26–30 dní | hřebeny z Devína na Duklu, útulny; část [Devín → Jablunkov](snp/3-casti/karpaty-jablunkov/1-prehled.md) na květen 2027 | vodítko, v Nízkých Tatrách i náhubek | medvědi, tarp mimo vyhrazená místa nelegální |
| [Stezka Českem](stezka-ceskem/uvod.md) | cca 2 072 km, po etapách | okruh po hranicích Česka | ano, v parcích pod kontrolou | spaní v národních parcích |
| [Skåneleden](skaneleden/uvod.md) (Švédsko) | cca 240 km, 13 dní | lesy a jezera, přístřešky, vybraná varianta na 9.–21. 5. | na vodítku 1. 3. – 20. 8. | den s 34,5 km, zásoby na 2–3 dny |
| [Baltic Trail](baltic-trail/uvod.md) (Lotyšsko) | les a moře cca 305 km, nebo Kuronsko | pláže, duny, údolí Gauji, klid | vodítko, klíšťata | písek a dlouhé úseky bez obchodu |
| [Urho Kekkonen](urho-kekkonen/00-rozcestnik.md) (Finsko) | výlety a vícedenní okruh, 8.–28. 8. | divočina, fjelly, sruby, brody | nejede | komáři, neznačené trasy, daleko |
| [Hardangervidda](hardangervidda/uvod.md) (Norsko) | okruh cca 100 km (?) | náhorní plošina, chaty DNT, sobi | vodítko, v chatách málo míst | vítr, sníh v červnu, návrat lodí |
| [Grónsko](gronsko/00-rozcestnik.md) | jih 55–65 km, ACT cca 160 km | fjordy a tundra, samota; návrh srpen | nejede | doprava, drahá a vzdálená pomoc |
| [John Muir Trail](john-muir-trail/00-rozcestnik.md) (USA) | cca 356 km, 18–21 dní | High Sierra, sedla přes 3 000 m | nejede, zakázaný | losování permitu, zásobování |
| [FrankenwaldSteig](frankenwaldsteig/uvod.md) (Německo) | 243 km, 9–13 dní | lesnatý okruh, trekkingové plošiny | na plošinách povolen | spaní netvoří řetěz, 7 000 m nahoru |
| [Ampezzo](ampezzo/uvod.md) (Dolomity) | Alta Via 1 a kratší okruhy | skalní věže, rifugia, léto | vodítko, chaty různě | chaty do půli června zavřené, zákaz bivaku |
| [GR11](gr11/uvod.md) (Pyreneje) | 840 km, cca 40 dní | od Atlantiku ke Středomoří | vodítko, místy omezení | doprava se psem, národní parky |
| [Sierra Nevada](sierra-nevada/uvod.md) (Španělsko) | týden, říjen 2027 | Alpujarras, bílé vesnice, hory přes 3 000 m | vodítko, leishmanióza | cesta autem cca 2 500 km |
| [Rota Vicentina](rota-vicentina/uvod.md) (Portugalsko) | 226,5 km, 13 etap | útesy a oceán, jaro a podzim | na vodítku | tarp neprojde, doprava se psem |
| [Camino Primitivo a Portugués](camino-primitivo-portugues/uvod.md) | dvě cesty do Santiaga | v zimě Portugués, v květnu–září Primitivo | spaní pod střechou je problém | návrat z cíle se psem |
| [Cammino del Salento](cammino-del-salento/uvod.md) (Itálie) | 6–7 dní | pobřeží Apulie, městečka po 20 km | limity váhy v ubytování | zima zavřeno, daleká cesta |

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
