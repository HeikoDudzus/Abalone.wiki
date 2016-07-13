# Welcome to the Abalone wiki!

* [[Interne Repräsentation des Spielfeldes]]
* [[Klassifikation von Zügen]]
* [[Gameserver]]

## Ideen
### Prüfung auf Trivialität des Zuges

* Bestimme Basis des Zuges: Strecke von Anfangs- bis Endposition des Zuges (Vektor)
* Bestimme Richtung des Zuges (Vektor)
* Prüfe, ob Basisvektor und Richtungsvektor des Zuges linear abhängig sind (Vielfache oder **Determinante**)
 * wenn linear abhängig: Längszug
 * wenn linear unabhängig: Querzug

### Längszug
* Bestimme Skalarprodukt (nachPosition - vonPosition) * Richtungsvektor
 * wenn positiv: verschiebe vonPosition in Richtung des Richtungsvektors
 * wenn negativ: verschiebe nachPosition in Richtung des Richtungsvektors

### Querzug
* Bestimme Länge der Basis nach der Maximum-Norm
 * wenn Länge 1: vonPosition und nachPosition in Richtung verschieben
 * wenn Länge 2: zusätzlich Mitte berechnen und drei Punkte in Richtung verschieben.
* dabei Teilerfolg gelten lassen (Rückgabewerte mit Oder verknüpfen)



