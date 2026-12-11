---
marp: true
theme: default
paginate: true
backgroundColor: #ffffff
color: #1f2937
style: |
  section {
    font-size: 28px;
    padding: 40px;
  }

  h1 {
    color: #0f4c81;
  }

  h2 {
    color: #0f4c81;
  }

  .highlight {
    background: #e8f4ff;
    border-left: 8px solid #0f4c81;
    padding: 15px;
    border-radius: 8px;
  }

  .warning {
    background: #fff4e5;
    border-left: 8px solid #f59e0b;
    padding: 15px;
    border-radius: 8px;
  }

  .success {
    background: #eafaf1;
    border-left: 8px solid #22c55e;
    padding: 15px;
    border-radius: 8px;
  }

  table {
    font-size: 22px;
  }
---

# Schreibtischtests
## Programmabläufe ohne Computer prüfen

**Fachinformatiker (FIAE/FISI) – Prüfungsvorbereitung**

Prüfungsthema • Softwareentwicklung • Qualitätssicherung

---

# Warum überhaupt Schreibtischtests?

<div class="columns">

### Problem

Viele Programmfehler entstehen bereits vor dem ersten Programmstart:

- Logikfehler
- Falsche Bedingungen
- Fehlerhafte Berechnungen
- Vergessene Sonderfälle

### Lösung

Ein Schreibtischtest simuliert die Programmausführung manuell.

Dadurch werden Fehler früh erkannt – ohne Compiler oder Laufzeitumgebung.

</div>

<div class="highlight">

**Merksatz:** Ein Schreibtischtest prüft die Logik eines Programms Schritt für Schritt mit Testdaten.

</div>

---

# Definition

## Was ist ein Schreibtischtest?

<div class="highlight">

Ein Schreibtischtest (Dry Run) ist die manuelle Durchführung eines Algorithmus mit konkreten Eingabewerten.

Dabei wird jede Anweisung gedanklich ausgeführt und dokumentiert.

</div>

| Ziel | Nutzen |
|--------|--------|
| Logik prüfen | Fehler früh finden |
| Variablen beobachten | Werte nachvollziehen |
| Bedingungen testen | Programmfluss verstehen |
| Prüfungsaufgaben lösen | Punkte sichern |

---

# Ablauf eines Schreibtischtests

```mermaid
flowchart LR

A[Testdaten festlegen]
--> B[Startwerte eintragen]
--> C[Anweisung für Anweisung ausführen]
--> D[Variablen aktualisieren]
--> E[Bedingungen prüfen]
--> F[Ergebnis kontrollieren]
```

<div class="success">

Der Test erfolgt immer exakt in der Reihenfolge des Programms.

</div>

---

# Beispielprogramm

## Gegeben sei folgender Algorithmus

```text
summe = 0

für i von 1 bis 3
    summe = summe + i

Ausgabe(summe)
```

### Frage

Welcher Wert wird ausgegeben?

---

# Schreibtischtest durchführen

| Schritt | i | summe vorher | summe nachher |
|----------|---|-------------|---------------|
| Start | - | 0 | 0 |
| 1. Durchlauf | 1 | 0 | 1 |
| 2. Durchlauf | 2 | 1 | 3 |
| 3. Durchlauf | 3 | 3 | 6 |

<div class="success">

Ausgabe = **6**

</div>

---

# Variablenverfolgung

## Was verfolgt man?

<div class="columns">

### Typische Variablen

- Zähler
- Summen
- Suchwerte
- Schleifenvariablen

### Dokumentation

| Variable | Aktueller Wert |
|-----------|--------|
| i | 2 |
| summe | 3 |

</div>

<div class="highlight">

Wichtig ist nicht nur der Endwert, sondern jede Änderung auf dem Weg dorthin.

</div>

---

# Bedingungen testen

## Beispiel If-Abfrage

