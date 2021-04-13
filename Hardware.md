# Getting Started Elektronik
## 1 Stromkreis
[Leifi](https://www.leifiphysik.de/elektrizitaetslehre/einfache-stromkreise/grundwissen/stromkreiselemente)

### Aufgaben:
* Das Lämpchen zum leuchten bringen

### Fragen:
* Wann liegt ein Kurzschluss vor?
* Welche dinge Leiten?

### Learnings: 
* Batterie
* Kabel
* Schalter
* Lämpchen
* Kurzschluss
* Geschlossener / Offener Stromkreis
* Leiter / Nichtleiter (Isolator)

## 2 Der Schaltplan

[Leifi](https://www.leifiphysik.de/elektrizitaetslehre/einfache-stromkreise/grundwissen/vom-stromkreis-zum-schaltplan)

### Aufgaben: 
* Wie sieht die Schaltung aus 1 als Schaltplan aus?

### Fragen:
* Was bedeuten die Symbole?
* Was ist wechsel / Gleichspannung?

### Learnings
* Schaltplan Lesen
* Häufige Schaltsymbole
* Wechsel/Gleichspannung Grundzüge

## 3 Einfache Stromkreise
[Leifi](https://www.leifiphysik.de/elektrizitaetslehre/einfache-stromkreise/grundwissen/einfache-stromkreise)

### Aufgaben:
* Wie kann die lampe von zwei schaltern gesteuert werden?
* Wie können zwei Lampen gesteuert werden? Von einem Schalter aus?

### Learnings
* Schalter Kombinationen
* Serie / Parallel

### 4 Elektrische Größen
[Leifi](https://www.leifiphysik.de/elektrizitaetslehre/elektrische-grundgroessen/grundwissen/elektrische-groessen)
(Auch [Leifi](https://www.leifiphysik.de/elektrizitaetslehre/elektrische-grundgroessen)) 
* I (V) Die Spannung (Potenzial)
* U (A) Der Strom
* R (Ω) Der Wiederstand

### Gedankenmodelle: 
Das Potenzial: Erhebung / Runterfallen / Abwärts fließen
Strom: Wasserdurchfluss
Wiederstand: Engstelle im Fluss

### 5 Wiederstand und Verbraucher
[Leifi](https://www.leifiphysik.de/elektrizitaetslehre/widerstand-spez-widerstand/grundwissen/widerstand)

### Learnings
* Wiederstand = Spannungsabfall / Stärke des Stroms; U = R*I
* Wiederstand hemmt den Stromfluss
* Wiederstand betreibt irgendetwas (z.b. Lämpchen, aber auch Wärme beim Resistor)

## 6 Resistor Anwendung: Die LED

### Learnings
* Leds haben nur eine Durchflussrichtung
* LEDs nehmen alles an Strom was es gibt und Verbrennen
* Wiederstände helfen LEDs nicht zu verbrennen (indem sie den Strom limitieren

# Was ist eigentlich

## Dioden
* Lassen Strom nur in eine Richtung durch
* Lassen Strom ab einer gewissen Spannung doch in beide Richtungen durch (manchmal mit einem Knall, für immer).
  
![Diode via Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/d/da/Diode_pinout_de.svg/1920px-Diode_pinout_de.svg.png)

Das Schaltzeichen für eine Diode ist im endeffekt ein Pfeil, der in Durchlassrichtung zeigt.

### Diode Ressourcen
[Sparkfun](https://learn.sparkfun.com/tutorials/diodes/all)

## LED
* Eine Diode, die bei Durchfluss Licht erzeugt.
* Macht bei zu viel Durchfluss Rauch statt Licht (für immer).
* Braucht in der Regel irgendeine Art von Leistungsregler (Ampere & Volt). Oft reicht hier ein Wiederstand.
* Es gibt Pakete, die sich "LED" nenne, aber eigentlich einen uC, Resistor o.ä. mit an Board haben (z.B: WS28xx).
* Leistungsstarke LEDs können warm werden und brauchen ggf. Kühlung (Je nach Größe / Leistung, wird meistens angegeben).
![enter image description here](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/LED%2C_5mm%2C_green_%28en%29.svg/1024px-LED%2C_5mm%2C_green_%28en%29.svg.png)

### Häufige Typen
#### Adressable / RGB
* WS2812
* APA102

#### Dinge die Eigentlich nur LEDs sind
* 7 Segment Display (die 7 Segmente sind LEDs in einem Gehäuse)
* LED / Display Matrix (Meistens entweder "normale" LEDs mit vielen Ein/Ausgängen oder "adressable" LEDs wie WS2812 in einer Schlangenlienie aufgereiht, mit 3 oder 4 Ein/Ausgängen)
* LED Band (Viele LEDs auf einem flexiblen PCB)

### LED Ressourcen

* [Praktische Einführung (YouTube)](https://www.youtube.com/watch?v=yvcITqw5iDY&list=PLtaR0lZhSyANYB0Xxb9OSp47pHuQmj3Ol&index=3)
* [Sparkfun](https://learn.sparkfun.com/tutorials/light-emitting-diodes-leds/all)

## Transistoren
* Gibt es in Radios
* Gibt es in Stromversorgungen
* Werden häufig benutzt, um einen hohen Strom mit einem geringeren zu "steuern"
* z.B. um einen Motor zu betreiben, der mehr Leistung braucht als ein Arduino bieten kann
* Es gibt 2 Typen (NPN, PNP), die sich in ihrer Anwendung unterscheiden.
  

### Transistoren Resourcen
* [Häufige Anwendungsfälle erklärt](http://www.raffaeleilardo.it/pnonp_e.htm)

## Gleichstrom Motoren
* Drehen sich
* Kann sich je nach Strom-Richtung und Spannung mit verschiedener Geschwundigkeit in verschiedene Richtungen drehen
* Brauchen Strom (oft mehr als ein uC geben kann)
* Werden deshalb gerne mit einem Transistor o.ä. getrieben

![enter image description here](https://upload.wikimedia.org/wikipedia/commons/0/04/Electric_motor_cycle_2.png)

### DC Motor Ressourcen
[Adafruit Getting Started Tutorial](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors)

## Ressourcen

* [Switches (YouTube)](https://www.youtube.com/watch?v=bno0HeQfxrU&list=PLtaR0lZhSyANYB0Xxb9OSp47pHuQmj3Ol&index=5)
