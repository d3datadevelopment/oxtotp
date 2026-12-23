[![deutsche Version](https://logos.oxidmodule.com/de2_xs.svg)](README.md)
[![english version](https://logos.oxidmodule.com/en2_xs.svg)](README.en.md)

# 2-Faktor-Authentisierung (Einmalpasswort) für OXID eShop

Dieses Modul stellt eine 2-Faktor-Authentisierung (zeitabhängiges Einmalpasswort / TOTP) zum Login in Front- und Backend zusätzlich zu Benutzername und Passwort zur Verfügung.

## Features

- Aktivierung und Einrichtung im Front- und Backend möglich
- Authentisierung wird bei Benutzerkonten gezeigt, die dieses aktiviert haben - sonst die übliche Standardanmeldung
- Einrichtung des Zugangs in der Auth-App kann durch scanbaren QR-Code oder kopierbare Zeichenkette erfolgen
- Validierung der Einmalpassworte und Generierung der QR-Codes werden ausschließlich innerhalb des Shops durchgeführt - keine Kommunikation nach außen nötig
- einmal verwendbare Backupcodes ermöglichen auch eine (begrenzte) Anmeldung ohne Auth-App
- für Adminbenutzer kann die Einrichtung des zweiten Faktors verpflichtend eingestellt werden

### Einrichtung
![Einrichtung Backend](assets/setup_backend.jpg "Einrichtung Backend")
![Einrichtung Frontend](assets/setup_frontend.png "Einrichtung Frontend")

### Login
![Login Backend](assets/login_backend.png "Login Backend")
![Login Frontend](assets/login_frontend.png "Login Frontend")

## Nutzung

Nach der Aktivierung richten Shopkunden den zweiten Faktor in ihrem Konto ein. Admins können ihn in der Benutzerverwaltung konfigurieren. Die Einstellung zur verpflichtenden Admin-2FA befindet sich unter „Erweiterungen → Module → (D3) zweiter Faktor – Einmalpasswort → Einstell.“.

Die Auth-App erzeugt alle 30 Sekunden einen neuen sechsstelligen Code. Das Modul berücksichtigt eine Zeitabweichung von bis zu zwei Sekunden. Bei der Einrichtung werden zehn Backupcodes erzeugt und angezeigt. Jeder Code ist einmal verwendbar; beim Erzeugen eines neuen Satzes werden noch vorhandene Codes ersetzt. Die Codes sollten sicher aufbewahrt werden.

Nach fünf ungültigen Codeversuchen wird die OTP-Prüfung für 60 Sekunden gesperrt. Eine erfolgreiche OTP-Prüfung setzt den Fehlversuchszähler zurück.

## Systemanforderungen

Dieses Paket erfordert PHP 8.1 oder höher und einen mit Composer installierten OXID eShop in einer der folgenden Versionen:

- 7.0.x
- 7.1.x
- 7.2.x
- 7.3.x
- 7.4.x
- 7.5.x
- 7.6.x

und dessen Anforderungen.

Im Standard wird das Apex-Theme (Twig) unterstützt. Andere Themes können Anpassungen erfordern.

## Erste Schritte

Öffnen Sie eine Kommandozeile und navigieren Sie zum Stammverzeichnis des Shops (Elternverzeichnis von source und vendor). Führen Sie den folgenden Befehl aus. Passen Sie die Pfadangaben an Ihre Installationsumgebung an.

```
composer require d3/oxid-twofactor-onetimepassword
```

Aktivieren Sie das Modul im Shopadmin unter "Erweiterungen -> Module".

Die nötige Konfiguration finden Sie im selben Bereich im Tab "Einstell.".

### ergänzende Installationhinweise

- [Anpassen der Datenbankstruktur](migration/README.md)

## Changelog

Siehe [CHANGELOG](CHANGELOG.md) für weitere Informationen.

## Beitragen

Wenn Sie eine Verbesserungsvorschlag haben, legen Sie einen Fork des Respoitories an und erstellen Sie einen Pull Request. Alternativ können Sie einfach ein Issue erstellen. Fügen Sie das Projekt zu Ihren Favoriten hinzu. Vielen Dank.

- Erstellen Sie einen Fork des Projekts
- Erstellen Sie einen Feature Branch (git checkout -b feature/AmazingFeature)
- Fügen Sie Ihre Änderungen hinzu (git commit -m 'Add some AmazingFeature')
- Übertragen Sie den Branch (git push origin feature/AmazingFeature)
- Öffnen Sie einen Pull Request

## Lizenz
(Stand: 17.10.2018)

Vertrieben unter der GPLv3 Lizenz.

```
Copyright (c) D3 Data Development (Inh. Thomas Dartsch)

Diese Software wird unter der GNU GENERAL PUBLIC LICENSE Version 3 vertrieben.
```

Die vollständigen Copyright- und Lizenzinformationen entnehmen Sie bitte der [LICENSE](LICENSE.md)-Datei, die mit diesem Quellcode verteilt wurde.

## Credits

Zu diesem Modul haben beigetragen:

- Tobias Matthaiou

Vielen Dank.
