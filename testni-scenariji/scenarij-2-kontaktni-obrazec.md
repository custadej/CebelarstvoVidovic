# Testni scenarij 2: Pošiljanje vprašanja prek kontaktnega obrazca

| Polje | Vrednost |
|---|---|
| ID testa | TS-02 |
| Avtor | Jaka Štraser ([@straserjaka](https://github.com/straserjaka)) |
| Stran | Kontakt (`kontakt.html`) |
| Datum | 16. 12. 2026 |

## Namen

Preverimo, ali obiskovalec prek kontaktnega obrazca na strani Kontakt pripravi sporočilo za čebelarja. Po kliku na **Pošlji** se mora odpreti program za e-pošto z naslovom prejemnika in vpisanimi podatki.

## Predpogoji

1. Računalnik z dostopom do interneta in brskalnikom Google Chrome, Microsoft Edge ali Mozilla Firefox (zadnja različica).
2. V sistemu je nastavljen privzeti program za e-pošto, na primer Outlook ali Pošta v sistemu Windows. Brez njega se po kliku na **Pošlji** ne zgodi nič.
3. Spletna stran je objavljena na naslovu https://custadej.github.io/CebelarstvoVidovic/. Nameščati ni treba ničesar.
4. Testni podatki:
   - Ime in priimek: `Ana Novak`
   - Telefon: `041 123 456`
   - Sporočilo: `Kdaj bodo na voljo matice?`

## Koraki

1. V brskalniku odprite https://custadej.github.io/CebelarstvoVidovic/ in počakajte, da se domača stran naloži.
2. V meniju na vrhu strani kliknite **Kontakt**.
3. Kliknite v polje **Ime in priimek** (desni stolpec, pod naslovom *Kontaktni obrazec*).
4. Vpišite `Ana Novak`.
5. Kliknite v polje **Telefon**.
6. Vpišite `041 123 456`.
7. Kliknite v polje **Sporočilo**.
8. Vpišite `Kdaj bodo na voljo matice?`.
9. Kliknite gumb **Pošlji**.
10. Če brskalnik pokaže opozorilo *Podatki, ki jih želite poslati, niso zaščiteni*, kliknite **Vseeno pošlji**.
11. Preglejte okno programa za e-pošto, ki se odpre.

## Pričakovani rezultat

- Po 2. koraku je odprta stran z naslovom **Kontakt**, v meniju je označena povezava Kontakt, na desni je viden kontaktni obrazec.
- Po 9. koraku Chrome pokaže opozorilo, da obrazec pošilja podatke prek povezave, ki ni varna. To je pričakovano, ker obrazec uporablja `mailto:`.
- Po 10. koraku se odpre program za e-pošto z novim sporočilom.
- Prejemnik sporočila je `joza.vidovic@gmail.com`.
- V vsebini sporočila so vsi trije vpisani podatki: `ime=Ana Novak`, `telefon=041 123 456` in `sporocilo=Kdaj bodo na voljo matice?`.
- Sporočilo se ne pošlje samo od sebe. Pošlje ga uporabnik, ko v programu za e-pošto klikne Pošlji (tega v testu ne naredimo).

## Rezultat izvedbe

| Datum | Izvajalec | Brskalnik | Uspešno (da/ne) | Opomba |
|---|---|---|---|---|
| | | | | |
