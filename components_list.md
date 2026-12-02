# Components List

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino UNO | 1 | Main controller |
| PIR motion sensor module | 3 | Detect motion in monitored zones |
| HC-SR04 ultrasonic sensor | 1 | Measure distance to nearby objects |
| Servo motor | 1 | Mechanical movement in response to the alert condition |
| LDR | 1 | Sense ambient light level |
| LED | 1 | Visual alert indication |
| Resistors | As required | LED current limiting and LDR voltage divider |
| Breadboard | 1 | Prototyping |
| Jumper wires | As required | Electrical connections |

## Notes
- The exact resistor values and servo model should be recorded from the actual hardware.
- Check the supply voltage and current requirements of every module.
- The Arduino sketch uses a suggested pin map. Verify it against the assembled circuit before uploading.
- No buzzer, ESP8266/Wi-Fi module, or camera is included in the current configuration.
