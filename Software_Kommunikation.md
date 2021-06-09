# Software zur Kommunikation mit dem Arduino von Außen / nach Außen

## Serial

Serial ist eingebaut in (fast) jeden Arduino mit einem USB Stecker. Die kommunikation findet über USB statt und landet meistens im Serial Terminal der IDE, kann aber auch in anderer Software (z.B. Touchdesigner, Processing, P5, ...) empfangen werden. 

[Touchdesigner mit Arduino](https://docs.derivative.ca/Arduino)
[Arduino reference](https://www.arduino.cc/reference/de/language/functions/communication/serial/)

### Serial aus dem Arduino Senden
```c++
// via https://docs.derivative.ca/Arduino
void setup()
{
  // start serial port at 9600 bps:
  Serial.begin(9600);
}
void loop()
{
  delay(1000);
   
  int  i = 1234;
  Serial.print(i, DEC);
  Serial.print('\n');
 
  float f = 321.7;
  Serial.print(f);
  Serial.print('\n');
}
```

### Serial in den Arduino empfangen

```c++
// via https://docs.derivative.ca/Arduino
char buffer[16];   //maximum expected length 
int len = 0;
void setup()
{
  Serial.begin(9600); 
}
void loop()
{
    if (Serial.available() > 0) 
    {
        int incomingByte = Serial.read();
        buffer[len++] = incomingByte;
        //
        // check for overflow
        //
        if (len >= 16)
        {
            // overflow, resetting
            len = 0;
        }
        //
        // check for newline (end of message)
        //
        if (incomingByte == '\n')
        {
            int red, green, blue;
            int n = sscanf(buffer, "%d %d %d", &red, &green, &blue);
            if (n == 3)
            {
                // valid message received, use values here..
            }
            else
            {
                 // parsing error, reject
            }
            len = 0; // reset buffer counter
        }
    }
}
```

## DMX

DMX, das Standard Protokoll für Bühnen-Effekte (Lampen, Nebelmaschinen, evtl euer Projekt) läuft zwar auf 5V wie der Arduino aber etwas anders. Daher braucht man einen Chip zum Konvertieren. Beliebt ist der MAX485. Danach lässt sich via [Libraries](https://github.com/arduino-libraries/ArduinoDMX) mit DMX geräten reden bzw. für DMX Geräte ausgeben.
[Tutorial](https://tigoe.github.io/DMX-Examples/arduinodmx.html)

## USB MIDI

Midi, das Protokoll, das Control-Surfaces für Musik meistens benutzen, funktioniert über USB (HID). Daher kann der "normale" Arduino Uno es nicht (ohne Hilfe) sprechen (dem Arduino fehlt der passende Chip). Wer nicht auf dem PC Serial in Midi umwandeln will kann einen Controller benutzen, der sich als HID Gerät präsentieren kann.
[Beispiel-Projekt Digispark](https://github.com/heartscrytech/DigisparkMIDI)

## Ethernet

Steckt man ein [Ethernet Shield](https://www.arduino.cc/en/Main/ArduinoEthernetShieldV1) auf den Arduino, kann er ein normales LAN (Local Area Network) benutzen. Dazu gibt es eine [Library](https://www.arduino.cc/en/Reference/Ethernet). 

## WiFi und Bluetooth

Controller wie der ESP8266 (WiFi) und ESP32(WiFi + Bluetooth) haben eingebaute Fähigkeiten, diese Protokolle zu senden und zu empfangen.
Hier gibt es die eigenen Libraries [ESP8266WiFi](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/readme.html) bzw. [Wifi](https://randomnerdtutorials.com/esp32-useful-wi-fi-functions-arduino/) und [BluetoothSerial](https://github.com/espressif/arduino-esp32/tree/master/libraries/BluetoothSerial).