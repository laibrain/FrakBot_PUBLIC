# FrakBot – Tutorial für Einsteiger

Mit dieser Anleitung richtest du FrakBot auf einem Discord-Testserver ein und probierst die wichtigsten Funktionen aus. Der Bot muss von seinem Betreiber gestartet und online gehalten werden.

## 1. Bot zum Server hinzufügen

Ein Serveradministrator lädt FrakBot über den vom Botbetreiber bereitgestellten Einladungslink ein. Der Link muss die Berechtigungen für `bot` und `applications.commands` enthalten. Gib dem Bot nur die Rechte, die seine Funktionen brauchen. Für Panels sind typischerweise Nachrichten senden und Embeds senden nötig. Wenn der Bot Rollen setzen oder entfernen soll, braucht er „Rollen verwalten“.

Verschiebe die Botrolle in der Rollenliste über die Rollen, die FrakBot verwalten soll. Sonst kann Discord die Rollenänderung blockieren.

## 2. Servermitglieder-Intent aktivieren

Der Betreiber öffnet die Bot-Anwendung im Discord Developer Portal und aktiviert unter **Bot** den privilegierten **Server Members Intent**. Das ermöglicht die Anzeige der Mitglieder mit der Im-Dienst-Rolle im Stempeluhr-Panel. Der Betreiber muss den Bot danach neu starten.

## 3. Server einrichten

Führe auf dem Server `/setup` aus. Wähle dort die Verwaltungsrolle, die Im-Dienst-Rolle, die Abmeldungsrolle sowie den Kanal für Schichten und Dienstnummern. Die Einstellungen gelten für diesen Server. Ein weiterer Server richtet seine Werte separat ein.

Über das Setup-Panel kannst du auch Präfixe und Format der Dienstnummern, Rollenbereiche und die Bot-Präsenz konfigurieren. Der Bot-Owner kann dort Anfragen zu erhöhten Nummernlimits freigeben.

## 4. Stempeluhr-Panel anlegen

Wähle im Setup-Panel **Stempeluhr-Panel erstellen/aktualisieren**. Dadurch erscheint ein sichtbares Panel im eingerichteten Kanal. Mitglieder können dort ein- und ausstempeln und den Status ansehen. Das Panel zeigt die aktiven Stempelungen und Mitglieder mit der Im-Dienst-Rolle.

Teste es mit einem Testkonto: Klicke auf **Einstempeln** und prüfe die Anzeige sowie die Rollenvergabe. Klicke danach auf **Ausstempeln** und prüfe, dass die Stempelung endet und die Im-Dienst-Rolle entfernt wird.

## 5. Die wichtigsten Befehle testen

- `/clockin` und `/clockout`: Dienst manuell starten und beenden.
- `/shiftboard` und `/dienstzeiten`: Schichtübersicht und persönliche Dienstzeit ansehen.
- `/wochenbericht`: Wochenübersicht aufrufen.
- `/abmelden` und `/abmeldung_beenden`: Abwesenheit eintragen oder beenden.
- `/rpping`: RP-Unterstützung anfragen.
- `/dienstnummer`: Dienstnummer beantragen oder anzeigen.
- `/befoerderung` und `/degradierung`: Personaländerungen dokumentieren.
- `/verwarnung` und `/suspendierung`: Sanktionen eintragen. Eine Rolle kann optional zugewiesen werden.
- `/sanktionsuebersicht`: Sanktionsübersicht aufrufen.
- `/sanktion entfernen`: Sanktion als inaktiv markieren.

Die Befehle erfordern passende Rechte und teils eingerichtete Rollen oder Kanäle. Probiere Personalbefehle zunächst auf einem Testserver und mit Testmitgliedern.

## 6. Dienstnummern konfigurieren

Trage im Setup ein oder mehrere Präfixe ein, zum Beispiel `FW-` oder `RD-`. Weise anschließend unter **Rangbereiche** Nummernspannen bestimmten Rollen zu. Beispiel: `FW-` von 0 bis 15 für eine Führungsrolle und 16 bis 75 für eine weitere Rolle. Die Bereiche für dasselbe Präfix dürfen sich nicht überschneiden.

Die Standardgrenzen sind zwei Präfixe und 200 Nummern. Größere Limits werden im Panel zur Freigabe angefragt. Nummern werden im ausgewählten Kanal veröffentlicht.

## 7. Botstatus einstellen

Öffne im Setup-Panel **Botstatus einstellen**, um den Discord-Status und Aktivitätstext zu konfigurieren. Diese Präsenz ist global für die Bot-Instanz. Eine Änderung von einem Server wirkt sich daher auf die Anzeige des Bots auf anderen Servern aus.

## Wenn etwas nicht funktioniert

Prüfe, ob der Bot online ist, die nötigen Rechte besitzt und seine Rolle über den verwalteten Rollen liegt. Stelle sicher, dass der Members Intent aktiv ist, wenn die Mitgliederliste nicht erscheint. Bei Server- oder Berechtigungsfragen wende dich an den Betreiber der Bot-Instanz.

Führe erste Tests mit Testrollen und Testmitgliedern durch. Veröffentliche keine echten Sanktionen oder sensiblen Personaldaten in einem Testserver.
