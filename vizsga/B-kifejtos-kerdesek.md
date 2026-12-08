# 🅱️ Vizsga „B” rész – 2 kifejtős kérdés (definíció + ÁBRA)

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

> **Formátum:** 2 nagyobb kérdés, amelyeknél **le kell írni** a lényeget (definíció, működés, jellemzők) **ÉS ábrát kell rajzolni** hozzá.
> 💡 **Taktika:** mindig **először az ábra** (vázlat), aztán a szöveg hivatkozzon az ábra elemeire. Egy jól felcímkézett ábra önmagában sok pontot ér. Ne feledd a tengelyeket/megnevezéseket!

Minden mintánál megadom: **(1) mit rajzolj**, **(2) mit írj**. A kész ábrák az `abrak/` mappában megtekinthetők – ezeket gyakorold be kézzel!

---

## 📝 Kidolgozott kifejtős minták

### 1. Elektródás (bevont elektródás) ívhegesztés ⭐ (a tanár példája)

**🖍️ Rajzold:** a munkadarabot, a bevont elektródát, köztük az **ívet**, az áramforrást (kis U, nagy I), a keletkező **varratot**, a **salakréteget** és a **védőgázburkot** a bevonat elgőzölgéséből.

```
      elektróda (pálcahuzal)
         │  ▓ ← bevonat
         │▓▓
         ▼
       ~~~ív~~~   ← itt olvad meg az anyag (ömledék)
    ═══════════════  ← varrat + salak a tetején
    ▒▒▒ munkadarab ▒▒▒
```

**✍️ Írd le:**
- **Ömlesztő** ívhegesztés: a villamos **ív** (az elektróda és a munkadarab között) hője megolvasztja az alapanyagot és a leolvadó elektródát → közös ömledék → **varrat**.
- A **bevonat** szerepe: elgőzölögve **védőgázt** képez (kizárja a levegő O₂/N₂-jét), **salakot** ad (lassítja a hűlést, tisztít), ionizálja az ívteret (stabil ív), ötvözőket vihet be.
- Jellemző: **kézi**, olcsó, rugalmas, de lassú; minden helyzetben használható.
- Említsd a **hőhatásövezetet (HHÖ)** és a **hidegrepedés** veszélyét (előmelegítés, kis H-tartalmú elektróda).

---

### 2. Ellenállási ponthegesztés ⭐ (a tanár kiemelte: rajzzal!)

**🖍️ Rajzold:** két átlapolt lemez, két **rézelektróda** (fölül-alul), az **F összeszorító erő** (nyilak), az **I áram** útja, és középen a **hegfészek** (lencse). → lásd [`abrak/ellenallasi-ponthegesztes.svg`](../abrak/ellenallasi-ponthegesztes.svg)

**✍️ Írd le:**
- **Sajtoló** hegesztés: a két lemezt rézelektródák közé fogjuk és **F erővel** összeszorítjuk, nagy **I áramot** vezetünk át.
- A legnagyobb **átmeneti ellenállás a két lemez érintkezésénél** van → a Joule-hő ($Q = I^2 R t$) ott fejlődik → az anyag ott olvad meg → **hegfészek**.
- Áram ki, **nyomás fenn** → a hegfészek megdermed.
- Három paraméter: **áram (I), idő (t), elektródaerő (F)**.
- Alkalmazás: **karosszériagyártás** (gyors, automatizálható, nincs hozaganyag).

---

### 3. A vas–szén állapotábra

**🖍️ Rajzold:** a tengelyeket (x: % C 0–6,67; y: °C), a likvidusz/szolidusz vonalakat, az **A₁ = 723 °C** eutektoidos vonalat, az **A₃ (GS)** és **A_cm (ES)** vonalakat, és jelöld az **S (0,8% C), E (2,14% C), C (4,3% C)** pontokat. → lásd [`abrak/vas-szen-diagram.svg`](../abrak/vas-szen-diagram.svg)

**✍️ Írd le:**
- A fő fázisok/szövetek: ferrit (α), ausztenit (γ), cementit (Fe₃C), perlit, ledeburit.
- **Eutektoidos átalakulás** (723 °C, 0,8% C): γ → α + Fe₃C → perlit.
- Az **E pont (2,14% C)** választja el az acélt (<) az öntöttvastól (>).
- Tendencia: több szén → több cementit → keményebb, de ridegebb.

---

### 4. Mélyhúzás

**🖍️ Rajzold:** a bélyeget (punch), a húzógyűrűt/matricát (die), a **ráncgátlót** (blank holder), a terítéket és a kialakuló pohár alakot. → lásd [`abrak/`] (saját vázlat a 14. fejezet alapján)

**✍️ Írd le:**
- Sík lemezből húzó igénybevétellel üreges test.
- **Ráncgátló** a perem ráncosodása ellen; hibák: **ráncosodás** (tangenciális nyomófeszültség) és **fülesedés** (anizotrópia).
- Ráncgátlóerő hangolása: túl kicsi → ránc; túl nagy → fenékszakadás.

---

### 5. Alakítás rugalmas szerszámmal / robbantásos alakítás / hidroforming

Ha lemezalakítás jön kifejtősnek, a **speciális eljárások** (14. fejezet) is eshetnek. Mindegyiknél:
**🖍️ Rajzold** a szerszámot + a nyomás/energia forrását (gumidugó / vízben terjedő lökéshullám / folyadéknyomás), **✍️ írd le** az elvet és a jellemzőt (pl. hidroforming: 80–450 MPa folyadéknyomás, egyenletes alakváltozás, kis visszarugózás).

---

## 🎯 Hogyan építsd fel a kifejtős választ? (sablon)

```mermaid
flowchart TD
    A[1. Definíció egy mondatban<br/>mi ez, melyik csoportba tartozik] --> B[2. Felcímkézett ÁBRA]
    B --> C[3. Működés az ábra elemeire hivatkozva]
    C --> D[4. Jellemzők / paraméterek]
    D --> E[5. Alkalmazás + tipikus hiba/buktató]
```

> 🔑 **Pontszerzés:** definíció → ábra → működés → jellemzők → alkalmazás. Ha a sorrend megvan, nehéz pontot veszíteni.

---

[⬅️ A rész](A-kis-kerdesek.md) · [C rész ➡️](C-anyagvalasztas.md)
