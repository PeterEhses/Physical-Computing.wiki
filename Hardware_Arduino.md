# Arduino Uno

Ein Arduino Uno ist eigentlich ein ATMEGA328. Es werden zusätzliche Features hinzugefügt (z.b. FTDI, Pullup/Down Resistoren, Spannungswandler) um die Benutzung unkompliziert zu machen. Die Pins wurden außerdem umbenannt (In Arduino benutzen wir die Pin Nummern von Arduino, nicht vom ATMEGA).
## pinout
![enter image description here](https://images.prismic.io/circuito/8e3a980f0f964cc539b4cbbba2654bb660db6f52_arduino-uno-pinout-diagram.png?auto=compress,format)


## Strom
Der Arduino operiert mit 5V Logik, d.h. alle Pins erwarten und geben 5V aus. Er hat eine gewisse Toleranz zo 3.3V Input.
Vom USB Eingang erwartet er 5V, über den DC In (Barrel connector) sind 6..20V (7-12 Recommended) möglich.

## Analog
Neben An und Aus sind auf einigen Pins sachen dazwischen möglich. Die Pins A0..A5 können Spannungen zwischen 0 und 5V messen (und geben diese als werte von 0 bis 1023 aus) und die pins mit einer Tile (~) Können PWM ausgeben, also sehr kurze pulse von strom die so tun als wären sie weniger als 5V.

## PWM
Pulsbreiten Modulation. Schnelle impulse von variablem verhältnis zwischen "An" und "Aus" Zeit werden generiert. So wird schnelle digitale kommunikation umgesetzt und durch sättigung können Ströme kleiner als 5V "simuliert" werden. 

[Gute Erklärung](https://www.circuito.io/blog/arduino-uno-pinout/)

![enter image description here](https://images.prismic.io/circuito/11bdf6397dfeb8633ffab3f25229fcb719445d6a_arduino-pwm-diagram.png?auto=compress,format)