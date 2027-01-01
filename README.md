# Breadboard Notes

Notes on Arduino, ESP32 and electronics, written around the questions people actually ask: why the board is not recognised, why the sketch will not upload, how to size a shunt, what the bytes on the wire actually mean.

The write-ups are at **https://breadboardnotes.blogspot.com**

Small tools taken out of those write-ups, so the numbers in them can be checked:

| Repository | What it does |
| --- | --- |
| [modbus-rtu-frames](https://github.com/breadboardnotes/modbus-rtu-frames) | CRC-16/MODBUS, frame builders for function 03/04/05, and a decoder, in Python |
| [mqtt-wire-dump](https://github.com/breadboardnotes/mqtt-wire-dump) | An MQTT 3.1.1 client with no MQTT library in it: every packet built and decoded by hand |
| [4-20ma-loop-calc](https://github.com/breadboardnotes/4-20ma-loop-calc) | Shunt choice, supply budget and two-point calibration for a 4-20 mA input |

Everything here is MIT licensed unless a repository says otherwise.
