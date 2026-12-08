# 📝 2. Mintavizsga – teljes kidolgozás (100 pont)

[⬅️ Vissza a tartalomjegyzékhez](../README.md) · [Mintavizsgák áttekintése](README.md)

> A hivatalos angol mintavizsga **teljes, lépésről lépésre kidolgozott magyar megoldása**.

**Felépítés:** 1. rész (10 kis kérdés, 40 p) · 2. Technológia: direkt sajtolás (15 p) · 3. Hegesztés: MIG/MAG (17 p) · 4. Anyagválasztás: hajtórúd (15 p) · 5. Anyagválasztás: esztergakés (15 p)

---

## 1. rész – Általános kérdések (10 × 4 pont = 40 pont)

### 1.1 Hogyan redukálja a CO a vasoxidot a nagyolvasztóban? (4 p)

**Indirekt redukció** (gázfázisú, a CO végzi):

$$\mathrm{Fe_2O_3 + 3\,CO \longrightarrow 2\,Fe + 3\,CO_2}$$

Lépcsőzetesen: Fe₂O₃ → Fe₃O₄ → FeO → Fe. A CO a koksz nem tökéletes égéséből jön.

### 1.2 Milyen módszerekkel határozható meg az átedzhető átmérő? (4 p)

- **Jominy-próba** (keménység-távolság görbe),
- **kritikus átmérő (törési) próba** (különböző átmérők edzése),
- **keresztmetszeti keménységprofil** mérése átmetszett edzett próbán.

### 1.3 Értelmezd a P 275 Q jelölést! (4 p)

**P** = nyomástartó edényacél; **275** = min. folyáshatár (MPa); **Q** = nemesített (edzett + megeresztett).

### 1.4 Sorold fel a korrózióálló acélok csoportjait! (4 p)

Ferrites · martenzites · ausztenites · duplex (ferrit+ausztenit). (+ kiválásosan keményíthető, PH.)

### 1.5 Nitridálható szerkezeti acélok (fő ötvözők, tulajdonságok, alkalmazás) (4 p)

**Ötvözők:** Cr, Mo, **Al**, V (az Al kemény AlN-nitridet képez). **Tulajdonság:** kemény, kopás- és kifáradásálló felület, szívós mag, kis vetemedés. **Alkalmazás:** forgattyústengely, szelep, hengerpersely. Példa: **41CrAlMo7-10**.

### 1.6 Martenzites korrózióálló acélok (fő ötvözők, tulajdonságok, alkalmazás) (4 p)

**Ötvözők:** ~12–18% Cr + magas C (hogy edzhető legyen), Mo. **Tulajdonság:** edzhető, nagy keménység/kopásállóság, mágneses; a legkevésbé korrózióálló rozsdamentes. **Alkalmazás:** kések, csapágyak, szelepek, turbinalapát. Példa: **X46Cr13**.

### 1.7 Értelmezd a Grade 120-90-02 öntöttvas jelölést! (4 p)

Amerikai (ASTM A536) **gömbgrafitos öntöttvas** (ksi-ben): **120** ksi szakítószilárdság (≈827 MPa), **90** ksi folyáshatár (≈621 MPa), **02** = 2% nyúlás → nagy szilárdságú, kis nyúlású típus.

### 1.8 Értelmezd az Al7075 jelölést! (4 p)

**Al-ötvözet, 7xxx sorozat → fő ötvöző a cink (Zn)** (+ Mg, Cu); a **7075** nagy szilárdságú, hőkezelhető (kiválásosan keményíthető) repülőgépipari ötvözet.

### 1.9 Mi a mag (core) szerepe a homokformázásban? (4 p)

Az öntvény **belső üregeit, furatait** képezi; külön magkeverékből, magjelekre támaszkodva; öntés után eltávolítják.

### 1.10 Sorold fel a nyomásos öntés lépéseit! (4 p)

