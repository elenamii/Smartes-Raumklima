# Innenraumluftqualität

1. Staubwerte zu messen
2. per MQTT zu senden
3. auf dem PC zu empfangen
4. und in einem Dashboard anzuzeigen


Benötigte Hardware:
| Bauteil                             | Anzahl | Zweck                          |
| ----------------------------------- | ------ | ------------------------------ |
| ESP32 DevKit                        | 1      | Mikrocontroller                |
| GP2Y1010AU0F Modul                  | 1      | Messung von PM2.5 und PM10     |
| USB-Kabel                           | 1      | Programmierung/Stromversorgung |
| Breadboard                          | 1      | Aufbau                         |
| Jumper-Kabel                        | ca. 10 | Verdrahtung                    |


wenn wirs dann noch fancier wollen:
| Bauteil                            | Zweck                      |
| ---------------------------------- | -------------------------- |
| OLED Display (0,96")               | Messwerte direkt anzeigen  |
| RGB-LED                            | Luftqualität visualisieren |
| Buzzer                             | Alarm bei schlechter Luft  |
| Gehäuse (3D-Druck oder Kunststoff) | Saubere Präsentation       |


Software

ESP32
Arduino IDE oder PlatformIO
MQTT-Bibliothek
Bibliothek für PMS5003/SDS011


Server
Mosquitto MQTT Broker
↓
Node.js oder Python
↓
SQLite
↓
Web Dashboard

