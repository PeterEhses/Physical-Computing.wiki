# Arduino Ecosystem
Arduino ist eine C++ Library für die Programmierung von Microcontrollern. Es gibt ursprünglich eine Variante für Atmel uCs, die mittlerweile auf viele Plattformen (z.B. ESP) portiert wurde. Außerdem gehört zu Arduino eine Toolchain zum kompilieren, hochladen und debuggen des Codes. 

![enter image description here](https://hackster.imgix.net/uploads/attachments/981423/1_BGyiMUfJivWNMA8MXnPHuA.jpeg?auto=compress%2Cformat&w=740&h=555&fit=max)

## Arduino Reference
[Website](https://www.arduino.cc/reference/en/)
Die Arduino Library ist hier durchsuchbar dokumentiert. Viele grundfunktionen, datentypen und operatoren werden re-definiert und schreiben sich nicht ganz wie "vanilla" C++.

## Platformio Libraries
[Website](https://platformio.org/lib)
Platformio dokumentiert eine aktuelle und umfassende Sammlung von libraries, die Arduino erweitern. Viele hiervon sind auch über die Arudino Programmierumgebung zugänglich, das Platformio Registry ist allerdingsfür die Platformio VSCode extensions gemacht.

## FastLED

[Github Wiki](https://github.com/FastLED/FastLED/wiki)
Fastled ist eine Library zum Kontrollieren von addressierten RGB LEDs. Animationen und weitere Funktionen sind verfügbar.


## No Delay Beispiel
[via](https://learn.adafruit.com/multi-tasking-the-arduino-part-1/using-millis-for-timing)
```cpp
// Variables will change:
long previousMillis = 0;        // will store last time LED was updated
 
// the follow variables is a long because the time, measured in miliseconds,
// will quickly become a bigger number than can be stored in an int.
long interval = 1000;
 
void setup() {
}
 
void loop()
{
  // get the current time
  unsigned long currentMillis = millis();
    // is the current time equal or larger than the time we wanted to wait plus the time we started waiting? (i.e. are we done waiting?)
  if(currentMillis - previousMillis > interval) {
    // save the current time as our new "waiting start" time.
    previousMillis = currentMillis;   
    // do all our fun delayed things 
  }
  // now's the time to do other things before we check on our delay status again!
}
```

## OOP Beispiel
[via](https://roboticsbackend.com/arduino-object-oriented-programming-oop/)
```cpp
class Led {
  private:
    byte pin;
  public:
    Led(byte pin) {
      // Use 'this->' to make the difference between the
      // 'pin' attribute of the class and the 
      // local variable 'pin' created from the parameter.
      this->pin = pin;
      init();
    }
    void init() {
      pinMode(pin, OUTPUT);
      // Always try to avoid duplicate code.
      // Instead of writing digitalWrite(pin, LOW) here,
      // call the function off() which already does that
      off();
    }
    void on() {
      digitalWrite(pin, HIGH);
    }
    void off() {
      digitalWrite(pin, LOW);
    }
}; // don't forget the semicolon at the end of the class

Led led1(LED_1_PIN);
void setup() { }
void loop() {
    led1.on();
    delay(500);
    led1.off();
    delay(500);
}

```

## Multifile in PlatformIO (C++ in general)

[Gutes Beispiel](https://community.platformio.org/t/tutorial-for-creating-multi-cpp-file-arduino-project/5830/2)
Externer Code braucht eine .h Datei mit Deklarationen und eine .cpp datei mit Definitionen. 
.h sagt: "Es gibt folgende Funktion!"
.cpp beschreibt, was die Funktion macht.

Außerdem enthält .h alle (weiteren) inklusionen, läd also externe .h dateien für .cpp, und ist die datei, die selbst in die sketch eingebunden wird. Sie bringt alle Infos aus .cpp mit!

Die .h Datei sollte außerdem einen [Header Guard](https://www.learncpp.com/cpp-tutorial/header-guards/) enthalten, damit die inhalt genau einmal geladen werden, nicht öfter. Diese Pattern gilt es, einfach zu kopieren. 

``` hpp
#ifndef SQUARE_H // unique name. Comventionally in CAPS and trailed by _H
#define SQUARE_H
 
int getSquareSides()
{
    return 4;
}
 
#endif // SQUARE_H
```