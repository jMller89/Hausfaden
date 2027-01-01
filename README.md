# Hausfaden

Hausfaden verwaltet Dokumente, Finanzen, E-Mail, Medien, Inventar, Zähler, Rezepte und Smart Home für Haushalt und kleines Büro. Die Anwendung läuft dauerhaft auf einem Windows-11-Rechner im Heimnetz (z. B. einem Mini-PC) und wird im Browser bedient.

## Voraussetzungen

- Windows 11 (Home oder Pro), 64 Bit
- Administratorrechte für die Installation
- Mindestens 8 GB Arbeitsspeicher, empfohlen 16 GB
- Mindestens 10 GB freier Speicherplatz, empfohlen 64 GB; die Daten können auf ein zweites Laufwerk gelegt werden

## Installation

1. Die aktuelle Version unter [Releases](https://github.com/jMller89/Hausfaden/releases/latest) herunterladen: `Hausfaden-Setup-<Version>.exe`.
2. Die Datei starten. Das Setup prüft die Voraussetzungen und stellt ein paar Fragen, etwa nach dem Speicherort der Daten und dem Namen im Heimnetz.
3. Zum Schluss öffnet sich der Browser mit der Ersteinrichtung.

**Hinweis zur Warnung von Windows:** Die Version 0.1.0 ist nicht signiert. Windows SmartScreen zeigt deshalb „Der Computer wurde durch Windows geschützt“. Dann auf **Weitere Informationen** und **Trotzdem ausführen** klicken. Die Signatur folgt in einer späteren Version.

## Zugriff im Heimnetz

- Hausfaden ist über HTTPS im Heimnetz erreichbar. Das Setup erzeugt dafür ein eigenes Zertifikat.
- Auf anderen Geräten (Browser) das Stammzertifikat aus der Seite **Gerät einrichten** herunterladen und installieren.
- Die Seite **Gerät einrichten** zeigt außerdem einen QR-Code für die Hausfaden-App auf dem Handy.

## Updates

Hausfaden prüft, ob eine neue Version verfügbar ist, und zeigt dann einen Hinweis. Das Update installiert die neue Version über das Setup; die Daten bleiben erhalten.

## Deinstallation

Über **Einstellungen → Apps → Installierte Apps** den Eintrag Hausfaden entfernen. Beim Entfernen lässt sich wählen, ob die Daten erhalten bleiben.

## Hilfe und Support

- Die Statusseite in Hausfaden zeigt den Zustand des Dienstes und die Protokolle.
- Über die Statusseite lässt sich ein Supportpaket erstellen, das man bei einer Rückfrage mitschicken kann.

## Lizenzen

Die Lizenztexte der verwendeten Fremdkomponenten liegen im Installationsordner unter `licenses`.

## Status

Version 0.1.0 ist eine frühe Version. Die Installation wurde auf Windows Server 2025 geprüft; eine Prüfung auf Windows 11 steht noch aus.
