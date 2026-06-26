# FLDI CyberSecurity mit Python - Uebung 01

## Projektuebersicht

**Thema:** CyberSecurity mit Python  
**Datei:** `FLDI_CyberSecurity_with_Python_Uebung_01.ipynb`  
**Name:** Storf Nicole 
**Datum:** 26-06.2026 

## Ziele der Uebung

- [ ] Ziel 1:
- [ ] Ziel 2:
- [ ] Ziel 3:

## Arbeitsauftraege

### Arbeitsauftrag 1

**Aufgabe:**  
Es wurden verschiedene Passwoerter mit einem Passwort-Checker getestet. Danach soll erklaert werden, welches Passwort am besten bewertet wurde und warum ein langes Passwort nicht automatisch sicher ist.

**Vorgehen:**  
Ich habe mehrere Passwoerter getestet und die Bewertung sowie die Hinweise notiert.

| Passwort | Bewertung | Hinweise |
| --- | --- | --- |
| `26022026datummitetwasTExtdazu##` | stark (6/6) | Keine Hinweise |
| `Hallo12340` | mittel (4/6) | Mindestens 12 Zeichen verwenden; mindestens ein Sonderzeichen hinzufuegen |
| `Qwertz!@#` | mittel (4/6) | Mindestens 12 Zeichen verwenden; mindestens eine Zahl hinzufuegen |
| `abcABC123` | mittel (4/6) | Mindestens 12 Zeichen verwenden; mindestens ein Sonderzeichen hinzufuegen |
| `dasistsehrlangespasswortmitsonderzeichen!@#` | mittel (4/6) | Mindestens einen Grossbuchstaben hinzufuegen; mindestens eine Zahl hinzufuegen |

**Ergebnis:**  
Am besten wurde das Passwort `26022026datummitetwasTExtdazu##` bewertet. Es hat die Bewertung **stark (6/6)** bekommen.

Dieses Passwort wurde am besten bewertet, weil es mehrere wichtige Eigenschaften kombiniert:

- Es ist laenger als 12 Zeichen.
- Es enthaelt Grossbuchstaben und Kleinbuchstaben.
- Es enthaelt Zahlen.
- Es enthaelt Sonderzeichen.
- Es ist nicht nur ein einfaches Wort.

Laenge allein reicht nicht immer aus, weil ein Passwort auch verschiedene Zeichenarten enthalten sollte. Wenn ein Passwort zwar sehr lang ist, aber nur aus Kleinbuchstaben besteht, kann es trotzdem leichter zu erraten oder mit Programmen zu testen sein. Ein gutes Passwort sollte deshalb lang sein und aus unterschiedlichen Zeichen bestehen.

Ein sehr langes, aber bekanntes Passwort kann trotzdem unsicher sein, weil Angreifer oft Listen mit bekannten Passwoertern verwenden. Wenn ein Passwort schon oft benutzt wurde oder in Datenlecks vorkommt, kann es schnell ausprobiert werden. Deshalb ist ein eigenes, nicht bekanntes Passwort sicherer als ein langes Passwort, das viele Menschen kennen oder verwenden.

**Erledigt:** - [x]

### Arbeitsauftrag 2

**Aufgabe:**  
Dasselbe Passwort soll mit drei verschiedenen Salt-Werten gehasht werden. Danach werden die Hashwerte verglichen und erklaert, warum Salt bei der sicheren Passwortspeicherung hilft.

**Vorgehen:**  
Ich habe das Passwort `Sommer2026!` verwendet und es jeweils mit einem anderen Salt-Wert kombiniert. Danach wurde mit SHA-256 ein Hashwert berechnet.

| Passwort | Salt-Wert | Hashwert |
| --- | --- | --- |
| `Sommer2026!` | `A7x!` | `f302969a3ca64e522be1b603e1acdef425f7c5567326eee5af41c27c62eee9f5` |
| `Sommer2026!` | `B9z?` | `e56666b98ce8b2aa69299a15f6b9c3784ac374ec974692e7ab2bd91cd8f7505c` |
| `Sommer2026!` | `C3m#` | `767a7e540b4ed24aef4d8d39cd11f67ee4901953f9464f0658d3b96978748afe` |

**Ergebnis:**  
Obwohl immer dasselbe Passwort verwendet wurde, sind alle drei Hashwerte unterschiedlich. Das liegt daran, dass der Salt-Wert vor dem Hashing zum Passwort hinzugefuegt wird.

Salt hilft gegen vorberechnete Passworttabellen, weil Angreifer nicht nur den Hash des Passworts brauchen, sondern den Hash aus Passwort plus Salt. Dadurch muessten fuer viele unterschiedliche Salt-Werte neue Tabellen erstellt werden.

SHA-256 allein ist fuer Passwortspeicherung nicht ideal, weil es sehr schnell berechnet werden kann. Angreifer koennen dadurch viele Passwortversuche pro Sekunde testen. Fuer echte Passwortspeicherung sind langsamere Verfahren wie bcrypt, scrypt oder Argon2 besser geeignet.

**Erledigt:** - [x]

### Arbeitsauftrag 3

**Aufgabe:**  

**Vorgehen:**  

**Ergebnis:**  

**Erledigt:** - [ ]

## Notizen

- 
- 
- 

## Wichtige Begriffe

| Begriff | Erklaerung |
| --- | --- |
|  |  |
|  |  |
|  |  |

## Code-Erklaerungen

Hier kannst du wichtige Code-Zellen aus dem Notebook kurz erklaeren.

### Code-Stelle 1

```python

```

**Erklaerung:**  

### Code-Stelle 2

```python

```

**Erklaerung:**  

## Probleme und Loesungen

| Problem | Loesung |
| --- | --- |
|  |  |
|  |  |

## Zusammenfassung

Was habe ich in dieser Uebung gelernt?

- 
- 
- 

## Offene Fragen

- 
- 
- 
