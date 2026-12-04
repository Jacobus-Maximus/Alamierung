# Leitstelle – Alarmierung (Übungssimulation)

Simulierte Leitstellen-Alarmierung für Rettungsdienst-Übungen. **Nur für Übungszwecke.**

**Live:** https://jacobus-maximus.github.io/alamierung/

## So funktioniert's

1. Leitstelle öffnen, Szenario-Vorlage wählen oder Einsatz selbst zusammenstellen.
2. **Vorschau** zeigt die Alarmansicht auf dem eigenen Gerät.
3. **Alarm senden** erzeugt einen Link (`…#alarm-…`), der alle Einsatzdaten enthält.
4. Link per iMessage, AirDrop oder Mail an das Empfänger-iPad schicken – beim Öffnen erscheint die rot blinkende Alarmanzeige mit Alarmton.

Es gibt keinen Server: alles steckt in der einen Datei `index.html`, die Einsatzdaten reisen im Link mit.

## Anpassen

Auswahllisten (Stichworte, Fahrzeuge, Objekte, Besonderheiten, Szenarien) stehen im `CONFIG`-Block am Anfang des `<script>` in `index.html`.