Forma zárása + kenés → fém **nagy nyomású** befröccsentése → dermedés utánnyomással → forma nyitása + kilökés → sorjázás/tisztítás.

---

## 2. rész – Technológia: Direkt (előre) sajtolás – extrudálás (15 pont)

### 2.1 Vázlat és az elemek megnevezése (9 p)

![Direkt sajtolás](../abrak/direkt-sajtolas.svg)

**Az eljárás:** az izzó **tuskót** a **recipiensbe (tokba)** helyezik, a **bélyeg (nyomólap)** nagy erővel a **matrica** nyílásán préseli át → folyamatos **profil** keletkezik.

**Elemek:** bélyeg (nyomólap), nyomótányér (dummy block), recipiens (tok), tuskó, matrica, kilépő profil.

**Direkt jellemző:** a **bélyeg és a kilépő anyag azonos irányba** mozog → a tuskó elcsúszik a tok falán → **nagy súrlódás** (nagyobb erő, mint indirektnél).

### 2.2 Hogyan gyártható varrat nélküli cső sajtolással? (3 p)

A matrica mögé **tüskét (tüskerudat, mandrel)** helyeznek: a bélyeg a fémet a matrica nyílása **és** a központi tüske közötti gyűrűs résen préseli át → **belül üreges, varrat nélküli cső** keletkezik. A tüske adja a furatot, a matrica a külső átmérőt.

### 2.3 Mi a hídmatrica (spider die)? (3 p)

A **hídmatrica (spider/porthole die)** üreges (zárt keresztmetszetű) profilok sajtolásához: a matricában lévő **hidak (bordák)** tartják a belső magot. A fémáram a hidaknál **szétválik**, majd a matrica **hegesztőkamrájában** a nagy nyomás és hő hatására **újra összeheged** → zárt, üreges profil (pl. téglalap-cső) tüske nélkül is.

💡 A hidak mögött "hegedési varratok" maradnak – ezért csak jól heghegedő anyagoknál (pl. alumínium) használják.

---

## 3. rész – Hegesztés: Védőgázos fogyóelektródás ívhegesztés (MIG/MAG, GMAW) (17 pont)

### 3.1 Vázlat + az eljárás elemei (9 p)

![MIG/MAG hegesztés](../abrak/gmaw-hegesztes.svg)

**Az eljárás:** a **folyamatosan adagolt huzalelektróda** és a munkadarab között **ív** ég; a huzal leolvad és adja a hozaganyagot; a **gázfúvókán** át áramló **védőgáz** zárja ki a levegőt.

**Elemek:** áramforrás (DC, kis U – nagy I), huzaltovábbító, **hegesztőpisztoly** (áramátadó/kontakt csúcs + **gázfúvóka**), **huzalelektróda**, **védőgáz**, ív, ömledék (varrat), munkadarab, földkábel.

### 3.2 Sorold fel a védőgázokat és fő tulajdonságaikat! (4 p)

| Gáz | Jelleg | Jellemző / alkalmazás |
|-----|--------|-----------------------|
| **Argon (Ar)** | inert | **MIG**, alumínium, ötvözött acél; stabil ív |
| **Hélium (He)** | inert | nagyobb hőbevitel, mélyebb beolvadás (vastag Al) |
| **CO₂** | aktív | **MAG**, ötvözetlen acél; olcsó, mély beolvadás, de fröcskölőbb |
| **Ar + CO₂ (keverék)** | aktív | **MAG**, acél; stabil ív + jó varratkép |
| **O₂ hozzáadás** | aktív | kis mennyiség a nedvesítés javítására |

💡 **MIG = inert (Ar/He), MAG = aktív (CO₂ / Ar-CO₂)** – a betű (I/A) árulja el.

### 3.3 Sorold fel a hegesztési folyamatot/varratminőséget befolyásoló paramétereket! (4 p)

