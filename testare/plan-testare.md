# Planul de testare a prototipului

Testele se fac în modul **Present** din Figma, cu scalarea „Fit width and height”.
Coloana **Rezultat** o completează testerul: ✅ trecut, ❌ problemă (cu descriere în secțiunea de mai jos).

| # | Scenariu | Pași | Rezultat așteptat | Rezultat |
|---|---|---|---|---|
| T1 | Autentificare | Pe 01, apasă „Autentificare” | Se deschide 02 | ✅ |
| T2 | Intrare ca oaspete | Pe 01, apasă „Continuă ca Oaspete” | Se deschide 02 | ✅ |
| T3 | Adăugare placă de bază | Pe 02, apasă „+ Adaugă Placă de Bază” | Se deschide 03 cu doar plăci LGA1700 | ✅ |
| T4 | Detalii piesă | Pe 03, apasă pe un card de produs | Se deschide 04 cu prețurile pe magazine | ❌ |
| T5 | Revenire la listă | Pe 04, apasă „← Înapoi la listă” | Revine la 03 | ❌ |
| T6 | Detectarea incompatibilității | Pe 04, apasă „+ Adaugă din Darwin” | Se deschide 05 cu alerta DDR5/DDR4 și bugetul depășit | ✅ |
| T7 | Corectare automată | Pe 05, apasă „Corectează automat configurația” | Se deschide 06, toate piesele compatibile | ✅ |
| T8 | Magazine și ridicare | Pe 06, apasă „Unde ridic piesele →” | Se deschide 07 cu adresele și stocul | ❌ |
| T9 | Meniul lateral | Pe 02, apasă pe fiecare element din meniul lateral | Fiecare deschide ecranul corect | ❌ |
| T10 | Bara de meniu | Pe orice ecran 02–10, apasă Fișier, Unelte, Setări, Ajutor | Se deschid 10, 05, 08, 09 | ❌ |
| T11 | Setări | Pe 08, apasă „Salvează setările” | Revine la 02 | ❌ |
| T12 | Configurații salvate | Pe 10, apasă „Deschide” la prima configurație | Se deschide 02 | ❌ |
| T13 | Scalare | Deschide prototipul pe alt ecran / alt calculator | Ecranul se vede întreg, nedecupat | ✅ |

## Probleme găsite

| # | Ecran | Descriere | Status |
|---|---|---|---|
| T4 | 03 | Nu se deschide 04 cu preturile pe magazine | ❌ |
| T5 | 04 | Nu se revine la lista | ❌ |
| T8 | 06 | Nu este asa buton "Unde ridic piesele" | ❌ |
| T9 | 02 | Nici un element nu se deschide | ❌ |
| T10 | 02-10 | Nici unul nu se deschide | ❌ |
| T11 | 08 | Nu merge | ❌ |
| T12 | 10 | Nu lucreaza | ❌ |
