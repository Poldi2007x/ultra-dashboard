# Ultra Dashboard

Eine mobile Web-App für den KuKirin G4 Ultra 2026 mit einem lokalen Akku-Protokoll, BLE-Geräteerkennung und zeitgesteuerter Browser-Diagnose.

## GitHub Pages

1. Veröffentliche den Branch `main` in einem GitHub-Repository.
2. Öffne in GitHub **Settings → Pages**.
3. Wähle **Deploy from a branch**, den Branch `main` und das Verzeichnis `/ (root)`.
4. Speichere die Einstellung und öffne die bereitgestellte HTTPS-Adresse.

Die komplette App befindet sich in `index.html`. Es ist kein Build-Schritt erforderlich.

## Daten

- Das Dashboard zeigt unbekannte Fahrzeugmesswerte als Striche an. Es erzeugt keine simulierte Telemetrie.
- Die Akku-Notizen werden lokal im Browser gespeichert.
- Die Geräteerkennung erfasst den vom Browser angezeigten BLE-Gerätenamen. Sie öffnet keine GATT-Verbindung und spricht keine Fahrzeugdienste an.
- Der 60-Sekunden-Test prüft die Web-Bluetooth-Schnittstelle des Browsers in regelmäßigen Abständen. Das Ergebnis belegt die Browser-Unterstützung, nicht die Erreichbarkeit von Fahrzeugtelemetrie.
- Der Diagnosebericht kann lokal als JSON gespeichert werden.

