## RG91-3d-tetris

###  u protekloj nedelje uradjeno:
 * Alocirana memorija za matricu koja treba da pamti stanja spustenih
figura tetrisa.
 * Funkcije `void azurirajMatricaStanja(p)` i `void drawMatricaStanja()` kreirane, koje imaju zadatak da
uhvati podatke o paloj figuri, zapamti ih u matrici stanja mreze i iscrtavanje sveih palih figura.
 * U `on_display` funkciji popravljala sam zaustavljanje.
 * Figure u pocetnom polozaju vise nije moguce pomerati ni rotirati, sve dok se ne pokrene animacija njihovog spustanja, isto tako spustenu figuru vise nije moguce ni pomerati ni rotirati.


***
### plan za narednu nedelju:
 * Dorada za ogranicenja, da vaze i posle rotacija (uvedena promenljiva `q1` koja treba da regisruje promene na z osi usled primene rotacije)
 * Uvodjenje osvetnjenja
 * Uvodjenje materijala
 * Detekcija sudara kao dodatak zaustavljanju