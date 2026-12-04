# Leitstelle – Alarmierung (Übungssimulation)

Simulierte Leitstellen-Alarmierung für Rettungsdienst-Übungen. **Nur für Übungszwecke.**

**Live:** https://jacobus-maximus.github.io/alamierung/

## So funktioniert's

1. Seite öffnen, **Raum-Code** festlegen (Admin und Zuschauer brauchen denselben).
2. **Admin / Leitstelle:** Einsatz zusammenstellen (oder Szenario-Vorlage), **Alarm senden**.
   Über „Zuschauer-Link teilen“ bekommen die anderen einen Link mit vorausgefülltem Raum-Code.
3. **Zuschauer / Fahrzeug:** zeigt „ALARMBEREIT“ und wartet. Kommt ein Alarm, erscheint sofort die rot blinkende Alarmanzeige mit Piepton.

Die Übertragung läuft über den kostenlosen Push-Dienst [ntfy.sh](https://ntfy.sh) (kein Account nötig).
Wer den Raum-Code kennt, kann mitlesen – also keine echten Patientendaten eintragen.

## Hinweise für iPhone/iPad

- Zuschauer-Gerät: Bildschirm an und Seite im Vordergrund lassen (die Seite versucht, die Displaysperre zu verhindern).
- Lautstärke hoch; Stummschalter möglichst aus.
- Mit „Ton testen“ vorher prüfen.

## Anpassen

Auswahllisten (Stichworte, Fahrzeuge, Objekte, Besonderheiten, Szenarien) stehen im `CONFIG`-Block am Anfang des `<script>` in `index.html`.
