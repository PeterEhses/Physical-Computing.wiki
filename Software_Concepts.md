# Software Modellieren

## Kommentare

Eine einfache Art, ein Programm zu modellieren, kann es sein, statt in code, den Programm-Ablauf erst in Worten aufzuschreiben:

```cpp

const int WAIT_TIME = 3000; // led blink interval in ms
bool led_state = false; // led zustand, anfangs aus!
long led_last_active = 0; // wann würde die LED das letzte mal verändert?

void blinken(){
  // die aktuelle zeit abfragen
  // ist die aktuelle zeit weiter als 3 sekunden vom letzten blinken entfernt?
  // ja: die LED an bzw. aus schalten
  // den zustand der LED umdrehen (an -> aus, aus -> an)
  // der LED den neuen zustand geben
}
```

wird zu 

```cpp

const int WAIT_TIME = 3000; // led blink interval in ms
bool led_state = false; // led zustand, anfangs aus!
long led_last_active = 0; // wann würde die LED das letzte mal verändert?

void blinken(){
  long now = millis(); // die aktuelle zeit abfragen
  if(now - WAIT_TIME > led_last_active){ // ist die aktuelle zeit weiter als 3 sekunden vom letzten blinken entfernt?
    // ja: die LED an bzw. aus schalten
    led_state = !led_state; // den zustand der LED umdrehen (an -> aus, aus -> an)
    digitalWrite(LED_BUILTIN, led_state); // der LED den neuen zustand geben
  }
}
```

## Diagramme

Um ein Programm zu planen können Diagramme ein gutes Werkzeug sein, um logische Zusammenhänge zu finden und den Ablauf zu planen.

### Flowcharts

[Flowcharts](https://en.wikipedia.org/wiki/Flowchart) zeigen Code als Logische einzelheiten, die in Ablauf-Richtung mit einander verbunden werden.

- Der Flow beginnt und endet mit Terminals
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ad/Flowchart_Terminal.svg/200px-Flowchart_Terminal.svg.png) <br/>
z.B.: Arduino wird angeschaltet, Ruhezustand, Funktion beginnt / endet.

- Prozesse fassen einfache Logische Operationen ein:
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7e/Flowchart_Process.svg/200px-Flowchart_Process.svg.png) <br/>
z.B.: Variablen zuweisen und verändern.

- Entscheidungen werden in einen Rhombus eingefasst, es führen zwei Pfade weiter, einen für die truthy / wahre Kondition, eine für die falsy / falsche Kondition.
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0e/Flowchart_Decision.svg/200px-Flowchart_Decision.svg.png) <br/>
z.B: if-Abfrage, for-/while-Schleife

- Inputs und Outputs können als Rhomboid oder als Rechteck mit pfeil nach innen / außen dargestellt werden
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f4/Flowchart_IO.svg/200px-Flowchart_IO.svg.png) <br/>
z.B.: Pin einlesen, Motor ansteuern, LED anschalten, Sensor auslesen

- Vordefinierte (oder woanders definierte) Prozessabläufe
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/74/Flowchart_Predefined_Process.svg/200px-Flowchart_Predefined_Process.svg.png) <br/>
z.B.: Funktionen, Methoden, oft zum aufteilen des Diagrams damit es nicht unübersichtlich wird

- Es existieren noch weitere gängige Zeichen, die spezifischer werden.

![](https://i.imgur.com/Tyw3BMR.png)

### Finite State Machines

[Finite State Machines](https://en.wikipedia.org/wiki/Finite-state_machine) beschreiben ein Programm als eine fiktive Maschine mit einer Anzahl vond efinierten Zuständen. In diesen Zuständen ist jede Aktion und Reaktion des Programms definiert.
Dieser Ansatz kann helfen, ein komplexes Programm in kleine, übersichtliche Probleme aufzuteilen, und gibt sogar eine Struktur für das Programm vor, die als Grundlage für den Code dienen kann.

![](http://www.micromouseonline.com/wp/wp-content/uploads/2014/05/button-state-machine.png)

State Machines bestehen aus in Kreisen eingefassten Zuständen. Diese sind mit Pfeilen verbunden, wo es Übergänge von einem in den anderen Zustand geben kann. An jedem Pfeil wird die Eingabe, die erforderlich ist, und die Ausgabe die beim Zustandswechseln erfolgt, notiert.

In Arduino können wir die State Machine mit einem switch-statement in unserer Funktion `loop` umsetzen:
```cpp
const int WARTEN = 0; // zustände müssen konstanten sein, damit sie im switch statement benutzt werden können.
const int UMSCHALTEN = 1; // wir weisen jedem zustand eine einzigartige integer Zahl zu

int state = WARTEN; // der Zustand kann sich verändern, deshalb ist er nicht konstant. Am Anfang weisen wir den Anfangszustand zu.

void warten(){ // 
  // code, der im warte-zustand ausgeführt wird
}

void umschalten(){
  // code, der im umschalt-zustand ausgeführt wird
  state = WARTEN; // um den zustand zu wechseln, müssen wir den wert von state auf den nächsten Zustand setzen, den wir haben wollen.
                  // das geht natürlich auch konditional in einer if-Abfrage o.ä.
}

void loop(){
  switch (state) {  // je nach Zustand state
    case WARTEN: // führen wir einen der cases aus
      warten();
      break; // das stichwort break beendet das switch statement. würden wir es weglassen, 
             // würde auch noch der nächste case ausgeführt, nach diesem, und so weiter.
    case UMSCHALTEN: 
      umschalten();
      break;
    case default: // der default case tritt ein, wenn kein anderer eingetreten ist. Also eigentlich nur bei fehlern.
      state = warten();
  }
}
```

- [Endliche Automaten erklärt bei inf-schule.de](https://www.inf-schule.de/modellierung/zustandsmodellierung/endlicheautomaten/konzept_automat)
- [Arduino-Beispiele bei ArduinoPlusPlus](https://arduinoplusplus.wordpress.com/2019/07/06/finite-state-machine-programming-basics-part-1/)

### Software
Es gibt verschiedene Software, die solche Diagramme erstellen kann.
Eine kostenlos nutzbare ist z.B. app.diagrams.net

 