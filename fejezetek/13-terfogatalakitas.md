# 13. Térfogatalakító eljárások (kovácsolás, hengerlés, folyatás, húzás)

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

---

## 🎯 Mit kell tudni?

A **térfogatalakító** eljárások logikája és fő típusai. Itt a **darab vastagsága változik**, és a felület kicsi az alakított térfogathoz képest.

> 🔑 **Térfogat- vs. lemezalakítás:**
> - **Térfogatalakítás:** kis felület/térfogat arány, a **vastagság változik** (kovácsolás, hengerlés, folyatás, húzás).
> - **Lemezalakítás:** nagy felület/térfogat arány, a **vastagság közel állandó** (kivágás, hajlítás, mélyhúzás – lásd 14. fejezet).

---

## 13.1 Kovácsolás

| Típus | Jellemző |
|-------|----------|
| **Szabadalakító kovácsolás** | a minőség a **kovács ügyességétől** függ; sok univerzális szerszám, nagy mozgástér; egyedi gyártás, kissorozat, anyagelosztás |
| **Süllyesztékes kovácsolás** | a minőséget a **gép/szerszám** adja; csak célszerszám; **nagysorozat** |

**Szabadalakító műveletek:** durva nagyolás, jelölés, **nyújtás**, simítás, zömítés; továbbá gyűrűkovácsolás.

### A süllyesztékes kovácsolás lépései (sorrend!)

```mermaid
flowchart LR
    D[Darabolás] --> H[Hevítés] --> E[Előalakítás] --> K[Készrealakítás]
    K --> S[Sorjázás] --> KA[Kalibrálás] --> HK[Hőkezelés] --> R[Revétlenítés] --> M[Minőségellenőrzés]
```

1. **Darabolás** (vágás/törés/forgácsolás, 3–4% térfogatszórás).
2. **Hevítés** (indukciós vagy kamrás kemence).
3. **Előalakítás** – mindig a **szálirány megtartásával**; anyagelosztás a kész alakhoz.
4. **Készrealakítás** – a géptől függ a jellege (sajtó: zömítő; kalapács: fröccsöntő/hátrafolyató).
5. **Sorjázás** (kivágó-lyukasztó művelet, a felesleges sorja eltávolítása).
6. **Kalibrálás** – a sorjázás okozta deformációt korrigálja.
7. **Hőkezelés**, **revétlenítés** (savas pác / homok-, sörétfúvatás), **minőségellenőrzés**.

> 🔑 **A sorja (flash) szerepe:** az üregtöltés végén az anyagnak a sorjahézagba kell préselődnie – ez tölti ki tökéletesen a vésetet. Ezért az **alakítóerő a folyamat végén meredeken felszökik** (üregtöltés → sorjakihajtás).

> 💡 **Szálirány a kovácsolásnál – visszatérő vizsgapont:** az előalakítás célja, hogy a szálirány a kész alkatrész kontúrját kövesse (ne vágja el). Ezért a tengely-/tárcsaszerű darabokat anyagelosztó előalakítással készítik elő.

**Egyéb kovácsoló eljárások:** vízszintes süllyesztékes kovácsolás (nagy sorozat, duzzasztás rúdból), **kovácshengerlés** (a szerszám profilját hengerfelületre képezi), **körkovácsolás**, **támolygó (orbitális) alakítás** (kör/spirál pályán mozgó szerszám, kis érintkezés → kis erő, közel hidrosztatikus állapot), **redukálás** (fej meg nem zömül, szegecselés; feltétel H/D < 2,4).

---

## 13.2 Folyató eljárások

A rudat/tárcsát **matricán/bélyegen** átpréselve alakítjuk:

| Folyatás | Az anyag mozgása a bélyeghez képest |
|----------|-------------------------------------|
| **Előrefolyatás** | a bélyeggel **azonos** irányba |
| **Hátrafolyatás** | a bélyeggel **ellentétes** irányba (pl. tubus, fémdoboz) |
| **Kombinált** | mindkettő egyszerre |

- **Redukálás ↔ folyatás:** ha a redukálás feltétele nem teljesül (a fej kihajolna), a **fejet meg kell támasztani** → folyatás.

### Bélyeg- és matricaméretezés (két határ)

