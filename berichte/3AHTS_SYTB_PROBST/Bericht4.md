# Arithmetic

- SYTB
- Arithmetic
- Peter Petricevic
- 3AHITS
- 18.11.26
- https://github.com/HTL-Braunau-probst/SYTB-3-LAB-AHITS24/blob/main/0402_arithmetic_ue.md

## Übung (Multiplizierer)

### Erstelle ein Skript, das 2 Zahlen als Kommandozeilenargumente übernimmt. Multipliziere diese Zahlen und gib das Ergebnis aus, verwende jede der 3 besprochenen Methoden (```let```, ```expr```, ```$(( ))```).

- in der Datei ```mul.sh```:
```sh
#!/bin/bash

zahl1=$1
zahl2=$2

let erg_let=zahl1*zahl2
echo "Ergebnis in let: $erg_let"

erg_expr=(expr $zahl1 \* $zahl2)
echo "Ergebnis in expr: $erg_expr"

erg_arith=$((zahl1 * zahl2))
echo "Ergebnis in arith: $erg_arith"
```

- im Terminal:
```sh
bash mul.sh 3 4
```

- Ausgabe im Terminal:
```sh
Ergebnis in let: 12
Ergebnis in expr: 12
Ergebnis in arith: 12
```

--- 

## Übung (Werkstatt Summe)

### Schreibe ein Skript, das die Summe aller Beträge in ```klassenkassa.csv``` mit dem Text ```Werkstatt``` ermittelt.

- in der Datei ```search_werkstatt.sh```:
```sh
#!/bin/bash

summe=$(grep "Werkstatt" klassenkassa.csv | cut -d',' -f2 | paste -sd+)

ergebnis=$((summe))

echo "Summe: $ergebnis"
```

- im Terminal:
```sh
bash search_werkstatt.sh
```

---

## Übung (Zeitmessung)

### Schreibe 2 Skripts: ```time_start.sh``` und ```time_stop.sh```. Bei Aufruf von ```time_stop.sh``` wird die Anzahl der Sekunden ausgegeben, die seit dem letzten Aufruf von ```time_start.sh``` vergangen sind.

- in der Datei time_start.sh:
```sh
#!/bin/bash

date +%s > sec.txt

```

- in der Datei time_stop.sh:
```sh
#!/bin/bash

start=$(cat sec.txt)
done=$(date +%s)

zeit=$((done - start))

echo "Vergangene Zeit: $zeit Sekunden"
```

- im Terminal:
```sh
bash time_start.sh
bash time_stop.sh
```