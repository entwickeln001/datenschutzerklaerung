# Datenschutzerklärung für die App „Domus“

Stand: 29. Dezember 2026

## 1. Verantwortlicher

Plurania – Entwickler der App „Domus“
E-Mail: entwickeln10@gmail.com

## 2. Kurzfassung

Domus ist eine Smart-Home-App für dein Heimnetz (WLED, Hyperion, Tapo-Steckdosen). Die App verwendet **kein Benutzerkonto**, **keine Werbung**, **keine Analyse- oder Tracking-Dienste** und gibt **keine Daten an Dritte weiter**. Der Entwickler kann deine Daten zu keinem Zeitpunkt lesen. Deine Daten liegen **verschlüsselt auf deinem Handy** und – freiwillig – auf **deinem eigenen Raspberry-Pi-Server** zu Hause. Geräte im lokalen Netz spricht die App direkt an.

## 3. Welche Daten verarbeitet die App?

Die App verarbeitet nur Daten, die du selbst eingibst oder die deine Geräte im Heimnetz liefern:

- **Geräte:** Name, Typ und IP-Adresse deiner Geräte im Heimnetz (z. B. WLED, Hyperion, Tapo-Steckdosen) sowie deren aktueller Zustand
- **Szenen und Zeitpläne:** von dir angelegte Szenen, Automationen und Zeitpläne
- **Zugangsdaten:** Tapo-Zugang (E-Mail und Passwort deines Tapo-Kontos, nur damit die App die Steckdosen im lokalen Netz ansprechen kann) und der APP_KEY deines eigenen Servers
- **Server-Daten (nur mit eigenem Pi):** Sensor-Messwerte, Protokoll, Speicher- und Backup-Übersicht, Pi-hole-Statistik
- **Einstellungen:** z. B. Design, Verbindungsmodus, Grenzwerte, Auswahl für die Uhr
- **Erinnerungen:** Erinnerungen (Abstände) und – nur auf dem Handy – Kaufdatum und Name der Backup-Festplatte

Zugangsdaten werden auf dem Handy verschlüsselt gespeichert (Android Keystore). Alle Daten liegen im privaten App-Speicher, auf den andere Apps keinen Zugriff haben. Es gibt keine Konten und keine Anmeldung beim Entwickler.

## 4. Verbindungen der App

- **Geräte im lokalen Netz:** Domus spricht WLED, Hyperion und Tapo-Steckdosen direkt im Heimnetz an. Die Tapo-Steckdosen werden **lokal** gesteuert, **nicht über die TP-Link-Cloud**. Diese lokalen Verbindungen laufen teils unverschlüsselt (HTTP), bleiben aber im Heimnetz.
- **Eigener Raspberry-Pi-Server (optional):** Wenn du Adresse und APP_KEY deines Servers einträgst, verbindet sich die App mit ihm – im Heimnetz oder über Tailscale (ein privates VPN, das du selbst einrichtest; es gelten die Bedingungen von Tailscale). Auf dem Server werden deine Einstellungen, Szenen, Zeitpläne und Messwerte abgeglichen und gesichert. Beim Abgleich gehen auch der Tapo-Zugang (E-Mail und Passwort) und Hyperion-Tokens an deinen eigenen Pi, damit dieser die Geräte schalten kann. Auf dem Handy sind sie verschlüsselt gespeichert; die Übertragung im Heimnetz läuft je nach Einrichtung unverschlüsselt (HTTP), über Tailscale verschlüsselt. Der Server gehört dir; der Entwickler hat darauf keinen Zugriff.
- **Gerätesuche:** Zum Finden von Geräten sendet die App Anfragen im lokalen Netz (Multicast/Broadcast, z. B. mDNS).
- **Ohne Pi-Server** verlassen deine Daten das Heimnetz nicht. Domus selbst baut keine Verbindung zu Servern des Entwicklers oder zu Werbe- oder Analysediensten auf.

## 5. Berechtigungen

- **Internet / Netzwerkstatus / WLAN-Status:** für die Verbindung zu deinen Geräten im Heimnetz und zu deinem Server.
- **Zugriff auf das lokale Netz und Multicast:** um Geräte im Heimnetz zu suchen und direkt anzusprechen.
- **Benachrichtigungen:** z. B. Vorwarnung vor der Pi-Abschaltung oder Hinweise zu Geräten. Sie werden lokal erzeugt.
- **Wecker und Erinnerungen (exakte Alarme):** damit die Vorwarnung pünktlich erscheint.
- **Nach Neustart ausführen:** damit geplante Vorwarnungen nach einem Neustart erhalten bleiben.

## 6. Uhr-App (Wear OS)

Die Domus-App für Wear-OS-Uhren erhält den Pi-Status, Geräte, Szenen und die gewählten Schnellschalter vom Handy über die Wearable Data Layer von Google (Bluetooth bzw. WLAN zwischen deinen eigenen Geräten). Befehle von der Uhr (z. B. Schalten) gehen den gleichen Weg zurück an das Handy, das sie ausführt. Die Daten werden nur auf der Uhr gespeichert.

## 7. Weitergabe

Es erfolgt keine Weitergabe an Dritte. Die App enthält keine Werbung, keine Analyse-, Absturz- oder Tracking-Bibliotheken.

## 8. Google Play

Wenn du Domus über Google Play herunterlädst, verarbeitet Google dabei Daten (z. B. für Download und Absturzberichte, sofern du diese in Android erlaubst). Hierfür ist Google verantwortlich: https://policies.google.com/privacy

## 9. Speicherdauer und Löschung

Die Daten bleiben gespeichert, bis du sie löschst. Du kannst jederzeit
- Geräte, Szenen, Zeitpläne und Zugänge in der App löschen,
- alle App-Daten über die Android-Einstellungen („Speicher leeren“) löschen,
- die App deinstallieren – dabei werden alle Daten auf dem Handy entfernt.

Daten auf deinem eigenen Pi-Server löschst du dort selbst.

## 10. Kinder und Jugendliche

Die App erhebt keine personenbezogenen Daten beim Entwickler und ist daher auch für Jugendliche ohne Registrierung nutzbar.

## 11. Deine Rechte

Da der Entwickler keine personenbezogenen Daten von dir erhält oder speichert, können Auskunfts-, Berichtigungs- oder Löschanfragen in der Regel nicht auf beim Entwickler gespeicherte Daten angewendet werden – alle Daten liegen bei dir und unterliegen deiner Kontrolle. Bei Fragen kannst du dich jederzeit an die oben genannte Kontaktadresse wenden. Außerdem hast du das Recht, dich bei einer Datenschutz-Aufsichtsbehörde zu beschweren.

## 12. Änderungen

Wenn sich die App so ändert, dass weitere Daten verarbeitet werden, wird diese Erklärung angepasst. Das Datum oben zeigt den aktuellen Stand.
