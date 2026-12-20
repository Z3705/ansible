# Windows Management

Zentrale Verwaltung von Windows-Servern und Windows-Clients über Ansible Semaphore.

## Software-Zielgruppen

| Software / Funktion | Server | Clients |
|---|---|---|
| 7-Zip | Ja | Ja |
| Google Chrome | Ja | Ja |
| Notepad++ | Ja | Ja |
| Sophos Endpoint | Ja | Nein |
| Adobe Reader | Nein | Ja |
| AnyDesk | Nein | Ja |
| Microsoft 365 | Nein | Ja |
| Microsoft Teams | Nein | Ja |
| TeamViewer | Nein | Ja |
| Softwareinventar | Ja | Ja |
| Verbindungstest | Ja | Ja |

Sophos Endpoint wird auf Windows-Clients über Gruppenrichtlinien verwaltet.

## Playbook-Struktur

Software für Server und Clients besitzt getrennte ausführbare Playbooks mit fest definierten Zielgruppen.

Beispiel 7-Zip:

```text
7zip-server-installieren.yml
7zip-server-deinstallieren.yml
7zip-client-installieren.yml
7zip-client-deinstallieren.yml
tasks/7zip-installieren.yml
tasks/7zip-deinstallieren.yml
tasks/7zip-deinstallation-sicherheit.yml
pakete/7zip.yml
```

Die gemeinsame Softwarelogik befindet sich unter tasks/. Paketdefinitionen werden unter pakete/ gepflegt.

Task-Dateien sind keine eigenständig ausführbaren Playbooks.

## Zielgruppensicherheit

- Server-Playbooks verwenden hosts: windows_servers.
- Client-Playbooks verwenden hosts: windows_clients.
- Ein Limit kann die fest definierte Zielgruppe weiter einschränken, aber nicht erweitern.
- Die Zielgruppe wird nicht über eine überschreibbare Extra-Variable ausgewählt.
- Deinstallationen von 7-Zip, Chrome und Notepad++ erfordern eine explizite Einzelgeräteauswahl und eine Bestätigung mit JA.
- Beliebige zusätzliche Ansible-Argumente dürfen in produktiven Templates nicht freigegeben werden.

## Verbindungstests

- server-verbindungstest.yml: Windows-Server
- client-verbindungstest.yml: Windows-Clients
- test.yml: alle Windows-Systeme

## Softwareinventar

- softwareinventar-server.yml: Windows-Server
- softwareinventar-client.yml: Windows-Clients

Die Berichte werden derzeit als HTML-Dateien unter /var/lib/semaphore/reports/ gespeichert und bei erneuter Ausführung überschrieben.

## Geplante Erweiterungen

- Datierte CSV-Softwareberichte
- Automatisierte Software-Sollzustandsprüfung
- Validierter Check Mode vor produktiver Automatisierung
- Kerberos-Authentifizierung

## Prüfungen vor einem Pull Request

```bash
ansible-playbook playbooks/windows/7zip-server-installieren.yml --syntax-check
ansible-playbook playbooks/windows/7zip-server-installieren.yml --list-hosts
ansible-playbook playbooks/windows/7zip-server-deinstallieren.yml --list-tasks
```
