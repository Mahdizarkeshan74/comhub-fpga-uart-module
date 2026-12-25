# ComHub: 6-Kanal-UART-Wandler (TTL, RS-232, RS-422, RS-485)

Privates Hardware-Projekt: Schaltplan und Leiterplatte (Altium Designer) für ein Schnittstellenmodul mit sechs identischen Kanälen. Jeder Kanal wandelt ein UART-Signal mit 3,3 V (TTL) auf RS-232, RS-422 und RS-485. Die Platine wird über einen 24-poligen Pfostenstecker an ein FPGA-Board angeschlossen.

![3D-Ansicht](images/3D_Ansicht.png)

## Mein Anteil

Ich habe den **Schaltplan und das Platinenlayout in Altium Designer** erstellt. Dieses Repository enthält nur die Hardware.

## Überblick

| Bereich | Umsetzung |
|---|---|
| Kanäle | 6 identische Kanäle, jeweils als eigenes Schaltplanblatt (`UART.SchDoc`) in den Gesamtschaltplan eingebunden |
| RS-232 | MAX3221 (±15 kV ESD-Schutz, 250 kBit/s) |
| RS-422 | MAX3490 (3,3 V) |
| RS-485 | MAX485 |
| Anschluss je Kanal | 9-poliger D-Sub-Stecker mit RS-232-Signalen sowie den Leitungen A, B, Y und Z für RS-422/RS-485 |
| Konfiguration | 0-Ω-Widerstände (`RR`, `RT`) auf den Datenleitungen, Abschlusswiderstände 120 Ω (`RMAB`, `RMYZ`) |
| Anzeige | Pro Kanal je eine LED für Senden und Empfangen, angesteuert über BC817-Transistoren |
| Verbindung zum FPGA-Board | IDC-Stecker 12 × 2 (24 Pins) mit UART1 bis UART6 (RX/TX), 3,3 V und Masse |
| Bauteile | SMD-Bauteile (0402, 0603), LEDs und D-Sub-Stecker bedrahtet |

Die Angaben stammen aus Schaltplan, Layout und Stückliste in diesem Repository.

## Schaltplan eines Kanals

![Schaltplan eines Kanals](images/Schaltplan_Kanal.png)

Als PDF mit allen Kanälen, dem Layout und der Stückliste: [docs/ComHub_Schaltplan_Layout_BOM.pdf](docs/ComHub_Schaltplan_Layout_BOM.pdf)

## Inhalt des Repositorys

| Pfad | Inhalt |
|---|---|
| `hardware/` | Altium-Designer-Projekt: Projektdatei, Gesamtschaltplan (`main.SchDoc`), Kanal-Schaltplan (`UART.SchDoc`), Platine (`UTE-P2-6CH-V1.PcbDoc`) |
| `docs/` | Schaltplan, Layout und Stückliste als PDF |
| `images/` | 3D-Ansicht der Platine, Schaltplan eines Kanals |

## Werkzeuge

Altium Designer (Schaltplan, PCB-Layout, 3D-Ansicht, Stückliste).
