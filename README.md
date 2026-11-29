# PCPartPicker_Desktop

**PC Builder** este o aplicație desktop care adună într-un singur loc ofertele mai multor magazine de componente și te ajută să-ți configurezi propriul calculator: în limita bugetului, cu piese compatibile între ele și la cel mai mic preț. La final primești lista de piese grupată pe magazine, cu stocul din depozit și adresa de unde le poți ridica.

> 🔗 **Prototip interactiv Figma:** [Deschide prototipul](https://www.figma.com/proto/268BVeYuHsYd8VtuHD5gUC/PCPartPicker_Desktop?node-id=37-23918&starting-point-node-id=37%3A23918&scaling=scale-down)

![Spațiul de lucru principal](design/screenshots/02-spatiu-de-lucru.png)

## Scopul aplicației

Cine își asamblează un PC are de obicei trei probleme:

1. **Prețurile diferă** de la un magazin la altul, iar compararea manuală durează.
2. **Piesele nu se potrivesc** întotdeauna între ele (socket, tip de memorie, putere, dimensiuni), iar un începător nu știe de ce.
3. **Nu știi din ce magazin să le iei** și dacă sunt pe stoc.

PC Builder rezolvă toate trei într-o singură aplicație.

### Tipuri de utilizatori

| Utilizator | Ce caută |
|---|---|
| Începător | Un PC care „pur și simplu merge”, cu explicații clare pentru orice conflict |
| Gamer / creator de conținut cu buget fix | Cea mai bună performanță pentru suma pe care o are |
| Utilizator avansat | Compararea rapidă a prețurilor și a stocurilor între magazine |

## Funcționalități principale

### Selectarea componentelor pe categorii
- Catalog interactiv organizat pe categorii: CPU, GPU, placă de bază, RAM, SSD/HDD, sursă, carcasă și cooler.
- Căutare, filtre (chipset, format, preț) și opțiunea „arată doar piese compatibile”.

### Compararea prețurilor între magazine
- Prețul aceleiași piese în toate magazinele partenere, cu stocul și termenul de livrare.
- Evidențierea celui mai mic preț și a economiei față de cel mai scump magazin.

### Verificarea automată a compatibilității
- Detectarea automată a neconcordanțelor între componente (ex.: socket CPU incompatibil cu placa de bază, dimensiune GPU prea mare pentru carcasă, memorie DDR5 pusă pe placă DDR4).
- Calcularea consumului estimat de energie (TDP total) și avertizarea utilizatorului dacă sursa aleasă nu furnizează suficientă putere (W).
- Fiecare conflict vine cu **explicația motivului** și cu o sugestie de corectare.

### Bugetul și lista de cumpărături
- Bugetul setat de utilizator și prețul total actualizate în timp real, cu avertizare la depășire.
- Adăugarea, ștergerea sau înlocuirea rapidă a unei piese.
- Salvarea mai multor configurații și exportul listei în PDF.

### Magazine partenere și ridicare
- Planul de cumpărare optimizat: ce piesă iei din ce magazin.
- Stocul din depozit al fiecărui magazin, adresa, programul și traseul de ridicare.

### Șabloane predefinite
- Build-uri de pornire în funcție de buget și scop (ex.: „PC Gaming Buget”, „Office PC”).

## Membrii echipei

| Membru | Roluri | Contribuții principale |
|---|---|---|
| **Tataroi Roman** | Coordonator de proiect · Designer UI/UX · Programator front-end | Prototipul Figma (11 ecrane, navigare interactivă), structura repository-ului, documentația de design |
| **Sîrbu Iulian** („DarkMatter”, [DarkMatterAlpha](https://github.com/DarkMatterAlpha)) | Programator back-end · Tester | Specificarea funcționalităților și a logicii de compatibilitate, testarea prototipului |

Responsabilitățile detaliate sunt în [docs/roluri-echipa.md](docs/roluri-echipa.md).

## Prototipul (Figma)

Prototipul are 11 ecrane legate între ele. Fluxul principal de utilizare:

```
01 Autentificare → 02 Configurația curentă → 03 Selector placă de bază → 04 Detalii piesă
   → 05 Incompatibilitate și buget depășit → 06 Rezumat final → 07 Magazine partenere și ridicare
```

Din bara de meniu se ajunge la **08 Setări** (Setări), **09 Ajutor** (Ajutor), **10 Configurațiile mele** (Fișier) și **11 Comparare componente** (Unelte). Compararea se deschide și din detaliile piesei, cu butonul „⇄ Compară cu altă placă”.

| | |
|---|---|
| ![Autentificare](design/screenshots/01-autentificare.png) | ![Selector placă de bază](design/screenshots/03-selector-placa-de-baza.png) |
| ![Incompatibilitate](design/screenshots/05-incompatibilitate-buget.png) | ![Magazine partenere](design/screenshots/07-magazine-partenere.png) |

Descrierea fiecărui ecran: [design/ecrane.md](design/ecrane.md).

## Structura proiectului

```
PCPartPicker_Desktop/
├── README.md                  ← acest fișier
├── design/
│   ├── ecrane.md              ← descrierea ecranelor și a fluxului de navigare
│   └── screenshots/           ← capturile celor 11 ecrane din Figma
├── docs/
│   ├── plan-gantt.gan         ← planul Gantt (se deschide cu GanttProject)
│   └── roluri-echipa.md       ← rolurile și responsabilitățile echipei
└── testare/
    └── plan-testare.md        ← scenariile de testare a prototipului
```

## Instrumente utilizate

| Instrument | Pentru ce |
|---|---|
| **Figma** | Designul interfeței și prototipul interactiv |
| **Trello** | Panoul Kanban: Planificare, Design interfață, Funcționalități principale, Testare prototip |
| **GanttProject** | Planul cu sarcini și termene, 22 septembrie – 30 noiembrie 2026 ([docs/plan-gantt.gan](docs/plan-gantt.gan)) |
| **Google Docs** | Documentul de cerințe |
| **GitHub** | Documentație, capturi, colaborare prin commit-uri și pull request-uri |

> Prețurile, stocurile și adresele magazinelor din prototip sunt **simulate**.
