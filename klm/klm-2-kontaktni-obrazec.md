# Ocena uporabnosti z metodo KLM: kontaktni obrazec

Avtor: Jaka Štraser ([@straserjaka](https://github.com/straserjaka))
Ocenjeni scenarij: [TS-02, Pošiljanje vprašanja prek kontaktnega obrazca](../testni-scenariji/scenarij-2-kontaktni-obrazec.md)

Začetno stanje: domača stran je odprta, roka je na miški. Velika začetnica in vprašaj zahtevata še pritisk tipke Shift, zato ju štejemo kot dodaten K.

## Operatorji

| Operator | Pomen | Čas |
|---|---|---|
| K | pritisk tipke | 0,28 s |
| P | premik miške na cilj | 1,1 s |
| B | pritisk ali spust gumba miške (klik = BB) | 0,1 s (klik 0,2 s) |
| H | premik roke med miško in tipkovnico | 0,4 s |
| M | miselna priprava | 1,35 s |
| R | odziv sistema | izmerjeno |

## Tabela

| Korak | Opis | Operatorji | Čas |
|---|---|---|---|
| 1 | Klik na **Kontakt** v meniju in nalaganje strani | M + P + BB + R1 | 1,35 + 1,1 + 0,2 + R1 = 2,65 s + R1 |
| 2 | Klik v polje Ime in priimek | M + P + BB | 1,35 + 1,1 + 0,2 = 2,65 s |
| 3 | Vpis `Ana Novak` (9 znakov + 2× Shift) | H + 11K | 0,4 + 3,08 = 3,48 s |
| 4 | Klik v polje Telefon | H + P + BB | 0,4 + 1,1 + 0,2 = 1,70 s |
| 5 | Vpis `041 123 456` (11 znakov) | H + 11K | 0,4 + 3,08 = 3,48 s |
| 6 | Klik v polje Sporočilo | H + P + BB | 0,4 + 1,1 + 0,2 = 1,70 s |
| 7 | Razmislek in vpis `Kdaj bodo na voljo matice?` (26 znakov + 2× Shift) | H + M + 28K | 0,4 + 1,35 + 7,84 = 9,59 s |
| 8 | Klik na **Pošlji** | H + M + P + BB | 0,4 + 1,35 + 1,1 + 0,2 = 3,05 s |
| 9 | Klik na **Vseeno pošlji** v Chromovem opozorilu in odpiranje programa za e-pošto | M + P + BB + R2 | 1,35 + 1,1 + 0,2 = 2,65 s + R2 |
| 10 | Pregled pripravljenega sporočila | M | 1,35 s |

Izmerjeni odzivi sistema:

- R1 (nalaganje strani Kontakt): **0,33 s**, izmerjeno v Chromu (`loadEventEnd` v konzoli)
- R2 (odpiranje programa za e-pošto): približno **1 s**, ocenjeno na oko (Windows, Chrome)

## Skupni predvideni čas

Brez odzivov sistema: **32,30 s**
Z odzivi sistema: 32,30 + 0,33 + 1 = **33,63 s**

## Komentar

Največ časa vzame vpis sporočila v 7. koraku (9,59 s, dobra četrtina celote). Dodatnih 2,65 s doda Chromovo opozorilo, ker obrazec pošilja prek `mailto:`. Precej časa gre tudi za premikanje roke med miško in tipkovnico (šestkrat H, skupaj 2,4 s) in za tri premike miške do polj.

Predlog izboljšave: obrazcu dodamo spustni seznam s pogostimi temami (na primer *Matice*, *Med*, *Obisk čebelnjaka*). Izbira teme vpiše začetek sporočila, zato obiskovalcu ostane manj tipkanja. Namesto 28 pritiskov tipk (7,84 s) potrebuje dva klika z miško (približno 2,6 s), kar skrajša 7. korak za okoli 5 s.
