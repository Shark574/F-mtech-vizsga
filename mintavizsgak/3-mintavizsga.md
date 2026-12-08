# 📝 3. Mintavizsga – teljes kidolgozás (100 pont)

[⬅️ Vissza a tartalomjegyzékhez](../README.md) · [Mintavizsgák áttekintése](README.md)

> A hivatalos angol mintavizsga **teljes, lépésről lépésre kidolgozott magyar megoldása**.

**Felépítés:** 1. rész (10 kis kérdés, 40 p) · 2. Technológia: mélyhúzás (15 p) · 3. Hegesztés: gázhegesztés (15 p) · 4. Anyagválasztás: kúpfogaskerék (15 p) · 5. Anyagválasztás: kivágó szerszám (15 p)

---

## 1. rész – Általános kérdések (10 × 4 pont = 40 pont)

### 1.1 Írd fel a nagyolvasztó direkt reakciójának egyenletét! (4 p)

A **direkt redukció** magas hőmérsékleten, szilárd **szénnel** (koksz) megy végbe:

$$\mathrm{FeO + C \longrightarrow Fe + CO}$$

💡 Ellentétben az **indirekt** reakcióval ($\mathrm{Fe_2O_3 + 3CO \rightarrow 2Fe + 3CO_2}$), amit a CO-gáz végez alacsonyabb hőmérsékleten. A "direkt" = a szén közvetlenül redukál.

### 1.2 Mi az átedzhető (through hardening) átmérő? (4 p)

Az a legnagyobb **rúd-/szelvényátmérő**, amelynél edzéskor a **mag** is eléri a megkívánt (jellemzően ~50% martenzit, adott keménység) állapotot a teljes keresztmetszetben. Az **átedzhetőséget** (és így ezt az átmérőt) az **ötvözők** növelik (csökkentik a kritikus hűtési sebességet).

### 1.3 Értelmezd az S 355 K2 jelölést! (4 p)

- **S** = szerkezeti acél (structural),
- **355** = min. **folyáshatár** 355 N/mm² (MPa),
- **K2** = ütőmunka-követelmény: **40 J** ütőmunka **−20 °C**-on (szívóssági/ütésállósági minőségi osztály).

### 1.4 Sorold fel az ismert szerszámacél-csoportokat! (4 p)

- **Hidegmunka-szerszámacélok** (pl. X153CrMoV12, 90MnCrV8),
- **Melegmunka-szerszámacélok** (pl. X37CrMoV5-1),
- **Gyorsacélok** (HSS, pl. HS6-5-2),
- (+ ötvözetlen/víz-edzésű szerszámacélok, pl. C105U, és **műanyag-feldolgozó** szerszámacélok).

### 1.5 Betétedzhető (cementálható) acélok (fő ötvözők, tulajdonságok, alkalmazás) (4 p)

- **Fő jellemző:** **alacsony C** (~0,1–0,2%), ötvözők: **Cr, Mn, Ni, Mo**.
- **Tulajdonság:** betétedzés után **kemény, kopásálló felület + szívós mag**.
- **Alkalmazás:** fogaskerék, csapszeg, bütykös tengely. Példa: **16MnCr5, 20MnCr5, 18CrNiMo7-6**.

### 1.6 Ausztenites korrózióálló acélok (fő ötvözők, tulajdonságok, alkalmazás) (4 p)

- **Fő ötvözők:** **~18% Cr + ~8–10% Ni** (a "18/8"), kis C; esetleg Mo (saválló), Ti/Nb (stabilizált).
- **Tulajdonság:** **nem mágneses**, kiváló korrózióállóság, jól hegeszthető és alakítható, **nem edzhető** (csak hidegalakítással keményedik).
- **Alkalmazás:** élelmiszer- és vegyipar, edények, csövek. Példa: **X5CrNi18-10**.

### 1.7 Értelmezd a Grade 60-40-18 öntöttvas jelölést! (4 p)

Amerikai (ASTM A536) **gömbgrafitos öntöttvas**: **60** ksi (≈414 MPa) szakítószilárdság, **40** ksi (≈276 MPa) folyáshatár, **18%** nyúlás → **szívós, jól nyúló** (ferrites mátrixú) gömbgrafitos öntvény.

### 1.8 Értelmezd az Al6061 jelölést! (4 p)

**Al-ötvözet, 6xxx sorozat → fő ötvözők Mg + Si** (Mg₂Si kiválás); a **6061** közepes szilárdságú, jól hegeszthető, korrózióálló, **hőkezelhető** (kiválásosan keményíthető) univerzális szerkezeti ötvözet.

### 1.9 Mi a beömlőrendszer (sprue/runner) feladata a homoköntésnél? (4 p)

A folyékony fémet a tölcséren (beöntőn) át a **beömlőcsatornán** keresztül nyugodtan, légbuborék- és salakmentesen vezeti a formaüregbe; szabályozza a fém áramlását és sebességét (hogy ne mosódjon ki a forma).

### 1.10 Sorold fel a porkohászat fő lépéseit! (4 p)

