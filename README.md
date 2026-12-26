<!-- JEROMEX-LICENSE-START -->
<div align="center">

![Closed Source](https://img.shields.io/badge/Source-Closed-e11d48?style=for-the-badge)
![Private Use](https://img.shields.io/badge/License-Private_Use_Only-0891b2?style=for-the-badge)
![Freeware](https://img.shields.io/badge/Price-Freeware-16a34a?style=for-the-badge)
![Commercial Use](https://img.shields.io/badge/Commercial_Use-Prohibited-dc2626?style=for-the-badge)

**Proprietary Software · Free for private use only**

Kostenlose Privatnutzung · Keine kommerzielle Nutzung · Closed Source

[License / Lizenz](LICENSE)

Copyright © 2026 Malte Speck (JeromeX)

</div>

<!-- JEROMEX-LICENSE-END -->

![BlackIce NetScope](logo.svg)

# BlackIce NetScope 7.0.1

**Discover. Visualize. Monitor. Manage.**

[English](#english) | [Deutsch](#deutsch)

![Version](https://img.shields.io/badge/version-7.0.1-blue)
![Architecture](https://img.shields.io/badge/architecture-AMD64-blue)
![Platform](https://img.shields.io/badge/platform-Linux-orange)
![Docker](https://img.shields.io/badge/Docker-supported-blue)
![Docker Scout](https://img.shields.io/badge/Scout-0_Critical_%7C_0_High-green)

## Screenshots / Bildschirmfotos · 7.0.1

Anonymized screenshots of version 7.0.1 / Anonymisierte Screenshots der Version 7.0.1.

[![Network overview](screenshots/7.0.1/overview.webp)](screenshots/7.0.1/overview.webp)

| Network topology | Diagnostics |
| --- | --- |
| [![Connections](screenshots/7.0.1/connections.webp)](screenshots/7.0.1/connections.webp) | [![Diagnostics](screenshots/7.0.1/diagnostics.webp)](screenshots/7.0.1/diagnostics.webp) |

[View all eight screenshots / Alle acht Bildschirmfotos ansehen](screenshots/README.md)

## English

BlackIce NetScope is a self-hosted network discovery,
visualization, monitoring and management platform.

### Features

- Automatic network and device discovery
- Interactive full-workspace network topology
- Compact, customizable dashboard and responsive navigation
- Sortable, filterable and pageable device inventory
- Scan comparison and confirmed inventory reset
- Centralized device inventory
- MAC address and manufacturer identification
- Network and port scanning
- FRITZ!Box integration via TR-064
- Wi-Fi and mesh information
- Optional VPN integration
- Network diagnostics and connection analysis
- Customizable monitoring dashboards
- Multiple site inventories
- HTTPS and two-factor authentication
- Encrypted backups
- English and German interface
- Responsive dark and light themes

### Downloads

[Docker installer (AMD64)](https://github.com/JeromeX/BlackIce-NetScope/releases/download/v7.0.1/BlackIce-NetScope-7.0.1-Docker-amd64.zip) · [SHA256SUMS](https://github.com/JeromeX/BlackIce-NetScope/releases/download/v7.0.1/SHA256SUMS)

Public distribution: Docker only. Free for private, non-commercial use.

### Docker installation

Requires Linux AMD64, Docker Engine, Compose v2,
Bash, Python 3, OpenSSL, curl, iproute2 and flock.

    sha256sum -c SHA256SUMS
    unzip BlackIce-NetScope-7.0.1-Docker-amd64.zip
    sha256sum -c BlackIce-NetScope-7.0.1-amd64.run.sha256
    sudo bash BlackIce-NetScope-7.0.1-amd64.run

Default HTTPS port: 18443.
Internal loopback backend port: 18787.

Optional environment settings:
LAN_IP, HTTPS_PORT, BACKEND_PORT and BLACKICE_DIR.

Apache and MariaDB are included.
MariaDB uses a local Unix socket.

### Docker Hub

    docker pull meerheimatliebe/blackice-netscope:7.0.1-amd64
    docker pull meerheimatliebe/blackice-netscope:7.0.1
    docker pull meerheimatliebe/blackice-netscope:latest

[Official Docker Hub repository](https://hub.docker.com/r/meerheimatliebe/blackice-netscope)

Use the official installer for complete deployment.

### Docker management

Run from the installation directory:

    sudo bash manager.sh status
    sudo bash manager.sh start
    sudo bash manager.sh stop
    sudo bash manager.sh setup
    sudo bash manager.sh vpn
    sudo bash manager.sh vpn-stop

### Security

- Ubuntu 24.04 LTS container base
- Docker Scout: zero critical and high findings in the 7.0.1 AMD64 build
- Verify TLS and router certificate fingerprints
- Minimum password length: 12 characters
- Authenticator application required for initial setup
- Store recovery.key separately from the server
- Encrypted backups exclude private TLS keys
- Router reconnect credentials remain on the protected host
- VPN service operates in an isolated Docker network
- OpenVPN requires /dev/net/tun
- Additional sites are inventory filters, not active remote scans
- Restrict access to trusted networks
- Scan authorized networks only

### Compatibility

Linux AMD64. Fresh installations only.
ARM64 is not included in this release.

---

## Deutsch

BlackIce NetScope ist eine selbst gehostete Plattform
zur Netzwerkerkennung, Visualisierung, Überwachung
und Verwaltung.

### Funktionen

- Automatische Netzwerk- und Geräteerkennung
- Interaktive Netzwerktopologie im gesamten Arbeitsbereich
- Kompaktes, anpassbares Dashboard und responsive Navigation
- Sortierbare, filterbare Geräteübersicht mit Seitenwahl
- Scanvergleich und bestätigtes Zurücksetzen des Inventars
- Zentrale Geräteverwaltung
- MAC-Adressen und Herstellererkennung
- Netzwerk- und Portscans
- FRITZ!Box-Integration über TR-064
- WLAN- und Mesh-Informationen
- Optionale VPN-Integration
- Netzwerkdiagnose und Verbindungsanalyse
- Anpassbare Monitoring-Dashboards
- Inventarisierung mehrerer Standorte
- HTTPS und Zwei-Faktor-Authentifizierung
- Verschlüsselte Datensicherungen
- Deutsche und englische Benutzeroberfläche
- Responsive Oberfläche mit hellem und dunklem Design

### Downloads

[Docker-Installer (AMD64)](https://github.com/JeromeX/BlackIce-NetScope/releases/download/v7.0.1/BlackIce-NetScope-7.0.1-Docker-amd64.zip) · [SHA256SUMS](https://github.com/JeromeX/BlackIce-NetScope/releases/download/v7.0.1/SHA256SUMS)

Öffentliche Distribution ausschließlich als Docker-Paket. Kostenlose, nicht kommerzielle Privatnutzung.

### Docker-Installation

Voraussetzungen: Linux AMD64, Docker Engine,
Compose v2, Bash, Python 3, OpenSSL, curl,
iproute2 und flock.

    sha256sum -c SHA256SUMS
    unzip BlackIce-NetScope-7.0.1-Docker-amd64.zip
    sha256sum -c BlackIce-NetScope-7.0.1-amd64.run.sha256
    sudo bash BlackIce-NetScope-7.0.1-amd64.run

Standard-HTTPS-Port: 18443.
Interner Backend-Port auf Loopback: 18787.

Optionale Umgebungsvariablen:
LAN_IP, HTTPS_PORT, BACKEND_PORT und BLACKICE_DIR.

Apache und MariaDB sind integriert.
MariaDB verwendet einen lokalen Unix-Socket.

### Docker Hub

    docker pull meerheimatliebe/blackice-netscope:7.0.1-amd64
    docker pull meerheimatliebe/blackice-netscope:7.0.1
    docker pull meerheimatliebe/blackice-netscope:latest

[Offizielles DockerHub-Repository](https://hub.docker.com/r/meerheimatliebe/blackice-netscope)

Für die vollständige Einrichtung den Installer verwenden.

### Docker-Verwaltung

Im Installationsverzeichnis ausführen:

    sudo bash manager.sh status
    sudo bash manager.sh start
    sudo bash manager.sh stop
    sudo bash manager.sh setup
    sudo bash manager.sh vpn
    sudo bash manager.sh vpn-stop

### Sicherheit

- Ubuntu 24.04 LTS als Containerbasis
- Docker Scout: keine kritischen oder hohen Befunde beim 7.0.1-AMD64-Build
- TLS- und Router-Zertifikatsfingerabdrücke überprüfen
- Mindestens zwölf Zeichen Passwortlänge
- Authenticator-App für die Ersteinrichtung erforderlich
- recovery.key getrennt vom Server aufbewahren
- Verschlüsselte Backups ohne private TLS-Schlüssel
- Router-Verbindungsdaten verbleiben auf dem geschützten Host
- VPN-Dienst in einem isolierten Docker-Netzwerk
- OpenVPN benötigt /dev/net/tun
- Weitere Standorte sind Inventarfilter, keine aktiven Fernscans
- Zugriff auf vertrauenswürdige Netzwerke beschränken
- Ausschließlich autorisierte Netzwerke scannen

### Kompatibilität

Linux AMD64. Ausschließlich Neuinstallationen.
ARM64 ist in dieser Veröffentlichung nicht enthalten.

---

Copyright © 2026 Malte Speck. All rights reserved.

---

## Project information

[License](LICENSE) · [Security](SECURITY.md) ·
[Changelog](CHANGELOG.md) · [Support](SUPPORT.md) ·
[Third-party notices](THIRD-PARTY-NOTICES.md)

**Closed Source · Proprietary Software**

Copyright © 2026 Malte Speck. All rights reserved.
