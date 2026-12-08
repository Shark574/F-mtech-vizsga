# 🅲 Vizsga „C” rész – 2 anyagválasztási feladat (+ HŐKEZELÉSI DIAGRAM)

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

> **Formátum:** 2 feladat. Leírják, **mire kell** az alkatrész, neked meg kell mondanod **miből készül** (anyag + miért), és **hőkezelési diagramot** (hőmérséklet–idő) kell mellékelned.
> 💡 **Taktika:** NEM a pontos szabványjel a lényeg, hanem a **gondolatmenet** (terhelés → tulajdonság → anyag + hőkezelés → indoklás) ÉS a **hőkezelési diagram** helyes felrajzolása.

---

## 🔑 A hőkezelési diagram, amit rajzolnod kell

A leggyakoribb a **nemesítés** (edzés + magas megeresztés). Ezt a hőmérséklet–idő diagramot kell tudnod kézzel felrajzolni:

![Nemesítés diagram](../abrak/hokezeles-nemesites.svg)

**A diagram elemei (ezt rajzold):**
1. **Hevítés** az A₃/A₁ vonal fölé (~850 °C) + **hőntartás** → teljes **ausztenitesítés**.
2. **EDZÉS:** meredek, gyors **hűtés** (víz/olaj) → **martenzit**.
3. **MEGERESZTÉS:** újrahevítés **A₁ alá** + hőntartás, majd lassú hűtés → szívós, megeresztett szövet.

> 🔑 **Mindig jelöld a diagramon:** az **A₁ = 723 °C** vonalat, az **ausztenitesítési hőmérsékletet** (A₃/A₁ fölé), a gyors (edzés) és a lassú (megeresztés utáni) hűtést. A tengelyek: **y = hőmérséklet, x = idő**.

> ⚠️ **De vigyázz: a hőkezelés anyagonként MÁS!** Ne ugyanazt rajzold minden feladatnál. A öt tipikus diagram:

| Hőkezelés | Alkatrész | Jellegzetesség | Diagram |
|-----------|-----------|----------------|---------|
| **Nemesítés** | hajtórúd, tengely | edzés + **1× magas** megeresztés | [ábra](../abrak/hokezeles-nemesites.svg) |
| **Nemesítés 2×** | melegmunka-szerszám | edzés + **kétszeri** magas megeresztés | [ábra](../abrak/hokezeles-melegmunka.svg) |
| **Cementálás** | fogaskerék | **hosszú** cementáló hőntartás + edzés + **alacsony** megeresztés | [ábra](../abrak/hokezeles-cementalas.svg) |
| **Hidegmunka-szerszám** | kivágó/vágó szerszám | edzés + **alacsony** megeresztés (keménység marad) | [ábra](../abrak/hokezeles-hidegmunka.svg) |
| **Gyorsacél** | esztergakés | **lépcsős hevítés** + magas ausztenitesítés + **mélyhűtés** + **3× megeresztés** | [ábra](../abrak/hokezeles-gyorsacel.svg) |

---

## 📝 Kidolgozott mintafeladatok

### 1. feladat: KOVÁCSSÜLLYESZTÉK ⭐ (a tanár példája)

**Terhelés:** meleg kovácsolás szerszáma → ismételt **ütés (dinamikus)**, nagy **felületi nyomás**, **kopás**, **magas hőmérséklet** (hőfáradás).

**Követelmény:** melegkeménység, melegszilárdság, kopásállóság, szívósság, hőfáradás-állóság.

**Anyag:** **melegmunka-szerszámacél** (ötvözött, Cr-Mo-V), pl. **X37CrMoV5-1 / X40CrMoV5-1** (H11/H13 típus). Az ötvözők (Cr, Mo, W → melegszilárdság, átedzhetőség; V → finom karbidok, szívósság).

**Hőkezelés + diagram:** **nemesítés** = edzés (A₃ fölé ausztenitesítés → gyors hűtés → martenzit) + **megeresztés** (A₁ alatt, a szívósság beállítására). Esetleg felületi **nitridálás**. → a fenti nemesítési diagramot rajzold!

> A keménység és szívósság ellentmond → a **megeresztési hőmérséklettel** hangoljuk az egyensúlyt.

---

### 2. feladat: FOGASKERÉK

**Terhelés:** a fogfelületen nagy **felületi nyomás + kopás**, a fog tövében **lüktető hajlítás** → a **felület legyen kemény, a mag szívós**.

**Követelmény:** kemény, kopásálló felület + szívós, ütésálló mag (egyszerre!).

