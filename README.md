![BlackIce NetScope](logo.svg)

# BlackIce NetScope 5.0.5

Installation für Linux auf AMD64 mit systemweitem Docker Engine und Compose v2 mit --wait. Der Host benötigt Bash, Python 3, OpenSSL, curl, iproute2, flock und die üblichen GNU-Werkzeuge. Apache und MariaDB laufen im Image. Die Installation verwendet Host-Netzwerk für Apache und die App. Die Datenbank hat nur einen lokalen Unix-Socket.

Starte den Installer der passenden Architektur mit sudo bash. Wähle eine private LAN-Adresse, wenn mehrere zur Auswahl stehen. Die Standardports sind 18443 für HTTPS und 18787 für das interne Backend auf Loopback. Beim ersten Start können LAN_IP, HTTPS_PORT, BACKEND_PORT und BLACKICE_DIR über die Umgebung gesetzt werden. Wähle ein neues Installationsverzeichnis. Bestehende Testinstallationen und Datenbanken werden nicht übernommen.

Prüfe den ausgegebenen Fingerabdruck des selbst signierten Zertifikats. Bei der Ersteinrichtung brauchst du den angezeigten Code, ein Passwort mit mindestens zwölf Zeichen und eine Authenticator-App. Sichere recovery.key getrennt vom Server. Das Verzeichnis backups enthält verschlüsselte Sicherungen. Ein anderer Host benötigt seinen eigenen Schlüssel. Die Sicherung enthält keine privaten TLS-Schlüssel.

## Verwaltung

Im Installationsordner als root ausführen.

- bash manager.sh status zeigt die Container.
- bash manager.sh setup ersetzt bei noch offenem Setup den Einmalcode.
- bash manager.sh stop beendet die Installation und behält die Daten.
- bash manager.sh start startet die Basisdienste erneut.
- Router verwalten verbindet die eigene FRITZ!Box über TR-064 mit HTTPS. Fingerabdruck unabhängig prüfen. Der Autostart speichert Profil und Schlüssel im selben geschützten Datenverzeichnis außerhalb des Backups. Zum Entfernen „Trennen und löschen“ wählen.
- bash manager.sh vpn aktiviert den optionalen VPN-Dienst mit NET_ADMIN in einem eigenen Docker-Netz. OpenVPN setzt /dev/net/tun voraus. Der Dienst ist für den Abruf von Standortinventar vorgesehen. Er ändert keine Hostrouten. Mit bash manager.sh vpn-stop beenden.

Weitere Standorte kannst du in der Oberfläche anlegen. Ein Standort ist ein Inventarfilter. Eine eingetragene Netzadresse allein stellt keine Verbindung her.

Das Image enthält das kompilierte Backend. Browserdateien und Hilfsskripte bleiben lesbar. Keine allgemeine Freigabe für Internetzugriff. Vor Veröffentlichung das Image und alle mitgelieferten Lizenzen prüfen.

© Malte Speck

## English

Install the matching Linux AMD64 release with sudo bash on a machine with Docker Engine and Compose v2. The installer uses a private LAN address. HTTPS_PORT defaults to 18443 and BACKEND_PORT to 18787. Use a fresh BLACKICE_DIR. Check the printed certificate fingerprint before entering the setup code. Choose English at sign-in or in the sidebar. Use a password of at least 12 characters and an authenticator app. Keep recovery.key safe and separate.

From the installation directory use sudo bash manager.sh with status, stop, start or setup. The Manage router dialog reads the FRITZ!Box home network and associated Wi-Fi clients via TR-064. Verify the router fingerprint independently. Use Manage router in the app. Automatic reconnect stores the encrypted profile and key together on the host outside the backup. The optional vpn service retrieves an existing HTTPS site inventory in an isolated network. Additional sites are inventory filters. This release does not provide active remote network scans. Access should stay on trusted networks.

© 2026 Malte Speck

## Downloads

- [Docker and Native Linux](https://github.com/JeromeX/BlackIce-NetScope/releases/latest)
- [Docker Hub](https://hub.docker.com/r/meerheimatliebe/blackice-netscope)

Version: 5.0.5 — AMD64

Docker Scout: 0 critical / 0 high vulnerabilities at release.
