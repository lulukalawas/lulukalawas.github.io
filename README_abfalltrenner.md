# Abfallhelfer: erster Prototyp

Die App verwendet die lokal exportierte TensorFlow.js-Version des Teachable-Machine-Modells mit vier Klassen. Sie zeigt Modellwahrscheinlichkeiten und hält bei unsicheren Ergebnissen eine Empfehlung zurück. Gegenstandsspezifische Entsorgungsregeln sind noch nicht hinterlegt.

## Start auf dem Mac

Im Ordner `abfallhelfer` ein Terminal öffnen und `python3 -m http.server 8000` ausführen. Dann `http://localhost:8000` in Chrome öffnen und die Kamera freigeben. Die JavaScript-Bibliotheken werden aus einem CDN geladen; dafür ist eine Internetverbindung nötig. Das Modell liegt lokal im Unterordner `model`.

Modell-Link: https://teachablemachine.withgoogle.com/models/2GzoMM4XW/
