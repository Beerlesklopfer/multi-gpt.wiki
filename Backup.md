# Backup, Update und Entfernen

Gilt für die Installation über das Debian-Paket. Alle Befehle als root (`sudo`).

## Sichern

```bash
sudo mgpt-ctl backup                      # nach /var/backups/multi-gpt
sudo mgpt-ctl backup --keep 7             # danach nur die 7 neuesten Archive behalten
sudo mgpt-ctl backup --dir /mnt/nas/mgpt  # anderer Zielordner (muss für multi-gpt beschreibbar sein)
sudo mgpt-ctl backup --no-media           # ohne Anhänge und Dokumente (nur Datenbank und .env)
```

Ein Archiv `multigpt-<Rechner>-<Datum-Uhrzeit>.tar` (Rechte 0600) enthält:

| Teil | Inhalt |
|---|---|
| `database.dump` | die ganze Datenbank (`pg_dump -Fc`): Konten, Chats, Dokument-Text und Vektoren, Einstellungen, Buchungen |
| `media/` | `MEDIA_ROOT`: Anhänge, hochgeladene Dokumente, Profilbilder |
| `env` | `/etc/multi-gpt/.env` mit `SECRET_KEY` und `FIELD_ENCRYPTION_KEY` |
| `MANIFEST.json` | Version, Zeitpunkt, Datenbank, Zahl der Mediendateien |

> **Wichtig:** Ohne den `FIELD_ENCRYPTION_KEY` aus der `.env` sind die gespeicherten API-Keys
> der Anbieter nach dem Zurückspielen unlesbar. Das Archiv enthält ihn – deshalb wie ein
> Passwort behandeln und nicht unverschlüsselt auf fremde Rechner legen.

Nicht im Archiv: Dateien aus [Verzeichnisquellen](RAG-Verzeichnisquellen) (die liegen ohnehin
auf dem NAS), die nginx-Konfiguration (erzeugt das Paket neu) und eigene Zertifikate.

### Täglich automatisch

Das Paket bringt einen Timer mit, der ab Werk **aus** ist:

```bash
sudo systemctl enable --now multi-gpt-backup.timer   # täglich gegen 03:15, behält 7 Archive
systemctl list-timers multi-gpt-backup.timer          # nächster Lauf
journalctl -u multi-gpt-backup.service                # Ausgabe der letzten Läufe
```

Anderer Zielordner oder andere Anzahl: `sudo systemctl edit multi-gpt-backup.service` und dort

```ini
[Service]
Environment=MULTI_GPT_BACKUP_ARGS="--keep 14 --dir /mnt/nas/mgpt"
```

## Zurückspielen

Auf demselben oder einem neuen Rechner mit Debian 13. Die installierte Version muss gleich oder
neuer sein als die im Archiv (`MANIFEST.json`); neuere Versionen migrieren beim Start nach.

```bash
# 1. Paket installieren (legt Nutzer, Datenbank und nginx an), Dienste anhalten
sudo apt install multi-gpt
sudo systemctl stop multi-gpt multi-gpt-worker multi-gpt-runner

# 2. Archiv auspacken
mkdir -p /tmp/restore && sudo tar -xf multigpt-<…>.tar -C /tmp/restore

# 3. Konfiguration zurück (Hostname und Zertifikat ggf. danach mit dpkg-reconfigure)
sudo install -o root -g multi-gpt -m 0640 /tmp/restore/env /etc/multi-gpt/.env

# 4. Datenbank ersetzen
sudo -u postgres dropdb multi-gpt
sudo -u postgres createdb -O multi-gpt multi-gpt
sudo -u postgres psql -d multi-gpt -c 'CREATE EXTENSION IF NOT EXISTS vector'
sudo -u multi-gpt pg_restore --no-owner -d multi-gpt /tmp/restore/database.dump

# 5. Medien zurück (Gruppe multi-gpt-media, damit nginx ausliefern kann)
sudo rsync -a /tmp/restore/media/ /var/lib/multi-gpt/media/
sudo chown -R multi-gpt:multi-gpt-media /var/lib/multi-gpt/media

# 6. Migrieren und starten
sudo mgpt-ctl migrate
sudo systemctl start multi-gpt multi-gpt-worker multi-gpt-runner
sudo rm -rf /tmp/restore
```

Danach anmelden und kurz prüfen: Chats, ein Anhang, „Mein Verbrauch“, im Admin ein Anbieter
(„Online-Status prüfen“ zeigt, ob der API-Key lesbar ist).

## Update

```bash
sudo mgpt-ctl backup          # vorher sichern
sudo apt update && sudo apt upgrade
```

Das Paket migriert die Datenbank beim Update selbst und startet die Dienste neu. Was eine Version
zusätzlich verlangt, steht in `/usr/share/doc/multi-gpt/NEWS.Debian.gz`
(`zless /usr/share/doc/multi-gpt/NEWS.Debian.gz`) und in den Release-Notes auf GitHub.

## Entfernen

```bash
sudo apt remove multi-gpt     # Programm weg; Daten, Datenbank und /etc/multi-gpt bleiben
sudo apt purge multi-gpt      # zusätzlich Konfiguration und nginx-Site
```

`purge` löscht **nicht** die Datenbank, `/var/lib/multi-gpt` und `/var/backups/multi-gpt`.

> **Achtung:** `purge` löscht aber `/etc/multi-gpt/.env` und damit den `FIELD_ENCRYPTION_KEY`.
> Die Datenbank bleibt, die darin verschlüsselten API-Keys wären nach einer Neuinstallation
> unlesbar. Vor `purge` deshalb `sudo mgpt-ctl backup` (oder die `.env` von Hand sichern).

Wer wirklich alles entfernen will:

```bash
sudo -u postgres dropdb multi-gpt && sudo -u postgres dropuser multi-gpt
sudo rm -rf /var/lib/multi-gpt /var/backups/multi-gpt
```