- **Hegesztőáram** (a huzal-előtolással arányos) → beolvadás mélysége,
- **ívfeszültség** → a varrat szélessége/alakja,
- **hegesztési sebesség** → hőbevitel, varratgeometria,
- **huzal-előtolási sebesség**, **szabad huzalvég (stick-out)**,
- **védőgáz típusa és térfogatárama**,
- **pisztolyállás/szög**, polaritás.

💡 A fenti paraméterek adják a **hőbevitelt** (≈ U·I / v), ami a HHÖ-t és a varrat minőségét meghatározza.

---

## 4. rész – Anyagválasztás: Hajtórúd (connecting rod) (15 pont)

> Adat: 500×100×30 mm; belső égésű motorban; **közepes dinamikus** terhelés; felületi keménység **min. 50 HRC**; nagy sorozat.

### 4.1 Mi a hajtórúd feladata? (2 p)
A dugattyú egyenes vonalú mozgását a forgattyústengely forgómozgásává alakítja (a dugattyút köti a főtengelyhez).

### 4.2 Mik a fő igénybevételek? (2 p)
Váltakozó **húzó-nyomó** (lüktető, dinamikus) terhelés, **kifáradás**, a csapágyfelületeken (szemeknél) **kopás** (ezért a min. 50 HRC felületi keménység).

### 4.3 Melyik anyagcsoportot választod és miért? (2 p)
**Nemesíthető (edzhető-megereszthető) szerkezeti acél** – jó szilárdság–szívósság kombinációt ad a kifáradásos, dinamikus terheléshez; a csapágyfelületek külön keményíthetők.

### 4.4 Konkrét anyagjel(ek)? (2 p)
A listából: **41CrMo4** vagy **34CrNiMo6** (alternatíva: **50CrMo4, C60**). Közepes C-tartalmú, Cr-Mo(-Ni) nemesíthető acél.

### 4.5 A javasolt hőkezelés T–t diagramja (5 p)

**Nemesítés (edzés + magas megeresztés)**, a csapágyfelületeken kiegészítő **felületi edzés** (indukciós) a 50 HRC-ért:

![Nemesítés diagram](../abrak/hokezeles-nemesites.svg)

Ezt rajzold:
1. Hevítés A₃ fölé (~850 °C) + hőntartás → ausztenitesítés;
2. **edzés** (olaj) → martenzit;
3. **magas megeresztés** (~550–650 °C) → szívós, nagy folyáshatárú szövet (nemesített állapot);
4. (kiegészítés) a **csapágyszemek indukciós felületi edzése** → helyi 50 HRC.

> 🔑 **Miért nemesítés?** A hajtórúdnak a teljes keresztmetszetben kell nagy folyáshatár + szívósság a kifáradás ellen → nemesítés. A kopó felületeket külön keményítjük.

### 4.6 A gyártási folyamat vázlata (2 p)
Rúdanyag → **süllyesztékes kovácsolás** (szálirány követi az alakot – fontos a kifáradásnál!) → sorjázás → **nemesítés** → forgácsolás (szemek, furatok) → **felületi edzés** a csapágyfelületeken → finommegmunkálás → minőségellenőrzés. (Nagy sorozat → esetleg **repesztett / cracked** hajtórúd technológia.)

---

## 5. rész – Anyagválasztás: Esztergakés (forgácsoló szerszám) ⭐ (15 pont)

> Adat: lágyacél alkatrész forgácsolása (nagyolás, homlokesztergálás), 20×20×150 mm szerszám; nagy **dinamikus** mechanikai + nagy **hőterhelés**; nagy sorozat.

### 5.1 Mi az esztergakés feladata? (2 p)
Forgácsleválasztással anyagot távolít el a forgó munkadarabról (nagyolás, simítás); éle folyamatosan nyírja/leválasztja a forgácsot.

### 5.2 Mik a fő igénybevételek? (2 p)
Nagy **mechanikai terhelés** az élen (nyomás, ütés nagyoláskor), erős **kopás** (a forgács súrlódása), és **nagy hőmérséklet** az élen (akár 600–800 °C) → **melegkeménység** kell (ne lágyuljon el).

