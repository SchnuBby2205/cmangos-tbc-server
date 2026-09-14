# CMaNGOS TBC Server (Docker Edition)

> Complete Docker setup for a local **CMaNGOS The Burning Crusade 2.4.3 Server** including:
>
> - 🤖 Playerbots
> - 🛒 AH-Bot
> - 🧠 AI Chat Bots via KoboldCPP
> - 🐳 Docker Compose
> - 🗺️ automatic Map/VMap extraction
> - 💾 MariaDB database

---

# Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [Important Notes](#important-notes)
- [Build Docker Image](#build-docker-image)
- [Extract WoW Data](#extract-wow-data)
- [Download AI Models](#download-ai-models)
- [Start Server](#start-server)
- [Create Account](#create-account)
- [Configure WoW Client](#configure-wow-client)
- [AI Chat & Bots](#ai-chat--bots)
- [Useful Commands](#useful-commands)
- [Known Issues](#known-issues)
- [Credits](#credits)

---

# Features

## Included

✅ CMaNGOS TBC 2.4.3
✅ Docker Compose Setup
✅ Playerbots
✅ Random Bots
✅ Auction House Bot
✅ KoboldCPP AI Integration
✅ automatic database initialization
✅ preconfigured Docker environment
✅ AI chat bots with local LLMs

---

# Requirements

Required:

- Docker
- Docker Compose
- Docker Buildx
- Linux System
- WoW TBC 2.4.3 Client

---

## Install Docker on Arch Linux

```
sudo pacman -S docker docker-buildx
sudo usermod -aG docker $USER
newgrp docker
```

---

# Project Structure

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

# Important Notes

## WoW Client MUST be in the same directory

The WoW client must exist as:

```
wow-client/
```

inside the project's root directory.

Example:

```
cmangos-tbc-server/
└── wow-client/
```

---

## The `Data` folder MUST use uppercase letters

CMaNGOS expects:

```
wow-client/Data
```

NOT:

```
wow-client/data
```

If necessary:

```
mv wow-client/data wow-client/Data
```

---

## `sql-init` MUST be extracted

The content of:

```
sql-init/
```

must contain real `.sql` files.

Do not leave ZIP/RAR/7z archives inside the folder.

Example:

```
sql-init/
└── 01-init.sql
```

---

## Always extract VMaps and Maps yourself

VMaps from other emulators are NOT compatible.

Do not copy from:

- VMaNGOS
- AzerothCore
- TrinityCore
- other sources

Always extract them yourself.

---

# Build Docker Image

## Standard Build

```
docker build -t cmangos-tbc .
```

---

## Rebuild without cache

```
docker build --no-cache -t cmangos-tbc .
```

---

# Extract WoW Data

## Start extractor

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

## Recommended Answers

```
Should all data be extracted?      -> y
High-resolution maps?              -> n
High-resolution vmaps?             -> n
```

---

# After Extraction

## Fix Permissions

Docker writes files as root.

```
sudo chown -R $USER:$USER wow-client/
```

---

## Move Data

```
mv wow-client/maps      data/
mv wow-client/dbc       data/
mv wow-client/vmaps     data/
mv wow-client/mmaps     data/
mv wow-client/cameras   data/
mv wow-client/buildings data/
```

---

# Download AI Models

The AI models are required for KoboldCPP.

---

## Switch to the model directory

```
cd ai-models
```

---

## Small model (~1.4 GB)

```
wget https://huggingface.co/mradermacher/Llama-3.2-1B-Instruct-Uncensored-GGUF/resolve/main/Llama-3.2-1B-Instruct-Uncensored.Q8_0.gguf
```

---

## Recommended model (~4.9 GB)

Recommended for systems with at least 16 GB RAM.

```
wget https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q8_0.gguf
```

---

# Start Server

## Start database only

```
docker compose up db -d
```

---

## Start the whole server

```
docker compose up -d
```

---

# Show Logs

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

If the following appears:

```
Please connect to custom endpoint at http://0.0.0.0:5001
```

the AI model has been loaded.

---

# Create Account

Connect to the worldserver console:

```
docker attach cmangos-mangosd
```

---

## Create account

```
account create MyAccount MyPassword
account set gmlevel MyAccount 3
```

```
0 -> normal player account
3 -> GM account
```

---

## Leave console without stopping

```
CTRL + P
CTRL + Q
```

---

# Configure WoW Client

File:

```
Data/enGB/realmlist.wtf
```

(or the matching locale folder, e.g. `Data/deDE/realmlist.wtf`)

Content:

```
set realmlist 127.0.0.1
```

---

# Connecting from a VM or another device

If the server runs inside a VM, on another machine, or over the network, the IP address in the database must be updated.

---

## Update realmlist IP

Connect to MariaDB:

```
docker exec -it cmangos-db mariadb -uroot -proot
```

---

## Update realmlist

```
USE realmd;
UPDATE realmlist SET address = 'YOUR.SERVER.IP' WHERE id = 1;
```

Example:

```
UPDATE realmlist SET address = '192.168.178.50' WHERE id = 1;
```

---

## Verify changes

```
SELECT * FROM realmlist;
```

---

## Adjust WoW Client

In the file:

```
Data/deDE/realmlist.wtf
```

set the server's IP address:

```
set realmlist 192.168.178.50
```

---

## Important note

If the server runs inside a VM:

- open the required ports
- prefer bridged networking
- check the firewall

Required ports:

```
3724  -> Realmserver
8085  -> Worldserver
5001  -> KoboldCPP (optional)
```

---

# AI Chat & Bots

## Random Bots

Random Bots roam the world automatically.

---

## Custom Bots

```
.bot add BOTNAME
.bot remove BOTNAME
```

---

## AI Chat

To make bots reply with AI in a group:

```
/p nc +ai chat
```

Then just chat with the bots in the party chat.

---

# Useful Commands

## Stop server

```
docker compose down
```

---

## Delete completely including database

```
docker compose down -v
docker rmi cmangos-tbc
```

---

## Restart container

```
docker compose restart mangosd
docker compose restart koboldcpp
```

---

## Show logs

```
docker compose logs mangosd -f
docker compose logs realmd -f
docker compose logs koboldcpp -f
```

---

## Clean up Docker storage

```
docker system prune -f
docker builder prune -f
```

---

# Known Issues

## "Your output directory seems to be polluted"

Solution:

```
rm -rf wow-client/Buildings
rm -rf wow-client/vmaps
```

Then extract again.

---

## `VMap file missing`

VMAPs from other emulators are incompatible.

Always extract them yourself.

---

## Files owned by root

Docker creates files as root.

Fix:

```
sudo chown -R $USER:$USER .
```

---

## AI Playerbot is Disabled

The file:

```
aiplayerbot.conf
```

must be mounted to:

```
/opt/etc/aiplayerbot.conf
```

NOT to:

```
/opt/mangos/etc/
```

---

## Bots don't reply with AI

Check:

- is KoboldCPP running?
- is port 5001 reachable?
- is `AiPlayerbot.LLMEnabled = 2` set?
- is the endpoint correct?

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

# License

This repository only contains setup and Docker files.

CMaNGOS itself is subject to its respective upstream license.
