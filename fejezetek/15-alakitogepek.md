# 15. Alakítógépek

[⬅️ Vissza a tartalomjegyzékhez](../README.md)

---

## 🎯 Mit kell tudni?

Az alakítógépek **karakterisztika szerinti** felosztása – ez a fejezet fő vizsgalogikája. A gép adja az alakításhoz szükséges **erőt és energiát**, általában alternáló, egyenes vonalú mozgással.

---

## 15.1 A gépek felosztása karakterisztika szerint

> 🔑 **Három géptípus a "korlátozó mennyiség" szerint:** mi fogy el / mi szabja meg a löket végét?

```mermaid
flowchart TD
    G[Alakítógépek] --> E[Energia karakterisztikájú<br/>kalapácsok]
    G --> L[Elmozdulás/löket karakterisztikájú<br/>forgattyús sajtók]
    G --> F[Erő karakterisztikájú<br/>hidraulikus sajtók]
    style E fill:#ffe9b3,stroke:#d08700
    style L fill:#cfe8ff,stroke:#1565c0
    style F fill:#ffd1d1,stroke:#c62828
```

| Típus | A löketet mi szabja meg? | Tipikus gép |
|-------|--------------------------|-------------|
| **Energia karakterisztikájú** | egy adott **energiacsomag** (ütési energia) | **kalapácsok** |
| **Elmozdulás (löket) karakterisztikájú** | egy mechanizmus **pályája** (a löket geometriailag kötött) | **forgattyús / könyökemelős sajtók** |
| **Erő karakterisztikájú** | a kifejthető **maximális erő** | **hidraulikus sajtók** |

---

## 15.2 Energia karakterisztikájú gépek (kalapácsok)

- Egy meghatározott **ütési energiát** adnak le ütésenként; ezt az energiát el kell használni (alakítás + hő a szerszámban + veszteség).
- Jellemző: az **ütési energia** és a megengedett **maximális erő**.
- Sokféle működési elv (eséses, gőz/levegő/gáz hajtású, hidraulikus-gázrugós kalapács).

**Konstrukciók:**
- **Szabadalakító kalapács:** nyitott gépkeret, jó körüljárhatóság; a **medve és az üllő külön alapon**.
- **Süllyesztékes kalapács:** zárt gépkeret, pontos összevezetés (a pontos illesztés kell a süllyesztékhez).

**Modern kalapács jellemzői:** hosszú/rövid löket (1000 / 300 mm), kis olajmennyiség, nagy hidraulikus nyomás, **nitrogénpárna** expanziója gyorsít, nagy löketszám, ~7 m/s beütési sebesség.

**Ellenütős kalapács:** nagy süllyesztékes darabokhoz; a két medve a **levegőben ütközik** (M₁ és M₂ egymás felé) → kevésbé terheli a környezetet (nem az alapozásba megy a lökés). Mozgatás gőz/levegő/gáz (közvetlen) vagy acélheveder (közvetett).

**Csavarorsós (frikciós) sajtó:** nem önzáró, többbekezdéses menetes orsó; lendkerekes vagy direkt hajtás; ~0,1–1 m/s. (Energia-jellegű gép, de "sajtó" nevű.)

---

## 15.3 Elmozdulás (löket) karakterisztikájú gépek

- A **medve útja a mechanizmus geometriájából** adódik (pl. forgattyús hajtás) – a löket geometriailag kötött, az erő a löketen belül változik.
- Számos kinematikai megoldás (forgattyús, bütykös stb.).
- Üzemmód: folyamatos járatás **vagy** egyedi löketek.

**Könyökemelős sajtó:** **rövid úton nagy erő** (a könyök-mechanizmus az alsó holtpont közelében felsokszorozza az erőt). Tipikus: tubusfolyatás, érme dombornyomás. Lehet vízszintes és függőleges.

> 🔑 **A forgattyús/könyökemelős sajtó "löketkötött":** a szerszám mindig ugyanazt az utat teszi meg. Ezért kell a darabtérfogatot pontosan tartani (különben vagy nem töltődik ki, vagy túlterhel).

---

## 15.4 Erő karakterisztikájú gépek (hidraulikus sajtók)

- Tipikusan **hidraulikus sajtó**: a jellemző a kifejthető **maximális erő** (a löket a nyomás fenntartásáig tetszőleges).
- Példák:
  - **Kovácssajtó:** GN (giganewton) erőnagyságrend, emulzió, ~1000 bar;
  - **Extrudáló (sajtoló) sajtó:** ~10 MN, egy munkahenger, olaj.
- Előnyök: **jól vezérelhető**, akkumulátorokkal rugalmas; beállítható **kis erő – nagy sebesség** vagy **nagy erő – kis sebesség** (két tápegység: csavarszivattyú + fogaskerék-szivattyú).

---

## 15.5 Összefoglaló – melyiket mikor?

| Igény | Ajánlott gép | Miért? |
|-------|--------------|--------|
| Nagy energia, ütésszerű alakítás (kovácsolás) | **kalapács** (energia) | nagy ütési energia leadása |
| Pontos, ismételhető löket, sorozat (kivágás, sajtolás) | **forgattyús/könyökemelős sajtó** (löket) | geometriailag kötött, pontos út |
| Nagy, szabályozható erő, lassú folyamat (nagy kovácsdarab, extrudálás) | **hidraulikus sajtó** (erő) | nagy, jól vezérelhető erő |

> 💡 **Vizsga-összekötés:** a gép típusa visszahat a szövetre is (lásd 13.1): a **kalapács** fröccsöntő/hátrafolyató jellegű készrealakítást ad, a **sajtó** inkább statikus zömítő jellegűt. Tehát a gépválasztás az üregtöltés módját is befolyásolja.

---

## ✅ Ellenőrző kérdések

1. Mi a három géptípus karakterisztika szerint, és mi szabja meg a löketet mindegyiknél?
2. Melyik géptípushoz tartoznak a kalapácsok, és mi a jellemző mennyiségük?
3. Mi a különbség a szabadalakító és a süllyesztékes kalapács gépkerete között, és miért?
4. Mit tud a könyökemelős sajtó, és mire használják?
5. Miért "erő karakterisztikájú" a hidraulikus sajtó, és mi az előnye?
6. Mi az ellenütős kalapács előnye?

<details>
<summary>🔎 Válaszok</summary>

1. Energia (ütési energia), elmozdulás/löket (mechanizmus pályája), erő (max. erő).
2. Energia karakterisztikájú; ütési energia és megengedett max. erő.
3. Szabadalakító: nyitott keret, jó körüljárhatóság, külön alapozott medve/üllő; süllyesztékes: zárt keret, pontos összevezetés (kell a süllyesztékhez).
4. Rövid úton nagy erő (érmenyomás, tubusfolyatás); vízszintes/függőleges kivitel.
5. A kifejthető max. erő a jellemző; jól vezérelhető, beállítható erő–sebesség kombináció.
6. A medvék a levegőben ütköznek → kevésbé terheli a környezetet/alapozást.

</details>

---

[⬅️ Előző](14-lemezalakitas.md) · [Vissza a tartalomjegyzékhez](../README.md)
