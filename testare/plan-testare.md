# Planul de testare a prototipului

Testele se fac în modul **Present** din Figma, cu scalarea „Fit width and height”.
Coloana **Rezultat** o completează testerul: ✅ trecut, ❌ problemă (cu descriere în secțiunea de mai jos).

| # | Scenariu | Pași | Rezultat așteptat | Rezultat |
|---|---|---|---|---|
| T1 | Autentificare | Pe 01, apasă „Autentificare” | Se deschide 02 | ✅ |
| T2 | Intrare ca oaspete | Pe 01, apasă „Continuă ca Oaspete” | Se deschide 02 | ✅ |
| T3 | Adăugare placă de bază | Pe 02, apasă „+ Adaugă Placă de Bază” | Se deschide 03 cu doar plăci LGA1700 | ✅ |
| T4 | Detalii piesă | Pe 03, apasă pe un card de produs | Se deschide 04 cu prețurile pe magazine | ✅ |
| T5 | Revenire la listă | Pe 04, apasă „← Înapoi la listă” | Revine la 03 | ✅ |
| T6 | Detectarea incompatibilității | Pe 04, apasă „+ Adaugă din Darwin” | Se deschide 05 cu alerta DDR5/DDR4 și bugetul depășit | ✅ |
| T7 | Corectare automată | Pe 05, apasă „Corectează automat configurația” | Se deschide 06, toate piesele compatibile | ✅ |
| T8 | Magazine și ridicare | Pe 06, apasă „Unde ridic piesele →” | Se deschide 07 cu adresele și stocul | ✅ |
| T9 | Meniul lateral | Pe 02, apasă pe fiecare element din meniul lateral | Fiecare deschide ecranul corect | ✅ |
| T10 | Bara de meniu | Pe orice ecran 02–10, apasă Fișier, Unelte, Setări, Ajutor | Se deschid 10, 11, 08, 09 | ✅ |
| T11 | Setări | Pe 08, apasă „Salvează setările” | Revine la 02 | ✅ |
| T12 | Configurații salvate | Pe 10, apasă „Deschide” la prima configurație | Se deschide 02 | ✅ |
| T13 | Scalare | Deschide prototipul pe alt ecran / alt calculator | Ecranul se vede întreg, nedecupat | ✅ |

## Probleme găsite

| # | Ecran | Descriere | Status |
|---|---|---|---|
| 1 | 02–10 | T4, T5, T8–T12 au picat la prima testare: s-a folosit o versiune veche a prototipului (code layer). Retestate în modul Present | Rezolvat, trec |
| 2 | 03 | Lipsește un buton separat „Detalii” pe cardul de produs | Propunere |
| 3 | Meniu lateral | „Configurator” și „Compatibilitate” pot fi confundate | Propunere |
