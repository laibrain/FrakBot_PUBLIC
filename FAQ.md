# Häufige Fragen

## Muss ich eine Datenbank selbst anlegen?

Nein. Der Betreiber erstellt beim ersten Start automatisch eine lokale SQLite-Datenbank. Sie speichert Einstellungen und Funktionsdaten. Der Betreiber muss die Datei und ihre Backups schützen und sichern.

## Können mehrere Discord-Server den Bot gleichzeitig nutzen?

Ja. Jeder Server richtet den Bot separat ein. Die Anwendungsdaten werden mit der jeweiligen Server-ID gespeichert. Die Bot-Präsenz ist dagegen global für die gesamte Bot-Instanz.

## Können mehrere Bot-Prozesse dieselbe SQLite-Datei verwenden?

Der vorgesehene Betrieb verwendet eine Bot-Instanz pro SQLite-Datei. Für mehrere Prozesse oder größere Installationen sollte der Betreiber eine zentrale Datenbanklösung prüfen.

## Ist der Bot immer online?

Nur solange der Betreiber den Prozess auf einem laufenden Computer oder Hostingdienst ausführt. Ein geschlossenes Terminal oder ein ausgeschalteter Server kann den Bot offline nehmen.

## Was passiert bei Rollenproblemen?

Prüfe, ob die Botrolle über der zu ändernden Rolle steht und ob FrakBot die nötige Berechtigung besitzt. Prüfe außerdem, ob im Setup die richtige Rolle und der richtige Kanal gewählt wurden.

## Wie funktionieren Dienstnummern-Limits?

Die Standardeinstellung erlaubt bis zu zwei Präfixe und bis zu 200 Nummern. Höhere Limits müssen im Setup-Panel beantragt und vom Bot-Owner freigegeben werden.

## Wo melde ich ein Sicherheitsproblem?

Nutze den privaten Kontaktweg in [SECURITY.md](SECURITY.md). Poste keine Tokens, Datenbankdateien oder personenbezogenen Daten in öffentlichen Issues.
