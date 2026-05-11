# Getting Started

PurgeQ lets you flag players you don’t want to queue with on FACEIT.

## How it works

- API stores your banlist
- Browser extension overlays FACEIT UI
- Data syncs in real time between users

# Installation

## 1. Clone repository

```bash
git clone https://github.com/Watashi199/PurgeQ.git
cd PurgeQ
```

## 2. Start Backend
```bash
./install.sh
```

This starts:

* FastAPI server
* PostgreSQL
* Redis

## 3. Load extension
* Chrome → chrome://extensions/
* Enable Developer Mode
* Load unpacked → extension/dist