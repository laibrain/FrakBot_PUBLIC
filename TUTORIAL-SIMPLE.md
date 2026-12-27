# FrakBot – Tutorial für Einsteiger

Mit dieser Anleitung richtest du FrakBot auf einem Discord-Testserver ein und prüfst die wichtigsten Funktionen. Der Betreiber muss den Bot starten und online halten.

## 1. Bot zum Server hinzufügen

Ein Serveradministrator lädt FrakBot über den Einladungslink des Betreibers ein. Der Link braucht die Bereiche `bot` und `applications.commands`. Gib dem Bot nur die Berechtigungen, die seine Funktionen benötigen. Für Panels braucht er mindestens die passenden Kanalrechte. Zum Ändern von Rollen braucht er „Rollen verwalten“.

Verschiebe die Botrolle in der Rollenliste über die Rollen, die FrakBot verwalten soll. Sonst kann Discord die Rollenänderung blockieren.

## 2. Servermitglieder-Intent aktivieren

Der Betreiber öffnet die Bot-Anwendung im Discord Developer Portal und aktiviert unter **Bot** den privilegierten **Server Members Intent**. Das ermöglicht die Anzeige von Mitgliedern mit der Im-Dienst-Rolle im Stempeluhr-Panel. Für Economy-Präfixbefehle muss zusätzlich **Message Content Intent** aktiviert sein. Danach muss der Betreiber den Bot neu starten.

## 3. Server einrichten

Der Serverinhaber führt `/setup` aus. Nur der Serverinhaber kann das Setup-Panel öffnen und Änderungen daran speichern. Wähle dort die Adminrolle, Im-Dienst-Rolle, Abmeldungsrolle und den Schicht-/Dienstnummernkanal. Die Konfiguration gilt nur für diesen Server.

Öffne **Dienstnummern verwalten**, um Präfixe und Ziffernformat zu konfigurieren, Rollenbereiche festzulegen und die Nummern-Embeds zu veröffentlichen. Pro Rangbereich erscheint ein Embed mit allen Nummern, freien Plätzen und aktuellen Inhabern.

## 4. Stempeluhr-Panel anlegen

Wähle **Stempeluhr-Panel erstellen/aktualisieren**. Das sichtbare Panel erscheint im Schichtkanal. Mitglieder können sich dort ein- und ausstempeln sowie den Status prüfen. Das Panel zeigt laufende Stempelungen und Mitglieder mit der Im-Dienst-Rolle.

Teste es mit einem Testkonto. Prüfe beim Einstempeln, ob die Im-Dienst-Rolle vergeben wird. Prüfe nach dem Ausstempeln, ob sie wieder entfernt wird.

## 5. Abmeldungspanel einrichten

Öffne im Setup **Abmeldungspanel einrichten**. Wähle den Kanal und klicke auf **Panel erstellen/aktualisieren**. Das öffentliche Panel zeigt aktive Abmeldungen mit Zeitraum und verbleibender Dauer.

Ein Mitglied klickt auf **Abmeldung eintragen** und gibt Von, Bis und Grund ein. Beide Datumsfelder nutzen das Format `DDMMYYYY`, zum Beispiel `01012027`. Die Abmeldungsrolle wird beim Eintragen vergeben und nach Ablauf entfernt.

## 6. RP-Ping einrichten

Wähle im Setup **RP-Ping einrichten**. Setze eine Zielrolle, die beim Ping erwähnt wird, und eine Nutzungsrolle, deren Mitglieder `/rpping` verwenden dürfen. Danach kann ein berechtigtes Mitglied den Befehl mit einer kurzen Beschreibung ausführen.

## 7. Dienstnummer beantragen oder austragen

Mit `/dienstnummern-antrag` gibst du das Präfix und die gewünschte Nummer an, zum Beispiel `FW-` und `1` für `FW-01`. Die Nummer wird sofort eingetragen, sofern sie frei ist und dein Mitgliedskonto zur Rolle des Nummernbereichs gehört. Eine fremde, bereits vergebene oder nicht für deine Rolle freigegebene Nummer wird abgelehnt. Das zugehörige Bereichs-Embed aktualisiert sich automatisch.

Mit `/dienstnummer entfernen` kannst du deine eigene Dienstnummer austragen. Eine Nummer eines anderen Mitglieds darf nur die konfigurierte Adminrolle entfernen; dafür wählst du zusätzlich die Person aus.

Die Standardgrenzen sind zwei Präfixe und 200 Nummern.

## 8. Weitere Befehle testen

- `/clockin` und `/clockout`: Dienst manuell starten und beenden.
- `/shiftboard` und `/dienstzeiten`: Schichtübersicht und persönliche Dienstzeit ansehen.
- `/leaderboard`: Dienstzeiten nach Allzeit, aktueller Woche oder eigenem Datumsbereich sortieren.
- `/abmelden` und `/abmeldung_beenden`: Abmeldung als Slash-Befehl eintragen oder beenden.
- `/rpping`: RP-Unterstützung anfragen. Nutzt die im Setup gewählte Rollenberechtigung.
- `/befoerderung` und `/degradierung`: Discord-Rolle auswählen, bisherige Rolle entfernen und neue Rolle vergeben. Signaturen wählst du als Mitglieder aus.
- `/verwarnung` und `/suspendierung`: Sanktion eintragen. Bei einer Suspendierung sind Grund Pflicht und Dauer optional. Eine Rolle kann optional gesetzt werden.
- `/sanktionsuebersicht` und `/sanktion entfernen`: Verwarnungen ansehen und Sanktionen aufheben.

Personal-/Sanktionsbefehle stehen nur der festgelegten Adminrolle und dem Serverinhaber offen. Teste Personalbefehle zuerst mit Testrollen und Testmitgliedern.

## 9. Economy verwenden

Der Serverinhaber richtet die Economy mit `/economy` ein und aktiviert sie. Stundenlöhne können als Standard, pro Rolle oder individuell festgelegt werden. Eine abgeschlossene Dienstzeit schreibt die anteilige Vergütung automatisch gut.

Mit `e.bal` prüfst du deinen Kontostand; `e.bal @Person` zeigt den Kontostand einer anderen Person. `e.lb` zeigt das Leaderboard. Admins können mit `e.money spieler ID +100` Geld hinzufügen oder mit `e.money rolle ID -25` Geld von einem Rollen-Konto abziehen. Alternativ funktionieren Erwähnungen wie `e.money @Person +100` und `e.money @Rolle -25`. Eine reine numerische ID wird als Spieler-ID behandelt. Weitere Präfixbefehle sind in der [Befehlsübersicht](COMMANDS.md) dokumentiert.

## Wenn etwas nicht funktioniert

Prüfe, ob der Bot online ist, die benötigten Kanal- und Rollenrechte hat und seine Rolle über den verwalteten Rollen steht. Wenn die Mitgliederliste fehlt, prüfe den Server Members Intent. Bei Setup- oder Berechtigungsfragen wende dich an den Betreiber der Bot-Instanz.

Führe erste Tests mit Testrollen und Testmitgliedern durch. Veröffentliche keine echten Sanktionen oder sensiblen Personaldaten auf einem Testserver.
