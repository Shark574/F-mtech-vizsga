# 14. Lemezalakító eljárások

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

---

## 🎯 Mit kell tudni?

A **lemezalakítás** (a vastagság közel állandó marad): vágás/kivágás, hajlítás, mélyhúzás, fémnyomás, és a **speciális/nagyenergiájú** eljárások (hidroforming, szuperképlékeny alakítás stb.).

---

## 14.1 Lemezek vágása, kivágása, lyukasztása

| Művelet | A hasznos darab |
|---------|-----------------|
| **Kivágás** | a **kivágott** darab az alkatrész (a lemez a hulladék) |
| **Lyukasztás** | a kivágott darab a **hulladék** (a lemez marad meg) |

- Méretek: a **lyuk** méretét a **bélyeg**, a **kieső darab** méretét a **matrica** adja.
- Egyéb változatok: szétválasztás, perforálás, hasítás, kicsípés, bevágás.

### Vágórés (a legfontosabb paraméter)

> 🔑 **A vágórés** (bélyeg és matrica közti hézag) döntő:
> - **túl kicsi** → nő a vágóerő és a kopás, csökken a szerszámélettartam;
> - **túl nagy** → begyűri a lemezt, sorjásodik, szélső esetben szakadás.

A vágott felület jellegzetes zónái (felülről lefelé): **alakváltozott → fényes (nyírt) → eltört (letört) felület → sorja**. A folyamat: rugalmas → képlékeny alakváltozás → repedés keletkezés és terjedés → törés.

- **Sávterv:** a kivágandó darabok elrendezése a szalagon úgy, hogy a **hulladék minimális** legyen.
- **Finomkivágás:** élnyomó gyűrűvel + ellennyomással tiszta, sorjamentes, teljes vastagságban fényes vágott felület.

---

## 14.2 Lemezhajlítás

- A lemezt él mentén hajlítjuk; a **külső szál nyúlik, a belső zömül**, a középen a **semleges szál**.
- Fő jelenség a **visszarugózás** (a rugalmas összetevő miatt a darab részben visszanyílik) → túlhajlítással kompenzálják.

---

## 14.3 Mélyhúzás

> **Mélyhúzás:** sík lemezből (teríték) **húzó igénybevétellel üreges testet** állítunk elő (pl. pohár, karosszériaelem). A termék nem feltétlenül tengelyszimmetrikus.

**Fő szerszámelemek:** bélyeg (punch), húzógyűrű/matrica (die), **ráncgátló (blank holder)**.

### Két tipikus hiba

| Hiba | Ok | Védekezés |
|------|-----|-----------|
| **Ráncosodás** | a teríték peremén **tangenciális nyomófeszültség** → helyi instabilitás (ránc) | **ráncgátló** megfelelő erővel |
| **Fülesedés** | a lemez **anizotrópiája** (irányfüggő tulajdonság) → a perem hullámos | textúra/anyag megválasztása |

> 💡 **Mikor NEM kell ráncgátló?** Ha a lemez elég vastag: **D/s < 20** esetén (vastag lemez) nem hajlamos ráncosodásra. (D = terítékátmérő, s = lemezvastagság.)

> 🔑 **A ráncgátlóerő hangolása kényes:** túl kicsi → ráncosodás; túl nagy → a bélyeg kiszakítja a feneket (a lemez nem tud a gyűrű alól utánfolyni). A megfelelő érték a kettő között van.

---

## 14.4 Fémnyomás

A forgó bélyeghez (mandrelhez) **görgővel/szerszámmal** fokozatosan rásimítjuk a forgó lemeztárcsát → forgástest (pl. tál, lámpabúra). Lehet kézi és gépesített (CNC).

---

## 14.5 Speciális és nagyenergiájú lemezalakító eljárások

| Eljárás | Lényeg | Jellemző |
|---------|--------|----------|
| **Alakítás rugalmas szerszámmal** | az egyik "szerszámfél" **gumi/rugalmas** (pl. gumidugó) | egyoldali kemény szerszám elég |
| **Robbantásos alakítás** | **vízben terjedő robbanási lökéshullám** alakít (levegő kiszivattyúzva) | kis darabszám, **nagy** lemezvastagság (~25 mm) és átmérő (~3,6 m) |
| **Elektrohidraulikus / mágneses impulzus** | gyorsan változó nagyenergiájú (mágneses) tér | kis méret, akár ~400 MPa |
| **Nyújtvahúzás** | a lemezt alakítás előtt kissé **meghúzzák** (feszültségmező) | kisebb erő, egyenletesebb alakváltozás, **kisebb visszarugózás** |

### Szuperképlékeny alakítás

