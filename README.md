# Leitstelle – Alarmierung (Übungssimulation)

Simulierte Leitstellen-Alarmierung für Rettungsdienst-Übungen. **Nur für Übungszwecke.**

**Live:** https://jacobus-maximus.github.io/Alamierung/

## So funktioniert's

1. Seite öffnen, **Raum-Code** festlegen (Admin und Zuschauer brauchen denselben).
2. **Zuschauer:** Name eingeben, Fahrzeug wählen → „Alarmbereit melden“. Alarmiert wird nur, wenn das eigene Fahrzeug im Einsatz ausgewählt ist. Nach dem Quittieren: FMS-Status 3/4/7/8/1/2 senden.
3. **Admin:** wählt pro Alarm unter „Wer wird alarmiert?“ Leiter (Fahrzeug wird übernommen) und Helfer – nur diese werden alarmiert. Sieht alle angemeldeten Fahrzeuge mit Besatzung und Status, alarmiert Einsätze, sieht Quittierungen und Status live, kann Einsätze abbrechen oder erneut senden (Einsatzprotokoll).
   Stichworte und Fahrzeuge gibt es keine vorgegebenen: der Admin legt sie an, Zuschauer können beim Anmelden ein neues Fahrzeug anlegen – es landet automatisch in der Admin-Liste. Alles bleibt im Browser des Admin-Geräts gespeichert (✕ zum Löschen).

Mehrere Zuschauer auf demselben Fahrzeug = eine Besatzung: alle werden alarmiert und können quittieren; sendet jemand denselben Status nochmal, bleibt die Uhrzeit des ersten.

Die Übertragung läuft über den kostenlosen Push-Dienst [ntfy.sh](https://ntfy.sh) (kein Account nötig).
Wer den Raum-Code kennt, kann mitlesen – also keine echten Patientendaten eintragen.

## Hinweise für iPhone/iPad

- Zuschauer-Gerät: Bildschirm an und Seite im Vordergrund lassen (die Seite versucht, die Displaysperre zu verhindern).
- Lautstärke hoch; Stummschalter möglichst aus.
- Mit „Ton testen“ vorher prüfen.

## Anpassen

Standardlisten stehen im `DEF`-Block am Anfang des `<script>` in `index.html`.

## Gemeinsame Listen (config.json)

Stichworte, Objekte, Fahrzeuge und Besonderheiten für **alle Geräte** stehen in `config.json`.
Neu auf der Seite angelegte Einträge gelten zuerst nur auf dem Gerät (gestrichelter Rand).
Über „Listen für alle Geräte übernehmen“ (Admin-Ansicht) wird die komplette config.json kopiert –
dann auf GitHub `config.json` bearbeiten, Inhalt ersetzen, „Commit changes“. Nach 1–2 Minuten haben alle Geräte die Listen.
