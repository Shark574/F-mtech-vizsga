# 📝 Kidolgozott mintavizsgák

[⬅️ Vissza a fő tartalomjegyzékhez](../README.md)

Három **hivatalos angol mintavizsga** teljes, lépésről lépésre kidolgozott **magyar** megoldása. Mindegyik 100 pontos, azonos felépítéssel.

| Vizsga | 2. Technológia | 3. Hegesztés | 4. Anyagválasztás | 5. Anyagválasztás |
|--------|----------------|--------------|-------------------|-------------------|
| 🎯 [**ÉLES VIZSGA**](eles-vizsga.md) | Nyírás/kivágás | Kézi (bevont) ívhegesztés | Hengeres fogaskerék | Kovácssüllyeszték ⭐ |
| [**1.**](1-mintavizsga.md) | Kivágás/lyukasztás | Kézi (bevont) ívhegesztés | Hengeres fogaskerék | Kovácssüllyeszték ⭐ |
| [**2.**](2-mintavizsga.md) | Direkt sajtolás | MIG/MAG (GMAW) | Hajtórúd | Esztergakés (gyorsacél) |
| [**3.**](3-mintavizsga.md) | Mélyhúzás | Láng- (gáz-) hegesztés | Kúpfogaskerék | Kivágó szerszám |

> 🎯 Az **[ÉLES VIZSGA](eles-vizsga.md)** egy valós, megírt vizsga kidolgozása – érdemes ezzel kezdeni, mert ez mutatja meg legjobban a tényleges szintet és kérdéstípusokat.

---

## 🔑 Vizsga-felépítés (mindhárom azonos, 100 pont)

| Rész | Tartalom | Pont |
|------|----------|------|
| **1.** | 10 általános kis kérdés (gyártás, jelölések, acélcsoportok, öntés) | 10 × 4 = **40** |
| **2.** | **Technológia**: egy képlékenyalakító eljárás ábrával + részkérdések | **15** |
| **3.** | **Hegesztés**: egy hegesztőeljárás ábrával + részkérdések | **13–17** |
| **4.** | **Anyagválasztás** (alkatrész) + **hőkezelési T–t diagram** | **15** |
| **5.** | **Anyagválasztás** (szerszám) + **hőkezelési T–t diagram** | **15** |

---

## ⭐ Visszatérő elemek (ezek szinte biztos vizsgakérdések!)

Mivel mindhárom mintában szerepelnek, ezeket **feltétlenül** tudd:

**1. rész – állandó kérdéstípusok:**
- **Nagyolvasztó reakció** (direkt: FeO + C → Fe + CO; indirekt: Fe₂O₃ + 3CO → 2Fe + 3CO₂),
- **átedzhető átmérő** fogalma/mérése (Jominy!),
- **acéljelölés értelmezése** (S355, P275Q, S235JRW... → [5. fejezet](../fejezetek/05-acelok-csoportositasa.md)),
- **acélcsoport leírása** (rozsdamentes típusok, betétedzhető, nemesíthető, nitridálható),
- **öntöttvas-jelölés** (EN-GJL / Grade xx-xx-xx),
- **Al-ötvözet jelölés** (sorozat → fő ötvöző),
- **öntési alapfogalom** (mag, beömlő, tápfej szerepe),
- **öntés/porkohászat lépései** (nyomásos öntés, precíziós öntés, porkohászat).

**4–5. rész – anyagválasztás: mindig hőkezelési diagram kell!**
A tipikus alkatrész–anyag–hőkezelés párosítások:

| Alkatrész típus | Anyagcsoport | Hőkezelés + diagram |
|-----------------|--------------|---------------------|
| **Fogaskerék** (kemény felület + szívós mag) | betétedzhető acél (20MnCr5) | **cementálás + edzés + alacsony megeresztés** |
| **Hajtórúd / tengely** (kifáradás) | nemesíthető acél (41CrMo4) | **nemesítés** (edzés + magas megeresztés) |
| **Kovácssüllyeszték** (meleg, ütés, kopás) | melegmunka-szerszámacél (X37CrMoV5-1) | **nemesítés** (magas/kétszeri megeresztés) |
| **Kivágó/vágó szerszám** (kopás, kvázi-statikus) | hidegmunka-szerszámacél (X153CrMoV12) | **edzés + alacsony megeresztés** |
| **Esztergakés** (meleg él) | gyorsacél (HS18-0-1) | **nagyon magas ausztenitesítés + többszöri megeresztés** (másodlagos keménység) |

> 💡 **A diagramot mindig rajzold fel**, és jelöld rajta: a tengelyeket (T, t), az **A₁ = 723 °C** vonalat, az ausztenitesítési hőmérsékletet, az edzés (gyors hűtés) és a megeresztés szakaszt.

> ⚠️ **Fontos: a diagram anyagonként MÁS!** Nem ugyanaz a nemesítés, a cementálás és a gyorsacél ciklusa. A konkrét diagramok:

| Hőkezelés | Alkatrész | Diagram |
|-----------|-----------|---------|
| **Nemesítés** (edzés + 1× magas megeresztés) | hajtórúd, tengely | [hokezeles-nemesites.svg](../abrak/hokezeles-nemesites.svg) |
| **Nemesítés 2× megeresztéssel** | melegmunka-szerszám (kovácssüllyeszték) | [hokezeles-melegmunka.svg](../abrak/hokezeles-melegmunka.svg) |
| **Cementálás (betétedzés)** | fogaskerék | [hokezeles-cementalas.svg](../abrak/hokezeles-cementalas.svg) |
| **Edzés + alacsony megeresztés** | hidegmunka-szerszám (kivágó) | [hokezeles-hidegmunka.svg](../abrak/hokezeles-hidegmunka.svg) |
| **Gyorsacél** (lépcsős hevítés + mélyhűtés + 3× megeresztés) | esztergakés | [hokezeles-gyorsacel.svg](../abrak/hokezeles-gyorsacel.svg) |

---

## 🖍️ A mintavizsgákhoz használt ábrák

| Ábra | Hol kell? |
|------|-----------|
| [Kivágás / vágórés](../abrak/kivagas-vagores.svg) | 1. minta, 2. rész |
| [Kézi (bevont elektródás) ívhegesztés](../abrak/kezi-ivhegesztes.svg) | 1. minta + éles vizsga, 3. rész |
| [Direkt sajtolás](../abrak/direkt-sajtolas.svg) | 2. minta, 2. rész |
| [MIG/MAG hegesztés](../abrak/gmaw-hegesztes.svg) | 2. minta, 3. rész |
| [Mélyhúzás](../abrak/melyhuzas.svg) | 3. minta, 2. rész |
| [Gázhegesztés (bal/jobb)](../abrak/gazhegesztes.svg) | 3. minta, 3. rész |
| Hőkezelési diagramok (anyagonként külön) | lásd a fenti ⚠️ táblázatot |

---

[⬅️ Vissza a fő tartalomjegyzékhez](../README.md)
