# FrakBot – Befehlsübersicht

Die folgende Übersicht beschreibt die in der aktuellen Bot-Version verfügbaren Slash- und Economy-Präfixbefehle. Slash-Befehle beginnen mit `/`; Economy-Befehle werden mit `e.` aufgerufen. Welche Funktionen verfügbar sind, hängt von der Einrichtung und den Rollenrechten des jeweiligen Discord-Servers ab.

## Einrichtung

| Befehl | Zweck |
|---|---|
| `/setup` | Öffnet das serverbezogene Setup-Panel. Nur der Serverinhaber kann die Grundeinrichtung bearbeiten. |
| `/economy` | Öffnet die Economy-Einrichtung für den Server. |

## Dienst und Schichten

| Befehl | Zweck |
|---|---|
| `/clockin [notiz]` | Beginnt eine erfasste Dienstzeit; die Notiz ist optional. |
| `/clockout` | Beendet die eigene aktive Dienstzeit. |
| `/shiftboard` | Zeigt aktuell laufende Schichten und den Dienststatus. |
| `/leaderboard <zeitraum> [von] [bis]` | Sortiert Dienstzeiten nach Allzeit, aktueller Woche oder einem benutzerdefinierten Datumsbereich. |
| `/dienstzeiten` | Zeigt die eigenen Dienstzeiten der letzten sieben Tage. |
| `/schichtverlauf <person> [von] [bis]` | Zeigt die täglichen Schichtzeiten einer Person. |
| `/dienstzeit-admin <person> <aktion> <grund> [minuten]` | Stempelt eine Person aus oder korrigiert deren erfasste Dienstzeit. Admin-Berechtigung erforderlich. |

## Abmeldungen und RP-Unterstützung

| Befehl | Zweck |
|---|---|
| `/abmelden <grund> <bis>` | Trägt eine Abmeldung bis zum angegebenen Datum ein. |
| `/abmeldung_beenden` | Beendet die eigene aktive Abmeldung. |
| `/abmeldungen` | Zeigt aktive Abmeldungen des Servers. |
| `/rpping <text>` | Fordert RP-Unterstützung an; die Nutzungsrolle wird im Setup festgelegt. |

Das Abmeldungspanel kann alternativ über das im Setup eingerichtete Panel verwendet werden.

## Dienstnummern

| Befehl | Zweck |
|---|---|
| `/dienstnummern-antrag <variante> <nummer>` | Trägt eine freie, für die eigene Rolle zulässige Dienstnummer ein. |
| `/dienstnummer entfernen <variante> <nummer> [person]` | Entfernt eine Dienstnummer. Ohne Person wird die eigene Nummer ausgetragen; eine fremde Nummer darf nur von berechtigten Admins entfernt werden. |

## Personal und Sanktionen

Diese Befehle sind für die konfigurierte Adminrolle und den Serverinhaber vorgesehen.

| Befehl | Zweck |
|---|---|
| `/befoerderung` | Dokumentiert eine Beförderung und wechselt die ausgewählten Discord-Rollen. |
| `/degradierung` | Dokumentiert eine Degradierung und wechselt die ausgewählten Discord-Rollen. |
| `/verwarnung` | Dokumentiert eine Verwarnung; eine Rolle und weitere Angaben sind optional. |
| `/suspendierung` | Dokumentiert eine Suspendierung; der Grund ist erforderlich, Dauer und Rolle sind optional. |
| `/sanktionsuebersicht [person]` | Zeigt Sanktionen einer Person oder – ohne Person – die Übersicht des Servers. |
| `/sanktion entfernen [person] [sanktions_id]` | Entfernt eine Sanktion oder Sanktionen einer Person. |

## Economy-Befehle

Die Economy wird pro Server mit `/economy` aktiviert und eingerichtet. Präfixbefehle benötigen den **Message Content Intent** im Discord Developer Portal. Der jeweilige Server muss die Economy aktiviert haben. Geldbeträge bei `e.money` werden als ganze Zahlen angegeben; positive Beträge schreiben gut, negative ziehen Geld ab. Das System verhindert negative Kontostände. Angezeigte Geldbeträge, Gehälter und Auftragsbelohnungen werden mit `€` ausgewiesen.

| Befehl | Zweck |
|---|---|
| `e.bal [@Person]` | Zeigt den Kontostand der aufgerufenen Person oder einer ausgewählten Person. Alias: `e.balance`. |
| `e.lb` | Zeigt das Economy-Leaderboard. Alias: `e.leaderboard`. |
| `e.money spieler ID +/-BETRAG` | Ändert den Kontostand eines Spielers, zum Beispiel `e.money spieler SPIELER-ID +100`. Nur Admins. |
| `e.money rolle ID +/-BETRAG` | Ändert das Rollen-Konto, zum Beispiel `e.money rolle ROLLEN-ID -25`. Nur Admins. |
| `e.money @Person +/-BETRAG` | Alternative Kurzform für ein Spielerkonto. Eine Erwähnung oder eine reine numerische ID ist möglich; eine reine ID wird als Spieler behandelt. Nur Admins. |
| `e.money @Rolle +/-BETRAG` | Alternative Kurzform für ein Rollen-Konto. Nur Admins. |
| `e.auftrag BELOHNUNG BESCHREIBUNG` | Veröffentlicht einen Auftrag mit Belohnung; ein Bild kann als Nachrichtenanhang beigefügt werden. Die Eingabenachricht wird nach Möglichkeit gelöscht; die Auftragsnachricht bleibt bis zum Abschluss bestehen und wird dann entfernt. Admins erstellen und schließen Aufträge ab. Teilnehmende erhalten beim Abschluss jeweils die volle Belohnung. |
| `e.gehaltanpassen @Person` | Öffnet die Lohnverwaltung für eine Person; eine ID kann ebenfalls verwendet werden. Nur Admins. |
| `e.gehaltsrolle ROLLEN-ID STUNDENLOHN` | Legt den Stundenlohn einer Rolle fest. Alias: `e.gehaltrolle`. Dezimalwerte wie `14.5` sind möglich. Nur Admins. |
| `e.gehaltsübersicht` | Zeigt konfigurierte Rollen- und individuelle Stundenlöhne. Nur Admins. |

Beim Einstempeln wird der gültige Stundenlohn festgehalten. Beim Ausstempeln wird die anteilige Vergütung dem Spielerkonto gutgeschrieben. Individuelle Löhne haben Vorrang vor Rollenlöhnen; andernfalls gilt der konfigurierte Standardlohn.

## Hinweise

Die Befehlsnamen und Optionen können in Discord abhängig von der Synchronisierung des Bots und den Serverberechtigungen sichtbar sein. Bei einem selbst betriebenen Bot muss nach einem Update der laufende Prozess neu gestartet werden. Diese öffentliche Übersicht enthält keine Zugangsdaten, Bot-Quellcodes oder personenbezogenen Daten.