A bélyegnél **két tönkremeneteli határ** van:

1. **Szilárdsági** (feszültséggyűjtő helyek),
2. **Kihajlási** határ (Euler-féle kritikus erő):

$$F_{krit} = \frac{\pi^2 \cdot I \cdot E}{\left(\dfrac{l}{\kappa}\right)^2}, \qquad F < F_{krit}$$

ahol $\kappa$ a megfogástól függő tényező (befogási mód). A matricát vastagfalú csőként modellezik (tipikus $D/d = 4\text{–}5$).

---

## 13.3 Sajtolás (extrudálás)

A tuskót zárt üregből résen/matricán préseljük át → **hosszú profil** (pl. alumínium profilok).

| Típus | Lényeg |
|-------|--------|
| **Direkt sajtolás** | a bélyeg és az anyag **azonos** irányba mozog (nagy súrlódás a falon) |
| **Indirekt sajtolás** | a matrica jön a tuskó felé, a tuskó nem mozog a falhoz képest (kisebb súrlódás) |

---

## 13.4 Rúd- és dróthúzás

- A rudat/drótot **húzógyűrűn (matricán)** húzzuk át → csökken az átmérő, nő a hossz.
- Dróthúzásnál több fokozat (egyre kisebb gyűrűk) egymás után.
- A húzógyűrűk tipikusan **keményfémből** (WC-Co) készülnek a nagy kopás miatt.

---

## 13.5 Hengerlés

> ⚠️ **A hengerlés térfogatalakítás** (a diákon külön kiemelve!), noha lemezt is gyártunk vele – mert a **vastagság változik**.

- Bugából **szalag/lemez**; lehet **meleg-** és **hideghengerlés**.
- **Behúzás feltétele:** a súrlódásnak nagyobbnak kell lennie a visszacsúsztató komponensnél:

$$\mathrm{tg}\,\alpha < \mu$$

ahol $\alpha$ a megharapási szög, $\mu$ a súrlódási tényező. (Ha a henger nem "harapja be" az anyagot, nincs hengerlés.)

- Lemezvastagság: durvalemez 4–60 mm, finomlemez 0,2–4 mm.
- **Hengerszékek:** duó, trió, kvartó (munkahenger + **támasztóhenger**), többhengeres (pl. 20 hengeres). A támasztóhengerek a vékony munkahenger lehajlását akadályozzák.

**Különleges hengerlések:** profilhengerlés, menethengerlés, és a **csőgyártás Mannesmann-eljárással** (ferde hengerek a tömör tuskót "szétnyitják" a közepén → cső), **pilgerezés** (csőnyújtás).

---

## ✅ Ellenőrző kérdések

1. Mi a különbség a térfogat- és a lemezalakítás között?
2. Sorold fel a süllyesztékes kovácsolás lépéseit (sorrendben)!
3. Mi a sorja szerepe, és miért szökik fel az erő a folyamat végén?
4. Miért fontos a szálirány, és hogyan tartják meg?
5. Mi a hengerlés behúzási feltétele, és mit jelent?
6. Mi a Mannesmann-eljárás?
7. Előre- vs. hátrafolyatás – mi a különbség?

<details>
<summary>🔎 Válaszok</summary>

1. Térfogat: kis felület/térfogat, vastagság változik; lemez: nagy felület/térfogat, vastagság közel állandó.
2. Darabolás → hevítés → előalakítás → készrealakítás → sorjázás → kalibrálás → hőkezelés → revétlenítés → minőségellenőrzés.
3. A sorja hézagába préselődve biztosítja a tökéletes üregtöltést; a sorjakihajtás miatt az erő a végén meredeken nő.
4. Mert a szálirány mentén erősebb az anyag; az előalakítás az alak kontúrjához illeszti (nem vágja el a szálakat).
5. tg α < μ; a súrlódás behúzza az anyagot a hengerek közé.
6. Ferde hengerek a tömör tuskót lyukasztva csövet gyártanak.
7. Előre: az anyag a bélyeggel azonos irányba folyik; hátra: ellentétes irányba (pl. tubus).

</details>

---

[⬅️ Előző](12-keplekenyalakitas-alapjai.md) · [Következő ➡️](14-lemezalakitas.md)