1. **Porgyártás** (porlasztás, redukció),
2. **keverés** (+ kenőanyag),
3. **sajtolás/préselés** (zöld test),
4. **szinterelés** (olvadáspont alatti hevítés, a szemcsék diffúzióval összehegednek),
5. **utómegmunkálás** (kalibrálás, impregnálás).

---

## 2. rész – Technológia: Mélyhúzás (15 pont)

### 2.1 Vázlat és az elemek megnevezése (9 p)

![Mélyhúzás](../abrak/melyhuzas.svg)

**Az eljárás:** sík lemezből (**teríték**) a **bélyeg** a lemezt a **matrica (húzógyűrű)** üregébe húzza → üreges test (pl. pohár). A **ráncgátló** leszorítja a peremet.

**Elemek:** bélyeg (punch), matrica/húzógyűrű (die), **ráncgátló (blank holder)**, teríték, kész darab (pohár). A peremből folyamatosan "utánfolyik" az anyag a falba.

### 2.2 Jelöld a ráncgátlót, és magyarázd, miért gond, ha az erő eltér az optimálistól! (3 p)

A **ráncgátló** az ábrán zölddel jelölve, a terítéket a matricához szorítja.

- **Túl kicsi ráncgátlóerő:** a perem **ráncosodik** (a peremben ébredő **tangenciális nyomófeszültség** instabilitást, gyűrődést okoz).
- **Túl nagy ráncgátlóerő:** a lemez nem tud a gyűrű alól **utánfolyni** → a bélyeg **kiszakítja a feneket** (fenékszakadás).

→ Az **optimális** erő a kettő között van: épp megakadályozza a ráncot, de engedi az utánfolyást.

### 2.3 Mi a fő különbség a mélyhúzás és a hátrafolyatás (impact extrusion) között? (3 p)

- **Mélyhúzás:** **lemezalakítás** – sík lemezből húzzák ki az üreges testet, a **falvastagság közel állandó** (a lemez vastagsága), az anyag **a peremből folyik be**.
- **Hátrafolyatás (impact extrusion):** **térfogatalakítás** – tömör tárcsából a bélyeg a fémet felfelé, a bélyeg mellett **kifolyatja**, a **falvastagság** a bélyeg-matrica résből adódik (nem a kiindulási vastagság); a falat a **folyatás** hozza létre.

💡 Röviden: a mélyhúzás **húzza** (hajlítja+nyújtja) a meglévő lemezt; a folyatás **átpréseli** (folyatja) a tömör anyagot.

---

## 3. rész – Hegesztés: Láng- (gáz-) hegesztés (15 pont)

### 3.1 Vázlat + az eljárás elemei (9 p)

![Gázhegesztés](../abrak/gazhegesztes.svg)

**Az eljárás:** **acetilén + oxigén** keverékének **lángja** (~3200 °C) megolvasztja az alapanyagot és a külön adagolt **hozaganyag-pálcát** → varrat.

**Elemek:** O₂- és C₂H₂-palack (+ nyomáscsökkentők), **hegesztőpisztoly** (keverő), **láng** (lángkúp), **hozaganyag (pálca)**, munkadarab, ömledék. Alkalmazás: vékony lemez, csőszerelés, javítás.

### 3.2 Hasonlítsd össze (ábrával) a balra és jobbra hegesztést! (6 p)

![Balra és jobbra hegesztés](../abrak/gazhegesztes.svg)

| | **Balra hegesztés** | **Jobbra hegesztés** |
|---|--------------------|----------------------|
| Pisztoly helyzete | a **hozaganyag előtt** halad (a láng a még nem hegesztett rész felé mutat) | a **hozaganyag mögött** halad (a láng a kész varrat felé mutat) |
| Haladási irány | jobbról **balra** | balról **jobbra** |
| Lemezvastagság | **vékony** lemez (≤ ~3 mm) | **vastagabb** lemez |
| Beolvadás / hő | kisebb hőbevitel, szép varratkép | **mélyebb beolvadás**, lassabb hűlés (jobb minőség vastag anyagnál) |

> 🔑 **Lényeg:** balra = vékony lemez, szép felület; jobbra = vastag lemez, mély beolvadás (a láng a varratot melegen tartja → lassabb hűlés, kevesebb repedés).

---

## 4. rész – Anyagválasztás: Kúpfogaskerék (bevel gear) (15 pont)

> Adat: külső Ø50 mm, szélesség 50 mm, furat Ø20 mm; közepes dinamikus terhelés; felületi keménység **min. 60 HRC**; nagy sorozat.

### 4.1 Mi a kúpfogaskerék feladata? (2 p)
**Metsző (jellemzően merőleges) tengelyek** között visz át nyomatékot és forgómozgást, irányváltással (pl. differenciálmű).

### 4.2 Mik a fő igénybevételek? (2 p)
Fogfelületen nagy **felületi nyomás + kopás + csúszás**, fogtőben **lüktető hajlítás** (kifáradás). → Kemény felület (min. **60 HRC**) + szívós mag.

