# Házi praktikák – környezetbarát tisztítás és javítás
**Sablon:** 2 – Webapp / prototípus · **Dátum:** 2026-12-12

## Cél és közönség
Laikus háztartások, gyors „mivel tisztítsam / hogyan javítsam ezt?” kérdésekre; a házi praktikák könyvek böngészhető, ellenőrzött változata.

## Kimenet
`szervora/index.html` (URL: `…/szervora/`) – egyfájlos HU/EN oldal ezen a repón (GitHub Pages), mobilra optimalizálva.

## Ami megvan (hivatkozások, nem másolat)
Nincs saját anyag; az első tételeket Claude írja meg saját szavaival (könyvből nem másol).
Biztonsági háttér: közismert vegyszer-összeférhetetlenségek (hipó + sav/ammónia, ecet + H₂O₂).

## Hol él / hozzáférés
`madcsaba/ai-awareness-wireframe`, ág: `claude/elegant-volta-bredn9`, draft PR.

## Első változat tartalma
Kereső, kategória- és nehézségszűrő, „Mi van otthon?” alapanyag-szűrő, kinyitható kártyák, „Soha ne keverd” doboz; ~38 tétel.

## Kötöttségek
HU/EN egy fájlban; nincs külső függőség, tracking, személyes adat; minden tételnél „mire ne / biztonság”, ahol releváns.

## Kész, ha… (ellenőrzőlista)
- [ ] Kereső és szűrők működnek (szöveges teszt)
- [ ] 375 px-en nincs kilógó elem
- [ ] Nincs konzolhiba
- [ ] Minden tételnek van „mire ne” vagy biztonsági mezője, ha kell
- [ ] Bekerült a `nav.js`-be (+ powering-intelligence másolatok) és az `index.html`-be

## Stílus
Magyarul, röviden.

## Lépésterv és felállás
| # | Lépés | Modell | Beszélgetés |
|---|---|---|---|
| 1 | Vázlat, BRIEF | nagy | 1. |
| 2 | Oldalváz + adatszerkezet + első 38 tétel | nagy | 1. |
| 3 | Szöveges teszt, közzététel | kicsi | 1. |
| 4 | 2. kör: kedvencek, nyomtatható nézet, több tétel | kicsi/közepes | új: „Olvasd be a BRIEF.md-t, folytasd a 4. lépéssel.” |

## Nyitott kérdések / feltételezések
- Bórax és illóolajok szándékosan kimaradnak (egészségügyi okból).
- Tételek bővítése: a `szervora/index.html` `TIPS` tömbjébe.
