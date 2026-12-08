# 12. Képlékenyalakítás alapjai

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

---

## 🎯 Mit kell tudni?

Mi a képlékenyalakítás, mikor meleg és mikor hideg, mi történik közben az anyagban (szövetszerkezet!), és milyen alapfogalmakkal (alakítási szilárdság, alakíthatóság, folyási feltétel) írjuk le.

---

## 12.1 A képlékenyalakítás fogalma

> 🔑 **Képlékenység** = **maradó (irreverzibilis) alakváltozás anélkül, hogy az atomok közti kötés felszakadna** (az anyagfolytonosság megmarad).

A **képlékeny alakítás** jellemzői:

- **új geometriai alakot** hozunk létre,
- a test **tömege (térfogata) közel változatlan** marad (térfogatállandóság),
- **nem szakad meg az anyagfolytonosság** (nincs forgácsleválasztás),
- viszonylag **nagy alakváltozás**, ipari folyamat.

**Két cél egyszerre:**
1. **alakadás** (a kívánt forma),
2. **tulajdonságok befolyásolása** (szilárdság nő, szívósság/képlékenység változik).

---

## 12.2 Alakadási lehetőségek

| Mód | Lényeg | Szerszám / mozgás | Alakítóerő |
|-----|--------|-------------------|-----------|
| **Alakmásolás** | a kész alak a szerszámüreg **negatívja** | bonyolult szerszám, egyszerű mozgás, az egész térfogat egyszerre alakul | **nagy** |
| **Alakgenerálás** | a formát a szerszám **mozgáspályája** rajzolja ki | egyszerű szerszám, bonyolult mozgás, csak kis zóna alakul egyszerre | **kicsi** |

> 💡 Ez a kettősség végigvonul: pl. a süllyesztékes kovácsolás = alakmásolás (nagy erő, de gyors, sorozat); a szabadalakító kovácsolás vagy a fémnyomás = inkább alakgenerálás (kis erő, de lassú, egyedi).

---

## 12.3 Meleg-, félmeleg és hidegalakítás

A határ a **rekrisztallizációs hőmérséklet** (T_rekriszt), amit gyakran a olvadáspont (T_olv, abszolút skálán) arányában adnak meg:

| Eljárás | Hőmérséklet | Jellemző |
|---------|-------------|----------|
| **Melegalakítás** | T > T_rekriszt (≳ 0,6·T_olv) | lágyulás (megújulás, rekrisztallizáció), nagy alakváltozás |
| **Félmeleg** | T ≈ T_rekriszt (0,3–0,6·T_olv) | köztes |
| **Hidegalakítás** | T < T_rekriszt (≲ 0,3·T_olv) | keményedés, korlátozott alakváltozás |

### Melegalakítás ↔ hidegalakítás összevetés (fontos vizsgatáblázat!)

| Szempont | Melegalakítás | Hidegalakítás |
|----------|---------------|---------------|
| Alakítási szilárdság | **kicsi**, sebességfüggő | **nagy**, az alakváltozástól függ |
| Méretpontosság | rossz (IT12) | jó (IT7) |
| Felületi minőség | rossz (**reve**) | jó / nagyon jó |
| Alakíthatóság | **nem korlátozott** | **korlátozott** |
| Szerszám **mechanikai** terhelése | kicsi | **nagy** |
| Szerszám **hő**terhelése | **nagy** | kicsi |
| Energiaigény | nagy | kicsi |
| Súrlódás | nagy (~0,3) | kicsi (~0,1) |

> 🔑 **A kulcskülönbség oka a rekrisztallizáció:** melegen az anyag menet közben "újraépül" (lágyul), ezért korlátlanul és kis erővel alakítható, de reves és pontatlan. Hidegen keményedik → pontos és szép felületű, de korlátozott és nagy erőt igényel.

> 💡 **Buktató:** a melegalakítás **nem** azért "könnyű", mert az anyag "megolvad" – nem olvad meg! Csak a **rekrisztallizáció** oldja folyamatosan a keményedést.

---

## 12.4 Mi történik az anyagban? (szövetszerkezet)

- Az alakváltozást **csúsztató feszültség** hajtja: a **diszlokációk** mozognak a csúszási síkokon (csúszási rendszer = csúszási sík + irány).
- Alakítás hatására a **krisztallitok (szemcsék) elnyúlnak**, kialakul a **szálirány**; a szennyezők is az alakítás irányába rendeződnek.
- Hidegen a **diszlokációsűrűség nő** → **keményedés** (Frank–Read-forrás termeli a diszlokációkat).

> 🔑 **Keményedés (hidegalakítás):** több diszlokáció → nehezebb a további csúszás → nő a szilárdság, csökken a képlékeny alakváltozó képesség. Közelítőleg a szilárdságnövekmény a diszlokációsűrűség gyökével arányos:

$$\Delta\sigma = k\sqrt{\rho}$$

> 💡 **Szálirány (fontos!):** a kovácsolt alkatrész szálszerkezete az alkatrész alakját követi → ott erősebb, ahol a szálak nem szakadnak meg. Ezért **jobb a kovácsolt tengely/forgattyú, mint a forgácsolt**: a forgácsolás elvágja a szálakat, a kovácsolás követi a geometriát.

---

## 12.5 Alakítási szilárdság és alakíthatóság

