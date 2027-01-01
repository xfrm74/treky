---
name: trek
description: Vytvoří nebo doplní podklady pro trek – přehled, hloubkový průvodce (měsíce, bezpečnost) nebo odvozenou vlastní trasu. Použij, když uživatel chce založit nový trek, zpracovat rešerši, rozpracovat trek do hloubky nebo z něj odvodit jinou cestu.
argument-hint: <oblast> [přehled | průvodce | trasa] [termín, s kým, pes, dny] [text]
---

# Podklady pro trek

Vstup: $ARGUMENTS

Nejdřív urči stupeň. Bez upřesnění je to přehled.

| Stupeň | Kdy | Výstup |
|---|---|---|
| Přehled | nový nápad, vybírá se | `<slozka>/uvod.md` (oddíly 1–4) |
| Průvodce | trek je vážný kandidát | struktura podle oddílu 5 |
| Trasa | vybraná část nebo jiná cesta | `<slozka>/3-casti/<nazev>/` (oddíl 6) |

Vše česky. Složka je název treku nebo oblasti malými písmeny, bez diakritiky, s pomlčkami. Pokud už existuje, doplň ji a nic z ní bez požádání nemaž.

## 1. Vstup

- **Je vložený text:** je to hlavní zdroj. Zpracuj ho celý, odstraň jen řeči k předchozímu chatu. Znovu ho neověřuj, ale upozorni na rozpory a podezřelá tvrzení.
- **Je jen oblast:** udělej webovou rešerši. Přednost mají oficiální zdroje (správa parku, dopravce, provozovatel chat).
- **Chybí termín, s kým, pes nebo počet dní:** neptej se předem, uveď je v tabulce jako nerozhodnuté a navrhni varianty.

## 2. Výchozí předpoklady

Platí, dokud vstup neříká jinak. Ve výsledku je uveď.

- start z Prahy, doprava autem (spotřeba 10 l/100 km), u jednosměrné trasy i vlak a autobus
- pes: hladkosrstá kolie
- přednost má spaní pod tarpem, pokud je legální
- bez lezení a ferrat

## 3. Osnova uvod.md

1. Nadpis `# Oblast – trek <rok>`, datum stavu
2. TL;DR – co čekat: příroda, výhledy, atmosféra, lidé, města a památky, počasí, pes
3. Největší háčky (nejvýš tři)
4. Zadání a co rozhodnout (tabulka)
5. Termín (kdy ano a kdy ne)
6. Varianty tras (přehledová tabulka, pak detail: km, dny, převýšení, obtížnost)
7. Trasa po dnech, jen pokud je vybraná varianta
8. Spaní (pravidla pro divoké spaní, chaty, rezervace)
9. Voda a zásobování
10. Doprava a parkování
11. Pes (vstup do parků, chat a dopravy, veterinární požadavky, rizika)
12. Rozpočet v Kč, u cizí měny kurz a jeho datum
13. Rizika a neověřené věci
14. Co udělat a do kdy
15. Zdroje (odkazy)

Kapitolu bez informací nevynechávej mlčky, napiš „nezjištěno".

## 4. Pravidla

- Neověřené označuj „(ověř)". Nic si nevymýšlej, hlavně ceny, vzdálenosti, pravidla a jízdní řády.
- Piš stručně: odrážky a tabulky, čte se to v telefonu.

## 5. Průvodce (hloubkový)

Vzor je `snp/`.

```
00-rozcestnik.md   „Chci vědět… → kam", datum stavu, legenda značek
1-obecne/          kdy-jit, voda-a-jidlo, spani, rizika, se-psem, vybava, doprava, inspirace
2-cela-trasa/      prehled (km, převýšení, etapy), etapy
3-casti/           odvozené trasy
```

Existující `uvod.md` zůstane, odkaž na něj z rozcestníku. Každá stránka začíná závěrem tučně a končí zdroji.

Značky: **✔** ověřeno u zdroje, **~** z mapy nebo webu, **?** můj odhad.

**Kdy jít**
- tabulka doporučení: co chci → kdy → kde
- tabulka po měsících: počasí a sníh (teploty a srážky z konkrétní stanice), zvěř a hmyz, voda, spaní, verdikt
- u každého měsíce i vliv na psa (horko, klíšťata, hony)

**Rizika**
- projdi vše, co v oblasti připadá v úvahu: zvěř, pastevečtí psi, klíšťata a nemoci, bouřky, vítr, sníh, vedro, požáry, voda, terén, signál
- u hlavních rizik: čísla se zdrojem, prevence a postup při události v tabulce „doporučení → proč", u důvodu **(web)** nebo **(moje)**
- tísňová čísla, horská služba, kdo platí záchranu, pojištění
- chybějící statistiku přiznej, neodvozuj ji

## 6. Odvozená trasa

Například část delší trasy, spojka do jiné země nebo vlastní okruh.

- obecné kapitoly nekopíruj, odkazuj na ně; piš jen, co se liší
- co se mění s termínem, zemí nebo úsekem, prověř znovu: pravidla spaní a psa, voda, rizika na trase, doprava z konců
- soubory: `prehled` (dny, na co nezapomenout, rizika na trase), etapy po dnech (po zemích, pokud jich je víc), `muj-trek-<rok>` (termín s daty, doprava, zásoby, rozpočet, komu volat, co ověřit před cestou)
- mapa a GPX podle `snp/3-casti/karpaty-jablunkov/0-mapa.md`; pokud je nelze poctivě vytvořit, napiš to
- přidej odkazy do rozcestníku

## 7. Na závěr

Commitni a pushni do pracovní větve. Do `main` jen po souhlasu (offline čtečka čte jen `main`). V odpovědi stručně napiš, co je potřeba rozhodnout a ověřit.
