# Ecranele prototipului

Toate ecranele au 1600 × 1280 px și folosesc același layout: bara de titlu Windows, bara de meniu (Fișier, Unelte, Setări, Ajutor), meniul lateral de navigare și bara de stare de jos.

**Stil:** temă întunecată (albastru-închis `#0D1120` / `#182642`), accent verde `#86EFAC` pentru acțiuni și „compatibil”, roșu pentru conflicte, font **DM Sans**.

| # | Ecran | Ce conține | Captură |
|---|---|---|---|
| 01 | Autentificare | Login cu email/parolă, „Continuă ca Oaspete”, creare cont | [PNG](screenshots/01-autentificare.png) |
| 02 | Spațiu de lucru principal | Configurația curentă pe 8 categorii (cooler inclus cu procesorul), total, consum estimat, buget, filtre pe magazine | [PNG](screenshots/02-spatiu-de-lucru.png) |
| 03 | Selector placă de bază | Doar plăcile compatibile cu procesorul ales, filtre (chipset, format, preț, memorie), stoc | [PNG](screenshots/03-selector-placa-de-baza.png) |
| 04 | Detalii piesă | Prețul în 5 magazine, stoc, livrare, specificații, verificarea compatibilității cu configurația | [PNG](screenshots/04-detalii-piesa.png) |
| 05 | Incompatibilitate și buget depășit | Alertă RAM DDR5 pe placă DDR4, buget depășit, „Corectează automat configurația” | [PNG](screenshots/05-incompatibilitate-buget.png) |
| 06 | Rezumat final și export | Fișa tehnică (8 componente), planul de cumpărare pe magazine, export PDF, cod de configurație | [PNG](screenshots/06-rezumat-final.png) |
| 07 | Magazine partenere și ridicare | Piesele de ridicat din fiecare magazin, stoc în depozit, adrese, traseu pe hartă | [PNG](screenshots/07-magazine-partenere.png) |
| 08 | Setări | Cont, limbă, monedă, temă, magazine incluse, notificări de preț și stoc | [PNG](screenshots/08-setari.png) |
| 09 | Ajutor | Ghid rapid în 4 pași, întrebări frecvente, contact suport | [PNG](screenshots/09-ajutor.png) |
| 10 | Configurațiile mele | Configurații salvate cu starea lor, șabloane predefinite | [PNG](screenshots/10-configuratiile-mele.png) |
| 11 | Comparare componente | Două plăci de bază față în față pe 10 criterii, valoarea mai bună evidențiată, recomandare | [PNG](screenshots/11-comparare-componente.png) |

## Navigarea

```
01 Autentificare ──► 02 Configurația curentă
                        │  „+ Adaugă Placă de Bază”
                        ▼
                     03 Selector placă de bază ──► 04 Detalii piesă
                        │  „+ Alege”                 │  „+ Alege” / „+ Adaugă din Darwin”
                        ▼                            ▼
                     05 Incompatibilitate și buget depășit
                        │  „Corectează automat” / „Vizualizează rezumatul final”
                        ▼
                     06 Rezumat final ──► 07 Magazine partenere („Unde ridic piesele →”)
```

**Navigare globală:**
- Meniul lateral: Configurator → 02, Catalog Piese → 03, Compatibilitate → 05, Magazine Partenere → 07.
- Bara de meniu: Fișier → 10, Unelte → 11, Setări → 08, Ajutor → 09.
- Detalii piesă (04) → „⇄ Compară cu altă placă” → 11; din 11, „Alege” duce la 05.