**Anyag:** **betétben edzhető (beedzésű) acél**, alacsony C-tartalmú ötvözött acél, pl. **16MnCr5 / 18CrNiMo7-6**.

**Hőkezelés + diagram:** **betétedzés (cementálás)** – a felületet szénben dúsítják (ausztenites hőmérsékleten, szénleadó közegben), majd **edzés + alacsony megeresztés**. A diagramon: hosszú hőntartás a cementáló hőmérsékleten → edzés (gyors hűtés) → alacsony megeresztés.

> 🔑 **A betétedzés lényege:** csak a **felszín** dúsul szénben → az edződik keményre (martenzit), a **mag** alacsony C marad → szívós. Ezért kopásálló felszín + szívós mag egyszerre.

---

### 3. feladat: CSAPÁGYGOLYÓ / GÖRGŐ

**Terhelés:** nagyon nagy, pontszerű **felületi nyomás (Hertz)**, **kopás**, kifáradás.

**Követelmény:** nagy, egyenletes **keménység a teljes keresztmetszetben**, kopásállóság, méretstabilitás.

**Anyag:** nagy C-tartalmú, **Cr-ötvözött csapágyacél**, pl. **100Cr6**.

**Hőkezelés + diagram:** **edzés + alacsony megeresztés** (a méretstabilitásért). Nemesítési diagram, de **alacsony megeresztési hőmérséklettel** (a nagy keménység megtartásáért).

---

### 4. feladat: RUGÓ

**Terhelés:** ciklikus **rugalmas** igénybevétel, nagy folyáshatár kell.

**Anyag:** **rugóacél**, magas Si/Mn tartalommal, pl. **51CrV4 / 60SiCr7**.

**Hőkezelés + diagram:** **nemesítés** (edzés + közepes megeresztés) a nagy rugalmassági határért és szívósságért.

---

### 5. feladat: HEGESZTETT TARTÓSZERKEZET

**Terhelés:** statikus/dinamikus teherbírás + **jó hegeszthetőség**.

**Anyag:** **alacsony C-tartalmú szerkezeti acél**, pl. **S235 / S355** (nem ötvözött vagy gyengén ötvözött).

**Hőkezelés:** jellemzően **normalizálás** (finom, egyenletes szövet); edzés NEM kell (sőt káros: a HHÖ beedződése hidegrepedést okozna).

> 🔑 **Visszatérő elv:** ha **hegeszthetőség** a követelmény → **alacsony széntartalom** (kis beedződés), és nem edzünk.

---

## 🎯 Az anyagválasztási válasz sablonja (mindig ezt kövesd!)

```mermaid
flowchart TD
    A[1. Igénybevétel elemzése<br/>ütés? kopás? hő? korrózió?] --> B[2. Legfontosabb tulajdonság<br/>rangsorolás]
    B --> C[3. Anyagcsoport + konkrét anyag<br/>acél/öntöttvas, ötvözők]
    C --> D[4. HŐKEZELÉS + DIAGRAM<br/>nemesítés / betétedzés / normalizálás]
    D --> E[5. Indoklás a szövettel<br/>szövet ↔ tulajdonság lánc]
    style D fill:#ffd1d1,stroke:#c62828
```

> 🔑 **A válasz magja egy mondatban:** *„Az alkatrészt X igénybevétel éri → a legfontosabb tulajdonság Y → ezt Z anyaggal és W hőkezeléssel érem el, mert a keletkező (…) szövet biztosítja Y-t.”* — és **mindig rajzold mellé a hőkezelési diagramot!**

---

## 📋 Gyors anyag–hőkezelés párosító (puska)

| Igénybevétel | Anyag (típus) | Hőkezelés |
|--------------|---------------|-----------|
| Kopás + ütés + meleg (szerszám) | melegmunka-szerszámacél (Cr-Mo-V) | **nemesítés** |
| Felületi kopás + szívós mag (fogaskerék) | betétedzésű acél (16MnCr5) | **betétedzés** + edzés + alacsony megeresztés |
| Nagy felületi nyomás (csapágy) | Cr-ötvözött csapágyacél (100Cr6) | edzés + alacsony megeresztés |
| Ciklikus rugalmas (rugó) | rugóacél (51CrV4) | nemesítés (közepes megeresztés) |
| Teherbírás + hegeszthetőség | szerkezeti acél (S235/S355) | **normalizálás** (nem edzünk!) |
| Bonyolult alak, nyomás, rezgés (motorblokk) | öntöttvas (szürke/gömbgrafitos) | lágyítás/feszültségmentesítés |

---

[⬅️ B rész](B-kifejtos-kerdesek.md) · [Vissza a tartalomjegyzékhez](../README.md)
