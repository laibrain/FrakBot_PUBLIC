# Datenschutzhinweise für FrakBot

**Stand: 24. Dezember 2026**

> **Vor Veröffentlichung ergänzen:** Der Betreiber dieses Bots muss die markierten Angaben zu Verantwortlichem, Kontakt und Hosting eintragen. Diese Vorlage ersetzt keine Prüfung der für den konkreten Betrieb geltenden Datenschutzpflichten.

## Verantwortlicher und Kontakt

Verantwortlich für den Betrieb dieser Bot-Instanz ist **[Name oder Organisation des Betreibers ergänzen]**. Kontakt: **[öffentliche Kontaktmöglichkeit ergänzen]**. Der Betreiber einer konkreten Instanz kann vom Entwickler oder Eigentümer des Bot-Projekts abweichen.

## Was FrakBot verarbeitet

Wenn FrakBot auf einem Discord-Server eingesetzt wird, verarbeitet und speichert die Bot-Instanz Discord-Server- und Nutzerkennungen, soweit sie für die jeweilige Funktion nötig sind. Dazu gehören insbesondere:

- Server-, Rollen- und Kanal-IDs für die serverbezogene Einrichtung.
- Nutzer-IDs und Zeitstempel für Dienstbeginn, Dienstende und Dienstzeitberichte.
- Dienstnummern und deren Präfixe.
- Abwesenheitsgrund und gegebenenfalls ein Ablaufzeitpunkt.
- Personal- und Sanktionsangaben wie Maßnahme, Begründung, Zeitpunkt, Laufzeit, optionale Rolle, Rangangaben, Notiz, Unterschriften und Kennzeichnung als intern.
- Eine Nutzer-ID und gewünschte Limits, wenn jemand eine Freigabe für erweiterte Dienstnummern beantragt.
- Fraktions- und Embedtitel sowie die Bot-Präsenz-Einstellung.

Die Bot-Software verarbeitet Interaktionen mit Discord, um Befehle und Panels auszuführen. Discord verarbeitet Daten gemäß seinen eigenen Bedingungen und Datenschutzinformationen. FrakBot verwendet keine separate Analyse- oder Werbeplattform laut Projektkonfiguration.

## Zwecke

Die Daten werden verwendet, um Fraktionsfunktionen bereitzustellen: Einrichtung pro Server, Rollenverwaltung, Stempelzeiten und Berichte, Dienstnummern, Abmeldungen, RP-Pings sowie Personal- und Sanktionsverwaltung. Die gespeicherten Datensätze werden einem Discord-Server zugeordnet, damit Serverdaten voneinander getrennt bleiben.

## Speicherung und Aufbewahrung

Die Bot-Software speichert ihre Anwendungsdaten standardmäßig in einer SQLite-Datei auf dem System, auf dem der Betreiber den Bot ausführt. Der konkrete Hostingort, Zugriffsberechtigte, Backups und Aufbewahrungsfristen hängen vom Betreiber dieser Instanz ab. Der Betreiber sollte diese Angaben für seinen Betrieb ergänzen: **[Hostingort, Zugriff und Backup-Regeln ergänzen]**.

Dienstzeitbuchungen und Sanktionshistorien werden nicht automatisch nach einer allgemeinen Frist gelöscht. Abwesenheiten mit Ablaufzeitpunkt werden nach Ablauf automatisch entfernt. Abgelaufene oder entfernte Sanktionen werden in der Datenbank als inaktiv markiert und bleiben als Datensatz erhalten. Der Serverbetreiber muss angemessene Aufbewahrungs- und Löschregeln festlegen, Backups berücksichtigen und Anfragen betroffener Personen bearbeiten.

## Zugriff und Offenlegung

Serveradministratoren mit den im Discord-Server vergebenen Rechten können Funktionen ausführen, die Daten anzeigen oder ändern. Dazu zählen je nach Konfiguration Dienstübersichten und Sanktionsübersichten. Als intern markierte Personalvorgänge sind für entsprechend autorisierte Personen bestimmt; der Serverbetreiber muss Rollen und Befehlsrechte sorgfältig konfigurieren.

Der Betreiber sollte Zugriff auf die Bot-Umgebung und Datenbank auf notwendige Personen beschränken und die Datenbankdatei sowie Sicherungen schützen. Eine Weitergabe an Dritte außerhalb der Discord-Plattform ist nicht als eigene Funktion in der Projektkonfiguration vorgesehen. Hostinganbieter können jedoch im Rahmen ihres Dienstes Zugriff auf technische Infrastruktur haben.

## Rechte und Anfragen

Fragen zu Daten in einer konkreten Bot-Instanz sind an deren Betreiber zu richten: **[Kontakt ergänzen]**. Der Betreiber prüft Anfragen zu Auskunft, Berichtigung oder Löschung nach den für ihn geltenden Regeln und kann dazu Discord-IDs oder weitere Angaben zur Zuordnung benötigen. Dieses Dokument legt keine pauschale rechtliche Grundlage oder Aufbewahrungsfrist für alle Betreiber fest.

## Sicherheit und Änderungen

Der Betreiber ist für den Schutz des Bot-Tokens, der Datenbank, der Backups und der Serverberechtigungen verantwortlich. Zugangsdaten dürfen nicht in öffentlichen Repositories abgelegt werden. Bei Änderungen an Funktionen, Hosting oder Datenverarbeitung sollte der Betreiber diese Hinweise aktualisieren und die Nutzer informieren.

## Discord

FrakBot nutzt Discord als Plattform. Discord-Konten, Nachrichten und Interaktionen unterliegen zusätzlich den Bedingungen und Datenschutzinformationen von Discord. FrakBot wird nicht von Discord betrieben oder unterstützt.