| Fogalom | Mi ez? | Jel |
|---------|--------|-----|
| **Alakítási szilárdság** | a képlékeny alakváltozás **megindításához és fenntartásához** szükséges egyenértékű feszültség | $k_f$ [MPa] |
| **Alakíthatósági határ** | az az alakváltozás, amelynél **makroszkopikus károsodás (instabilitás/törés)** lép fel | — |

- $k_f = k_f(T, \varphi, \dot\varphi)$ – függ a hőmérséklettől, az alakváltozástól és annak sebességétől.
- 💡 **Ne keverd az alakítási szilárdságot az alakítási ellenállással!** Az **alakítási ellenállás** a *gépterhelést* adó **erő**-dimenziójú mennyiség (a feszültség × alakított felület), míg a $k_f$ **feszültség**-dimenziójú **anyagjellemző**.

### Valódi alakváltozás és térfogatállandóság

A valódi (logaritmikus) alakváltozások három főirányban, és a térfogat állandó:

$$\varphi_x = \ln\frac{a}{a_0}, \quad \varphi_y = \ln\frac{b}{b_0}, \quad \varphi_z = \ln\frac{c}{c_0}$$

$$\varphi_1 + \varphi_2 + \varphi_3 = 0 \quad \text{(térfogatállandóság)}$$

---

## 12.6 A folyás feltétele (mikor indul a képlékeny alakváltozás?)

A képlékeny alakváltozás akkor indul, amikor az **egyenértékű feszültség eléri a $k_f$ alakítási szilárdságot**. A gyakorlatban a **Huber–Mises–Hencky (HMH)** feltételt használjuk:

$$\bar\sigma_{HMH} = \frac{1}{\sqrt{2}}\sqrt{(\sigma_1-\sigma_2)^2 + (\sigma_1-\sigma_3)^2 + (\sigma_2-\sigma_3)^2}$$

Egyszerűsített (alakítástechnikai) folyási feltétel:

$$\sigma_1 - \sigma_3 = \beta \cdot k_f$$

ahol $\beta = 1$ sík feszültségi állapotra, és $\beta \approx 1{,}15$ sík alakváltozási állapotra.

> 💡 **Mohr-körös tanulság:** a legkevésbé a **tiszta nyírás** terheli a szerszámot (a $\sigma_1$ és $\sigma_3$ főfeszültség egyben a szerszámterhelés is). Ezért igyekeznek az alakítást nyírás-közeli feszültségállapotban tartani.

---

## 12.7 Alakíthatósági (törési) határgörbék

Két fontos határgörbe-fogalom:

1. **Törési határgörbe** (feszültségállapot-függő): minél "nyomottabb" (negatívabb) a feszültségállapot, annál nagyobb a törésig elviselt alakváltozás. A feszültségállapotot a $k = \dfrac{\sigma_1+\sigma_2+\sigma_3}{k_f}$ jellemző méri (zömítés → csavarás → szakítás).

2. **FLD (Forming Limit Diagram / Keller–Goodwin):** lemezeknél a két fő nyúlás ($\varepsilon_1$, $\varepsilon_2$) síkján megadja a biztonságos tartományt.

![FLD diagram](../abrak/fld-diagram.svg)

> 🔑 **FLD olvasása:** a görbe **alatt biztonságos**, **felette törés** (repedés). A görbét **Nakazima-próbával** veszik fel (különböző szélességű lemezcsíkokat domborítanak gömbbélyeggel a repedésig).

> 💡 **Hidrosztatikus nyomás jótékony:** minél nyomottabb az állapot (negatív $k$), annál többet bír törés nélkül az anyag. Ezért alakíthatók a rideg anyagok is nagy nyomás alatt (lásd a hidroformingot, 14. fejezet).

---

## ✅ Ellenőrző kérdések

1. Mi a képlékenyalakítás 3 fő jellemzője (az alak mellett)?
2. Hol a határ meleg- és hidegalakítás között, és mi történik eltérően az anyagban?
3. Töltsd ki fejből: meleg vs. hideg – pontosság, felület, alakíthatóság, energiaigény.
4. Mi a különbség az **alakítási szilárdság** ($k_f$) és az **alakítási ellenállás** között?
5. Mi az FLD, és hogyan olvasod (törés / biztonságos)?
6. Mi a szálirány, és miért jobb a kovácsolt alkatrész a forgácsoltnál?

<details>
<summary>🔎 Válaszok</summary>

1. Térfogat (közel) állandó, anyagfolytonosság megmarad, nagy maradó alakváltozás.
2. A rekrisztallizációs hőmérséklet; melegen lágyulás (rekrisztallizáció), hidegen keményedés (nő a diszlokációsűrűség).
3. Meleg: rossz pontosság/felület, nem korlátozott alakíthatóság, nagy energia; hideg: jó pontosság/felület, korlátozott alakíthatóság, kis energia.
4. $k_f$ = feszültség-dimenziójú anyagjellemző; az alakítási ellenállás = erő-dimenziójú, a gépterhelést adja (feszültség × felület).
5. Alakíthatósági határdiagram a lemez két fő nyúlására; a görbe alatt biztonságos, felette törés.
6. A szemcsék elnyúlásából adódó irányított szövet; a kovácsolás követi az alakot (nem vágja el a szálakat), a forgácsolás elvágja → a kovácsolt darab erősebb.

</details>

---

[⬅️ Előző](11-anyagvalasztas.md) · [Következő ➡️](13-terfogatalakitas.md)
