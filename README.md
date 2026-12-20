# Ansible Infrastructure Automation

Dieses Repository enthält die zentrale Ansible-Konfiguration zur Verwaltung und Automatisierung unserer IT-Infrastruktur.

## Projektstruktur

```text
ansible/
├── README.md
├── .gitignore
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       ├── linux.yml
│       └── windows.yml
└── playbooks/
    ├── site.yml
    ├── linux/
    └── windows/
        ├── README.md
        ├── pakete/
        └── tasks/
```

## Zentrales Inventory

Alle verwalteten Systeme werden einmalig in inventory/hosts.yml definiert.

- windows: alle Windows-Systeme
- windows_servers: Windows-Server
- windows_clients: Windows-Clients
- sql_servers: SQL-Server als Untergruppe der Windows-Server
- linux: Linux-Systeme

Verbindungseinstellungen werden zentral über inventory/group_vars/ verwaltet.

## Verbindung und Sicherheit

- Windows: WinRM über HTTPS, TCP 5986, NTLM und aktivierte Zertifikatsprüfung.
- Linux: SSH über TCP 22 mit aktivierter Host-Key-Prüfung.
- Zugangsdaten werden in Semaphore verwaltet.
- Keine Passwörter oder privaten Schlüssel im Git-Repository speichern.

## Semaphore

Die zentrale Ausführung erfolgt über Ansible Semaphore.

Das Projekt IT-Infrastruktur verwendet getrennte Windows- und Linux-Inventare in Semaphore, die auf dieselbe Git-Inventory-Datei verweisen.

Windows- und Linux-Verbindungstests werden wegen der unterschiedlichen Zugangsdaten separat ausgeführt.

## Zusammenarbeit

Änderungen erfolgen grundsätzlich über Feature-Branches und Pull Requests.

1. Feature-Branch von main erstellen.
2. Änderungen durchführen.
3. Syntax und Zielgruppen prüfen.
4. Änderungen committen und pushen.
5. Pull Request nach main erstellen.
6. Änderungen prüfen und zusammenführen.

Direkte Änderungen auf main sollen vermieden werden.

## Prüfungen

```bash
ansible-inventory -i inventory/hosts.yml --graph
ansible-playbook playbooks/windows/server-verbindungstest.yml --syntax-check
ansible-playbook playbooks/windows/server-verbindungstest.yml --list-hosts
```

Weitere Informationen zur Windows-Verwaltung befinden sich in playbooks/windows/README.md.