### 5.3 Melyik anyagcsoportot választod és miért? (2 p)
**Gyorsacél (HSS – high speed steel)**, mert **megtartja a keménységét magas hőmérsékleten is** (melegkeménység, "piros-kemény" ~600 °C-ig) – ez a forgácsoló élnek a döntő tulajdonság. (Nagyobb sebességnél keményfém lapka is jöhetne, de a listában gyorsacél van.)

### 5.4 Konkrét anyagjel(ek)? (2 p)
A listából: **HS18-0-1** (klasszikus W-gyorsacél) vagy **HS6-5-3-8 / HS10-4-3-10** (W-Mo-Co gyorsacél, nagyobb melegkeménység). A jelölés: HS után **W-Mo-V-Co** % sorrendben.

### 5.5 A javasolt hőkezelés T–t diagramja (5 p)

**Gyorsacél hőkezelés = lépcsős hevítés → nagyon magas ausztenitesítés → (lépcsős) edzés → MÉLYHŰTÉS → HÁROMSZORI megeresztés (másodlagos keménység):**

![Gyorsacél hőkezelési diagram](../abrak/hokezeles-gyorsacel.svg)

Ezt rajzold (a gyorsacél speciális, többlépcsős ciklusa):
1. **Lépcsős (fokozatos) hevítés** – 1-2 **előmelegítő lépcső** (~550 °C, ~850 °C), mert a gyorsacél rossz hővezető és repedékeny → nem szabad hirtelen hevíteni;
2. **nagyon magas ausztenitesítés** (~1200–1280 °C!), **rövid** hőntartással – hogy a sok W/Mo/V-karbid oldódjon (de a szemcse ne durvuljon);
3. **edzés közbenső (lépcsős/fokozatos) hűtéssel** (pl. sófürdő, majd levegő) → martenzit + sok **maradékausztenit** (a feszültségrepedés elkerülésére nem hűtünk egyből hidegvízbe);
4. **mélyhűtés** (~ −80 °C alá) → a **maradékausztenit** nagy részét martenzitté alakítja (méretstabilitás, nagyobb keménység);
5. **háromszori megeresztés** ~550–570 °C-on → **másodlagos keménység** (finomkarbid-kiválás) + minden megeresztés a frissen keletkezett (az előzőnél visszamaradt) martenzitet is megereszti.

> 🔑 **Miért három megeresztés + mélyhűtés?** Minden megeresztéskor a maradékausztenit egy része martenzitté alakul (hűléskor), amit a **következő** megeresztés ereszt meg → így lesz a végén tiszta, megeresztett, feszültségmentes szövet. A **mélyhűtés** ezt segíti (már edzés után sok ausztenitet alakít át). A másodlagos keménység (W/Mo/V-karbidok kiválása) adja a **melegkeménységet** – ezért marad éles a kés forgácsoláskor is.

### 5.6 A gyártási folyamat vázlata (2 p)
Gyorsacél rúd → darabolás → (lágyított állapotban) **forgácsolás/köszörülés** az él kialakítása → **hőkezelés** (lépcsős hevítés + magas ausztenitesítés + edzés + mélyhűtés + háromszori megeresztés) → **élköszörülés** (végső geometria) → esetleg **bevonatolás** (TiN/TiAlN a kopásállóságért) → ellenőrzés.

---

## 🎯 Pontösszesítő

| Rész | Pont |
|------|------|
| 1. rész (10 kis kérdés) | 40 |
| 2. Technológia (direkt sajtolás) | 15 |
| 3. Hegesztés (MIG/MAG) | 17 |
| 4. Anyagválasztás (hajtórúd) | 15 |
| 5. Anyagválasztás (esztergakés) | 15 |
| **Összesen** | **102** |

---

[⬅️ 1. mintavizsga](1-mintavizsga.md) · [3. mintavizsga ➡️](3-mintavizsga.md)
