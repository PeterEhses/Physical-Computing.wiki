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

test
---
