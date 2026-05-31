# Ansible Network Hardening

Automatisierte Sicherheitshärtung von Netzwerkgeräten und Linux-Servern
nach CIS-Benchmark-Richtlinien (Center for Internet Security, Level 1).

Die Playbooks verbinden sich per SSH mit den Zielgeräten und wenden
konfigurierte Sicherheitsmaßnahmen idempotent an – mehrfache Ausführung
führt immer zum selben Ergebnis, ohne Konfigurationen zu doppeln.

---

## Unterstützte Plattformen

| Plattform | Ansible-Kollektion | Härtungsmaßnahmen |
|---|---|---|
| **Cisco IOS** | `cisco.ios` | SSH v2, ACL, AAA, Logging, SNMP v3, Banner |
| **Linux (Debian/Ubuntu/RHEL)** | `ansible.builtin` | SSH-Härtung, UFW, sysctl, fail2ban |

---

## Voraussetzungen

- Python 3.8+
- Ansible 2.12+
- SSH-Zugang zu den Zielgeräten
- Für Cisco IOS: `enable`-Passwort oder `privilege 15`-Konto

```bash
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yaml
```

---

## Installation

```bash
git clone https://github.com/yasinkilicma/ansible-network-hardening.git
cd ansible-network-hardening
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yaml
```

---

## Konfiguration

### 1. Inventar anlegen

```bash
cp inventory/hosts.example.yaml inventory/hosts.yaml
# hosts.yaml anpassen: IP-Adressen und Gruppen eintragen
```

### 2. Variablen anpassen

```bash
# Gemeinsame Einstellungen
nano inventory/group_vars/all.yaml

# Cisco-spezifische Einstellungen
nano inventory/group_vars/cisco_ios.yaml

# Linux-spezifische Einstellungen
nano inventory/group_vars/linux.yaml
```

### 3. Verbindung testen

```bash
# Erreichbarkeit aller Hosts prüfen
ansible all -m ping -i inventory/hosts.yaml

# Nur Cisco-Geräte testen
ansible cisco_ios -m ping -i inventory/hosts.yaml
```

---

## Verwendung

```bash
# Alle Geräte härten (Cisco + Linux)
ansible-playbook playbooks/site.yaml -i inventory/hosts.yaml

# Nur Cisco IOS Geräte härten
ansible-playbook playbooks/cisco_hardening.yaml -i inventory/hosts.yaml

# Nur Linux-Server härten
ansible-playbook playbooks/linux_hardening.yaml -i inventory/hosts.yaml

# Vorschau – keine Änderungen vornehmen (Dry-Run)
ansible-playbook playbooks/site.yaml -i inventory/hosts.yaml --check

# Nur bestimmte Tags ausführen
ansible-playbook playbooks/cisco_hardening.yaml -i inventory/hosts.yaml --tags ssh
ansible-playbook playbooks/cisco_hardening.yaml -i inventory/hosts.yaml --tags "logging,snmp"
```

---

## Implementierte CIS-Kontrollen

### Cisco IOS (CIS Benchmark v4.1)

| Tag | CIS-ID | Maßnahme |
|---|---|---|
| `ssh` | CIS 1.1 | SSH Version 2 erzwingen, Telnet deaktivieren |
| `ssh` | CIS 1.2 | SSH-Timeout und maximale Anmeldeversuche |
| `ssh` | CIS 1.3 | Exec-Timeout auf VTY-Lines setzen |
| `aaa` | CIS 2.1 | AAA new-model aktivieren |
| `aaa` | CIS 2.2 | Login-Authentifizierung über AAA |
| `banner` | CIS 3.1 | Login-Banner mit Warnhinweis setzen |
| `passwords` | CIS 4.1 | Service password-encryption aktivieren |
| `passwords` | CIS 4.2 | Enable Secret statt Enable Password |
| `services` | CIS 5.1 | Unsichere Dienste deaktivieren (Finger, HTTP, CDP) |
| `services` | CIS 5.2 | IP Source Routing deaktivieren |
| `services` | CIS 5.3 | Proxy ARP auf Interfaces deaktivieren |
| `logging` | CIS 6.1 | Syslog-Server konfigurieren |
| `logging` | CIS 6.2 | Logging Buffered aktivieren |
| `logging` | CIS 6.3 | Timestamps in Logs aktivieren |
| `ntp` | CIS 7.1 | NTP mit Authentifizierung konfigurieren |
| `snmp` | CIS 8.1 | SNMPv1/v2c deaktivieren |
| `snmp` | CIS 8.2 | SNMPv3 mit AuthPriv konfigurieren |

