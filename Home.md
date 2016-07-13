# Welcome to the Abalone wiki!
## Ideen
### Prüfung auf Trivialität des Zuges

* Bestimme Basis des Zuges: Strecke von Anfangs- bis Endposition des Zuges (Vektor)
* Bestimme Richtung des Zuges (Vektor)
* Prüfe, ob Basisvektor und Richtungsvektor des Zuges linear abhängig sind (Vielfache oder **Kreuzprodukt**)
 * wenn linear abhängig: trivialer Zug
 * wenn linear unabhängig: nichttrivialer Zug

### Trivialer Zug
* Bestimme Skalarprodukt (nachPosition - vonPosition) * Richtungsvektor
 * wenn positiv: verschiebe vonPosition in Richtung des Richtungsvektors
 * wenn negativ: verschiebe nachPosition in Richtung des Richtungsvektors

### Nichttrivialer Zug
* Bestimme Länge der Basis nach der Maximum-Norm
 * wenn Länge 1: vonPosition und nachPosition in Richtung verschieben
 * wenn Länge 2: zusätzlich Mitte berechnen und drei Punkte in Richtung verschieben.
* dabei Teilerfolg gelten lassen (Rückgabewerte mit Oder verknüpfen)