### 4.3 Melyik anyagcsoportot választod és miért? (2 p)
**Betétedzhető (cementálható) acél** – a betétedzés adja a kívánt **kemény felület + szívós mag** kombinációt; 60 HRC könnyen elérhető a szénben dús, martenzites felszínen.

### 4.4 Konkrét anyagjel(ek)? (2 p)
A listából: **20MnCr5** vagy **17NiCrMo6-4** (alternatíva: **17Cr3, 10NiCr5-4**).

### 4.5 A javasolt hőkezelés T–t diagramja (5 p)

**Cementálás + edzés + alacsony megeresztés:**

![Cementálás (betétedzés) diagram](../abrak/hokezeles-cementalas.svg)

Ezt rajzold:
1. **Cementálás** ~900–930 °C-on, hosszú hőntartás szénleadó közegben → felület ~0,8% C;
2. **edzés** → szénben dús **felület martenzites** (≥60 HRC), mag szívós;
3. **alacsony megeresztés** ~180 °C → feszültségoldás, a keménység megtartásával.

> 🔑 A 60 HRC-hez **magasabb felületi széntartalom** kell → cementálás; a mag alacsony C → szívós (ütésálló). Alacsony megeresztés, hogy a felületi keménység megmaradjon.

### 4.6 A gyártási folyamat vázlata (2 p)
Rúd → **süllyesztékes kovácsolás** → lágyítás → **forgácsolás** (kúpfogazás) → **cementálás + edzés + alacsony megeresztés** → **köszörülés** → ellenőrzés.

---

## 5. rész – Anyagválasztás: Kivágó szerszám (cutting die) ⭐ (15 pont)

> Adat: alátétgyűrűket vág 10 mm vastag lemezből; nyomás + hajlítás terheli; felületi keménység **60 HRC**; **kvázi-statikus** mechanikai terhelés; kis sorozat.

### 5.1 Mi a kivágó szerszám feladata? (2 p)
Lemezből adott alakú darabot (itt alátétgyűrűt) **kivág/kinyír** (nyírásos szétválasztás a bélyeg és a matrica éle között).

### 5.2 Mik a fő igénybevételek? (2 p)
Az élen nagy **felületi nyomás** és **nyírás/hajlítás**, erős **élkopás**; a terhelés **kvázi-statikus** (nem ütésszerű, mint a kovácsolásnál), nincs jelentős hőterhelés.

### 5.3 Melyik anyagcsoportot választod és miért? (2 p)
**Hidegmunka-szerszámacél**, mert nagy **keménység + kopásállóság** kell (élmegtartás) **szobahőmérsékleten**, nagy hőterhelés nélkül; a nagy Cr-tartalmú, karbidos hidegmunka-acél adja a 60 HRC-t és a kopásállóságot.

### 5.4 Konkrét anyagjel(ek)? (2 p)
A listából: **X153CrMoV12** (klasszikus nagy Cr-tartalmú, kopásálló hidegmunka-szerszámacél) vagy **X100CrMoV5**, nagy darabokhoz **90MnCrV8**.

### 5.5 A javasolt hőkezelés T–t diagramja (5 p)

**Edzés + (alacsony/közepes) megeresztés:**

![Hidegmunka-szerszámacél diagram](../abrak/hokezeles-hidegmunka.svg)

Ezt rajzold:
1. **Hevítés + hőntartás** ausztenitesítési hőmérsékletre (~1000–1050 °C a nagy Cr-os acélnál), lépcsős előmelegítéssel;
2. **edzés** (olaj/levegő/sófürdő – jól átedződik) → martenzit;
3. **alacsony/közepes megeresztés** (~180–250 °C, esetleg kétszer) → feszültségoldás, a **nagy keménység (≈60 HRC) megtartásával**.

> 🔑 **Miért alacsony megeresztés?** A kivágó élnek **kemény és kopásálló** kell maradnia (nem kell nagy szívósság, mert a terhelés kvázi-statikus, nem ütésszerű). Ezért alacsony hőmérsékletű megeresztés → a keménység alig csökken.

### 5.6 A gyártási folyamat vázlata (2 p)
Hidegmunka-szerszámacél tuskó → kovácsolás/előgyártás → lágyítás → **forgácsolás/marás** (a szerszám alakja, kis sorozat → CNC) → **edzés + megeresztés** → **köszörülés** (az él pontos geometriája) → esetleg felületkezelés → ellenőrzés.

---

## 🎯 Pontösszesítő

| Rész | Pont |
|------|------|
| 1. rész (10 kis kérdés) | 40 |
| 2. Technológia (mélyhúzás) | 15 |
| 3. Hegesztés (gázhegesztés) | 15 |
| 4. Anyagválasztás (kúpfogaskerék) | 15 |
| 5. Anyagválasztás (kivágó szerszám) | 15 |
| **Összesen** | **100** |

---

[⬅️ 2. mintavizsga](2-mintavizsga.md) · [Mintavizsgák áttekintése](README.md)