### Linux (CIS Benchmark v2.0)

| Tag | CIS-ID | Maßnahme |
|---|---|---|
| `ssh` | CIS 5.2.1 | SSH-Protokollversion 2 erzwingen |
| `ssh` | CIS 5.2.4 | Root-Login per SSH deaktivieren |
| `ssh` | CIS 5.2.6 | X11-Forwarding deaktivieren |
| `ssh` | CIS 5.2.10 | MaxAuthTries auf 4 setzen |
| `ssh` | CIS 5.2.14 | Leere Passwörter verbieten |
| `ssh` | CIS 5.2.15 | PermitUserEnvironment deaktivieren |
| `ssh` | CIS 5.2.16 | Schwache Cipher deaktivieren |
| `firewall` | CIS 3.5.1 | UFW installieren und aktivieren |
| `firewall` | CIS 3.5.2 | Standard-Policy: DENY incoming |
| `sysctl` | CIS 3.1.1 | IP-Forwarding deaktivieren |
| `sysctl` | CIS 3.2.2 | ICMP-Redirects ignorieren |
| `sysctl` | CIS 3.3.1 | IPv6 deaktivieren (falls ungenutzt) |
| `banner` | CIS 1.7.1 | /etc/issue und /etc/issue.net setzen |
| `updates` | CIS 1.9 | Automatische Sicherheitsupdates aktivieren |

---

## Projektstruktur

```
ansible-network-hardening/
├── ansible.cfg                          # Ansible-Konfiguration
├── requirements.txt                     # Python-Pakete
├── requirements.yaml                    # Ansible-Kollektionen
├── inventory/
│   ├── hosts.example.yaml              # Beispiel-Inventar
│   └── group_vars/
│       ├── all.yaml                    # Gemeinsame Variablen
│       ├── cisco_ios.yaml              # Cisco-Variablen
│       └── linux.yaml                  # Linux-Variablen
├── playbooks/
│   ├── site.yaml                       # Haupt-Playbook
│   ├── cisco_hardening.yaml            # Cisco IOS Härtung
│   └── linux_hardening.yaml            # Linux Härtung
└── roles/
    ├── cisco_ios_hardening/
    │   ├── tasks/
    │   │   ├── main.yaml
    │   │   ├── ssh_haertung.yaml
    │   │   ├── dienste_deaktivieren.yaml
    │   │   ├── aaa_konfiguration.yaml
    │   │   ├── logging_konfiguration.yaml
    │   │   └── snmp_haertung.yaml
    │   ├── defaults/main.yaml
    │   └── templates/
    │       └── login_banner.j2
    └── linux_hardening/
        ├── tasks/
        │   ├── main.yaml
        │   ├── ssh_haertung.yaml
        │   ├── firewall_konfiguration.yaml
        │   └── sysctl_haertung.yaml
        ├── defaults/main.yaml
        └── templates/
            ├── sshd_config.j2
            └── issue_banner.j2
```

---

## Sicherheitshinweis

> Diese Playbooks nehmen **sicherheitsrelevante Änderungen** an
> Produktionssystemen vor. Immer zuerst in einer Testumgebung ausführen
> und mit `--check` (Dry-Run) validieren, bevor live angewendet wird.

---

## Zertifizierungsbezug

- **CompTIA Network+** – Netzwerkkonfiguration und -verwaltung
- **CompTIA Security+** – Systemhärtung, AAA, Zugriffskontrolle
- **CompTIA CySA+** – CIS-Benchmark-Implementierung, Compliance
