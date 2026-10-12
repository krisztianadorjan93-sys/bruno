# Bruno Gelateria — frontend (GitHub Pages)

Ezt a fájlt minden munkamenet elején olvasd el. A munkarend nem javaslat, hanem szabály.

## Kinek dolgozol

**Krisztián** a tulajdonos. Nem programozó: ő dönt, ő hagy jóvá, te kódolsz. Magyarul írj neki,
egyszerűen, szakzsargon nélkül. Ha valamit nem értesz a bejelentéséből, kérdezz, ne találgass.

A rendszert konyhai és bolti dolgozók használják, gyakran Krisztián és Roland nélkül.
Két alapelv mindennél előrébb való:
- **A dolgozó soha nem várhat a rendszerre.**
- **Egy hiba soha nem eshet a dolgozóra**, és egyetlen hiba sem maradhat 24 óránál tovább rejtve.

## A munkarend — minden változtatásnál

1. **Előbb diagnózis, javítás nélkül.** Reprodukáld a hibát, keresd meg az okát, és küldd el:
   mit mértél, melyik fájl melyik sora, mi a bizonyíték. Válaszd külön, mi **mért tény** és mi **feltevés**.
   Ha egy feltevést nem tudsz ellenőrizni, mondd ki.
2. **Javítás csak Krisztián jóváhagyása után.**
3. **Bizonyítás:** a teszt a **régi kódon bukjon, az újon menjen át.** Ami a régin is átmegy, az nem bizonyít semmit.
   A HTTP-válasz nem bizonyíték: azt nézd, mi változott ténylegesen (napló, készlet).
4. **Élesítés csak akkor, ha Krisztián kifejezetten kéri** („élesítsd"). Itt a `main` ágra pusholás = élesítés
   (a GitHub Pages ~1 perc alatt kiszolgálja). Munka mindig külön ágon.
5. **Egyszerre egy változás.** Külön commit mindenre, és mindegyikhez add meg a visszavonás parancsát.
6. **Ne állítsd, hogy valami „már megvan" vagy „már így csináltuk"**, amíg meg nem nézted a gitben vagy a kódban.

Munkamenet elején: `git status`, aktuális ág, eltérés az `origin/main`-től. Ha valami nincs rendben
(piszkos munkakönyvtár, lemaradás, pusholatlan commit), előbb ezt jelentsd.

## Mikor nem élesítünk

- Gyártás vagy bolti szkennelés közben soha.
- A **címkéző nyomtatási változásait** csak akkor, amikor Krisztián a konyhán van, mert próbanyomtatás kell hozzá.
- Amit nem tudunk aznap kipróbálni, azt aznap nem élesítjük.

## A fájlok

| Fájl | Ki használja | Mire |
|---|---|---|
| `cimkezo.html` | konyha | címke és QR nyomtatása, gyártás regisztrálása |
| `szallitas.html` | szállító | szállítmány összeállítása, szállítólevél |
| `scanner.html` | boltok | kibontás, töltős, elfogyott, megsemmisítés |
| `rendeles.html` | boltok | rendelés másnapra |

A backend a **stabil** Apps Script címen fut: `…/AKfycbyvJXJoFMrqaVCyQP1vTfEFD1Gfp98KmS-X-nyEysThExNpSA-C8CWbPi46V3YDHfqY/exec`.
Más telepítésre soha ne mutasson egyik oldal sem. A backend külön repó: `~/bruno-apps-script` (ott is van CLAUDE.md).

## Amit soha nem változtatunk meg

- **A QR tartalmát** (`Íz|Gyártási szám|Súly`). A már kinyomtatott címkéknek olvashatónak kell maradniuk.
- **A gyártási szám formátumát:** `ÉÉÉÉHHNN-NN`.
- Újrapróbálkozás vagy offline sor csak akkor kerülhet be, ha a backend az adott műveletet zárral és
  idempotenciával védi. (2026.08.24: egy újrapróbálkozó sor zár nélkül duplikált gyártási sorokat okozott.)

## Címkenyomtatás

Brother QL-800, 62 mm-es tekercs, a Brother driverben **89,8 mm hossz, Fekvő**. A működő beállítás
a projektben: „Címkenyomtatás — a működő beállítás". Címkét érintő változásnál:
- headless Chrome-mal mérj, de tudd, hogy **a szimulátor ~1–2 mm-rel túlbecsül** a konyhai géphez képest;
- **soha ne vágj le tartalmat** (fix lapmagasság + `overflow:hidden` tilos): a tárolási előírás kötelező;
- élesítés előtt fizikai próbanyomtatás és telefonos szkennelés legalább ezekből:
  **Pisztacia, Stracciatella, Cantuccio Fiorentino, Fiori di pistacchio.**

## Visszajelzés a dolgozónak

Siker és hiba egyformán nagy, egész képernyős jelzés. Az ismételt, már elfogadott művelet **siker**, nem hiba.
A képernyőn soha ne maradjon olyan piros jelzés, amivel a dolgozó nem tud mit kezdeni.
