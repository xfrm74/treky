---
name: trek
description: Vytvoří nebo doplní podklady pro trek (složka a uvod.md) z názvu oblasti nebo z vloženého textu. Použij, když uživatel chce založit nový trek nebo zpracovat rešerši o treku.
argument-hint: <oblast> [termín, s kým, pes, počet dní] [vložený text]
---

# Podklady pro trek

Vstup: $ARGUMENTS

Výstup je `<slozka>/uvod.md`, česky. Složka je název treku nebo oblasti malými písmeny, bez diakritiky, s pomlčkami. Pokud už existuje, doplň ji a nic z ní bez požádání nemaž.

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

## 5. Na závěr

Commitni a pushni do pracovní větve. Do `main` jen po souhlasu (offline čtečka čte jen `main`). V odpovědi stručně napiš, co je potřeba rozhodnout a ověřit.