```text
alter = 17

wenn alter >= 18
    Ausgabe("volljährig")
sonst
    Ausgabe("minderjährig")
```

### Schreibtischtest

| Ausdruck | Ergebnis |
|-----------|----------|
| 17 >= 18 | falsch |

➡ Ausführung des **Sonst-Zweiges**

**Ausgabe:** minderjährig

---

# Schleifen verstehen

## Typische Prüfungsfalle

```text
x = 1

solange x < 5
    x = x + 1
```

### Ablauf

| Durchlauf | x vor Prüfung | Bedingung |
|------------|---------------|-----------|
| 1 | 1 | wahr |
| 2 | 2 | wahr |
| 3 | 3 | wahr |
| 4 | 4 | wahr |
| Ende | 5 | falsch |

<div class="highlight">

Endwert von x = 5

</div>

---

# Schreibtischtest vs. Programmausführung

| Aspekt | Schreibtischtest | Programmlauf |
|----------|----------------|--------------|
| Durchführung | Manuell | Automatisch |
| Geschwindigkeit | Langsam | Schnell |
| Fehlersuche | Sehr transparent | Teilweise verborgen |
| Prüfungsgeeignet | Ja | Nein |
| Benötigt Computer | Nein | Ja |

---

# Typische Prüfungsaufgabe

## Arrays analysieren

```text
zahlen = [4,8,2]

maximum = zahlen[0]

für jede zahl
    wenn zahl > maximum
        maximum = zahl

Ausgabe(maximum)
```

<div class="columns">

### Analyse

4 → max = 4

8 → max = 8

2 → keine Änderung

### Ergebnis

**Ausgabe = 8**

</div>

---

# Häufige Fehlerquellen

<div class="warning">

### Prüfungsfallen

- Schleifendurchläufe falsch zählen
- Startwerte vergessen
- Bedingung falsch auswerten
- Variable zu früh überschreiben
- Letzten Schleifendurchlauf übersehen
- Array-Indizes verwechseln

</div>

### Tipp

Immer jede Wertänderung tabellarisch dokumentieren.

---

# Vorgehensweise in der Prüfung

```mermaid
flowchart TD

A[Aufgabe lesen]
--> B[Eingabewerte markieren]

B --> C[Variablentabelle erstellen]

C --> D[Code Zeile für Zeile bearbeiten]

D --> E[Bedingungen prüfen]

E --> F[Ergebnis kontrollieren]

F --> G[Antwort eintragen]
```

---

# Schreibtischtest-Muster

## Universelle Tabelle

| Schritt | Anweisung | Werteänderung |
|-----------|-----------|---------------|
| 1 | Initialisierung | x = 0 |
| 2 | Schleife | x = 1 |
| 3 | Schleife | x = 2 |
| 4 | Bedingung | wahr |
| 5 | Ausgabe | 2 |

<div class="highlight">

Diese Form eignet sich für fast jede FIAE-Prüfungsaufgabe.

</div>

---

# Merksätze für die Prüfung

<div class="highlight">

### Merksatz 1

Ein Schreibtischtest simuliert die Programmausführung manuell.

</div>

<div class="highlight">

### Merksatz 2

Jede Änderung einer Variablen muss nachvollziehbar dokumentiert werden.

</div>

<div class="highlight">

### Merksatz 3

Schleifen werden so lange ausgeführt, bis die Bedingung falsch wird.

</div>

---

# Zusammenfassung

<div class="columns">

### Schreibtischtests dienen dazu

✅ Algorithmen zu prüfen

✅ Werte nachzuvollziehen

✅ Fehler früh zu erkennen

✅ Prüfungsaufgaben zu lösen

### Erfolgsrezept

1. Testdaten wählen
2. Tabelle anlegen
3. Schrittweise ausführen
4. Ergebnisse prüfen

</div>

<div class="success">

Wer Variablen sauber verfolgt, löst die meisten Schreibtischtest-Aufgaben sicher.

</div>

# Fragen?