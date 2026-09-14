# CMaNGOS TBC Server (Docker Edition)

> Vollständiges Docker-Setup für einen lokalen **CMaNGOS The Burning Crusade 2.4.3 Server** inklusive:
>
> - 🤖 Playerbots
> - 🛒 AH-Bot
> - 🧠 AI Chat Bots via KoboldCPP
> - 🐳 Docker Compose
> - 🗺️ automatischer Map-/VMap-Extraktion
> - 💾 MariaDB Datenbank

---

# Inhaltsverzeichnis

- [Features](#features)
- [Voraussetzungen](#voraussetzungen)
- [Projektstruktur](#projektstruktur)
- [Wichtige Hinweise](#wichtige-hinweise)
- [Docker Image bauen](#docker-image-bauen)
- [WoW Daten extrahieren](#wow-daten-extrahieren)
- [AI Modelle herunterladen](#ai-modelle-herunterladen)
- [Server starten](#server-starten)
- [Account erstellen](#account-erstellen)
- [WoW Client konfigurieren](#wow-client-konfigurieren)
- [AI Chat & Bots](#ai-chat--bots)
- [Nützliche Befehle](#nützliche-befehle)
- [Bekannte Probleme](#bekannte-probleme)
- [Credits](#credits)

---

# Features

## Enthalten

✅ CMaNGOS TBC 2.4.3
✅ Docker Compose Setup
✅ Playerbots
✅ Random Bots
✅ Auction House Bot
✅ KoboldCPP AI Integration
✅ automatische Datenbankinitialisierung
✅ vorbereitete Docker Umgebung
✅ AI Chat Bots mit lokalen LLMs

---

# Voraussetzungen

Benötigt werden:

- Docker
- Docker Compose
- Docker Buildx
- Linux System
- WoW TBC 2.4.3 Client

---

## Docker unter Arch Linux installieren

```
sudo pacman -S docker docker-buildx
sudo usermod -aG docker $USER
newgrp docker
```

---

# Projektstruktur

```
cmangos-tbc-server/
├── ai-models/
├── config/
├── data/
│   ├── dbc/
│   ├── maps/
│   ├── mmaps/
│   └── vmaps/
├── sql-init/
├── wow-client/
├── docker-compose.yml
└── Dockerfile
```

---

# Wichtige Hinweise

## WoW Client MUSS im selben Verzeichnis liegen

Der WoW Client muss als:

```
wow-client/
```

im Root-Verzeichnis des Projekts liegen.

Beispiel:

```
cmangos-tbc-server/
└── wow-client/
```

---

## Der Ordner `Data` MUSS groß geschrieben sein

CMaNGOS erwartet:

```
wow-client/Data
```

NICHT:

```
wow-client/data
```

Falls nötig:

```
mv wow-client/data wow-client/Data
```

---

## `sql-init` MUSS entpackt sein

Der Inhalt von:

```
sql-init/
```

muss aus echten `.sql` Dateien bestehen.

Keine ZIP/RAR/7z Archive im Ordner lassen.

Beispiel:

```
sql-init/
└── 01-init.sql
```

---

## VMaps und Maps immer selbst extrahieren

VMaps von anderen Emulatoren sind NICHT kompatibel.

Nicht von:

- VMaNGOS
- AzerothCore
- TrinityCore
- anderen Quellen übernehmen

Immer selbst extrahieren.

---

# Docker Image bauen

## Standard Build

```
docker build -t cmangos-tbc .
```

---

## Neu bauen ohne Cache

```
docker build --no-cache -t cmangos-tbc .
```

---

# WoW Daten extrahieren

## Extractor starten

```
docker run --rm -it \
    -v $(pwd)/wow-client:/wow \
    cmangos-tbc \
    bash -c "
        cp /opt/mangos/bin/tools/* /wow/ && \
        cd /wow && \
        sed -i 's/\r//' ExtractResources.sh && \
        bash ./ExtractResources.sh
    "
```

---

## Empfohlene Antworten

```
Should all data be extracted?      -> y
High-resolution maps?              -> n
High-resolution vmaps?             -> n
```

---

# Nach der Extraktion

## Rechte korrigieren

Docker schreibt Dateien als root.

```
sudo chown -R $USER:$USER wow-client/
```

---

## Daten verschieben

```
mv wow-client/maps      data/
mv wow-client/dbc       data/
mv wow-client/vmaps     data/
mv wow-client/mmaps     data/
mv wow-client/cameras   data/
mv wow-client/buildings data/
```

---

# AI Modelle herunterladen

Die AI-Modelle werden für KoboldCPP benötigt.

---

## In den Modellordner wechseln

```
cd ai-models
```

---

## Kleines Modell (~1.4 GB)

```
wget https://huggingface.co/mradermacher/Llama-3.2-1B-Instruct-Uncensored-GGUF/resolve/main/Llama-3.2-1B-Instruct-Uncensored.Q8_0.gguf
```

---

## Empfohlenes Modell (~4.9 GB)

Empfohlen bei mindestens 16 GB RAM.

```
wget https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q8_0.gguf
```

---

# Server starten

## Nur Datenbank starten

```
docker compose up db -d
```

---

## Gesamten Server starten

```
docker compose up -d
```

---

# Logs anzeigen

## Worldserver

```
docker compose logs mangosd -f
```

---

## Realmserver

```
docker compose logs realmd -f
```

---

## KoboldCPP

```
docker compose logs koboldcpp -f
```

Wenn erscheint:

```
Please connect to custom endpoint at http://0.0.0.0:5001
```

ist das AI-Modell geladen.

---

# Account erstellen

Mit der Worldserver-Konsole verbinden:

```
docker attach cmangos-mangosd
```

---

## Account anlegen

```
account create MeinAccount MeinPasswort
account set gmlevel MeinAccount 3
```

```
0 -> normaler Spieler Account
3 -> GM Account
```

---

## Konsole verlassen ohne Stoppen

```
CTRL + P
CTRL + Q
```

---

# WoW Client konfigurieren

Datei:

```
Data/enGB/realmlist.wtf
```

(bzw. der entsprechende Sprachordner, z. B. `Data/deDE/realmlist.wtf`)

Inhalt:

```
set realmlist 127.0.0.1
```

---

# Verbindung bei Betrieb über VM oder einem anderen Gerät

Wenn der Server in einer VM, auf einem anderen Rechner oder im Netzwerk läuft, muss die IP-Adresse in der Datenbank angepasst werden.

---

## Realmlist IP anpassen

In die MariaDB verbinden:

```
docker exec -it cmangos-db mariadb -uroot -proot
```

---

## Realmlist aktualisieren

```
USE realmd;
UPDATE realmlist SET address = 'DEINE.SERVER.IP' WHERE id = 1;
```

Beispiel:

```
UPDATE realmlist SET address = '192.168.178.50' WHERE id = 1;
```

---

## Änderungen prüfen

```
SELECT * FROM realmlist;
```

---

## WoW Client anpassen

In der Datei:

```
Data/deDE/realmlist.wtf
```

die IP des Servers eintragen:

```
set realmlist 192.168.178.50
```

---

## Wichtiger Hinweis

Falls der Server in einer VM läuft:

- benötigte Ports freigeben
- Bridged Networking bevorzugen
- Firewall prüfen

Benötigte Ports:

```
3724  -> Realmserver
8085  -> Worldserver
5001  -> KoboldCPP (optional)
```

---

# AI Chat & Bots

## Random Bots

Random Bots laufen automatisch durch die Welt.

---

## Eigene Bots

```
.bot add BOTNAME
.bot remove BOTNAME
```

---

## AI Chat

Damit Bots in der Gruppe mit AI antworten:

```
/p nc +ai chat
```

Danach einfach im Party-Chat mit Bots schreiben.

---

# Nützliche Befehle

## Server stoppen

```
docker compose down
```

---

## Komplett löschen inklusive Datenbank

```
docker compose down -v
docker rmi cmangos-tbc
```

---

## Container neu starten

```
docker compose restart mangosd
docker compose restart koboldcpp
```

---

## Logs anzeigen

```
docker compose logs mangosd -f
docker compose logs realmd -f
docker compose logs koboldcpp -f
```

---

## Docker Speicher bereinigen

```
docker system prune -f
docker builder prune -f
```

---

# Bekannte Probleme

## "Your output directory seems to be polluted"

Lösung:

```
rm -rf wow-client/Buildings
rm -rf wow-client/vmaps
```

Danach erneut extrahieren.

---

## `VMap file missing`

VMAPS von anderen Emulatoren sind inkompatibel.

Immer selbst extrahieren.

---

## Dateien gehören root

Docker erzeugt Dateien als root.

Fix:

```
sudo chown -R $USER:$USER .
```

---

## AI Playerbot is Disabled

Die Datei:

```
aiplayerbot.conf
```

muss nach:

```
/opt/etc/aiplayerbot.conf
```

gemountet werden.

NICHT nach:

```
/opt/mangos/etc/
```

---

## Bots antworten nicht mit AI

Prüfen:

- läuft KoboldCPP?
- ist Port 5001 erreichbar?
- ist `AiPlayerbot.LLMEnabled = 2` gesetzt?
- stimmt der Endpoint?

```
http://koboldcpp:5001/api/v1/generate
```

---

# Credits

- CMaNGOS
- ike3 / celguar Playerbots
- KoboldCPP
- MariaDB
- Arch Linux

---

# Lizenz

Dieses Repository enthält nur Setup- und Docker-Dateien.

CMaNGOS selbst unterliegt der jeweiligen Upstream-Lizenz.