> **Szuperképlékenység:** nagyon nagy (akár több száz %-os) alakváltozás törés nélkül.

**Feltételei/jellemzői:**
- **kis szemcseméret** (< ~10 μm),
- **kis alakváltozási sebesség** (10⁻⁵…10⁻¹ s⁻¹),
- kis folyási feszültség, nagy alakváltozó képesség,
- erős **alakváltozási sebesség érzékenység**: az $m$ kitevő nagy (m > 0,5), a feszültség-alakváltozási sebesség kapcsolat:

$$\sigma = k \cdot \dot\varepsilon^{\,m}$$

**Mechanizmus:** **szemcsehatár menti elcsúszás** – a szemcsék elcsúsznak, kitöltik az üregeket, majd a szerkezet "helyreáll", és a folyamat ismétlődik.

**Előnyök:** kis szerszámozási költség (egyszerű, öntött szerszám), nagy panelek, kiváló felületi minőség, nincs maradó feszültség/visszarugózás, bonyolult geometria, súlycsökkentés.

**Változatai:** üreges alakítás, buborékos alakítás, ellennyomásos alakítás, **diafragma alakítás** (egy szuperképlékeny segédlemez alakít egy nem szuperképlékeny lemezt – pl. repülőgép-alkatrész).

### Hidroforming (folyadéknyomásos alakítás)

> **Hidroforming:** hidraulikus **folyadéknyomással** (kb. 80–450 MPa) alakítunk; bonyolult, merev darabokhoz (autó-/kerékpárváz, csővázak).

**Csőalakítás nyomásszintek szerint:**

| Eljárás | Nyomás | Jellemző |
|---------|--------|----------|
| **Kisnyomású** | p_max ≈ 48 MPa | folyamatos szerszámzárás + nyomásnövekedés; kis anyagelmozdulás, állandó falvastagság |
| **Nagynyomású** | ~140–690 MPa | a szerszám végig zárt; fontos az alakváltozás, kenőanyag kell, **vastagságcsökkenés** |
| **Többszörös nyomású** | ~69–173 MPa | kombinált; kisebb alakítógép |

**Egyéb:** duzzasztó alakítás, harmonikaszerű alakítás, **lemez-hidroforming** és **mélyhúzás hidroforminggal** (a víznyomás egyenletes alakváltozást, kis visszarugózást ad; cserébe drága gép, hosszú ciklusidő), **hidropiercing** (lyukasztás a hidroforming közben), **kétterítékes eljárás** (két lemezt egyszerre fúj fel üreges darabbá).

> 🔑 **Miért jó a folyadéknyomás?** Egyenletesen terheli a lemezt (nincs merev ellenszerszám az egyik oldalon) → **egyenletes alakváltozás, kisebb visszarugózás**, és a **hidrosztatikus nyomás** miatt nagyobb szilárdságú/ridegebb anyagok is alakíthatók (vö. 12.7 – a nyomott állapot növeli az alakíthatóságot).

---

## ✅ Ellenőrző kérdések

1. Kivágás vs. lyukasztás – melyik a hasznos darab? Mit ad a bélyeg és mit a matrica?
2. Miért kritikus a vágórés? Mi történik túl kicsi/nagy résnél?
3. Mi a ráncgátló szerepe mélyhúzásnál? Mikor nem kell?
4. Mi okozza a fülesedést és a ráncosodást?
5. Mik a szuperképlékenység feltételei, és mi a mechanizmusa?
6. Mi a hidroforming, és miért ad egyenletes alakváltozást?
7. Mi a nyújtvahúzás előnye?

<details>
<summary>🔎 Válaszok</summary>

1. Kivágásnál a kivágott darab hasznos, lyukasztásnál a lemez; a lyuk méretét a bélyeg, a kieső darabét a matrica adja.
2. Túl kicsi: nagy erő/kopás, kis élettartam; túl nagy: begyűrődés, sorja, törés.
3. Megakadályozza a perem ráncosodását; D/s < 20 (vastag lemez) esetén nem kell.
4. Fülesedés: anizotrópia; ráncosodás: a peremben ébredő tangenciális nyomófeszültség.
5. Kis szemcse (<10 μm), kis alakváltozási sebesség, nagy m (>0,5); mechanizmus: szemcsehatár menti elcsúszás.
6. Folyadéknyomásos alakítás; egyenletesen terheli a lemezt, nincs merev ellenszerszám → egyenletes alakváltozás, kis visszarugózás.
7. Kisebb alakítóerő, egyenletesebb alakváltozás, kisebb visszarugózás.

</details>

---

[⬅️ Előző](13-terfogatalakitas.md) · [Következő ➡️](15-alakitogepek.md)
