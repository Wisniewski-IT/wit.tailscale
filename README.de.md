# wit.tailscale

Ansible-Rolle zur Installation und Konfiguration von Tailscale VPN auf Ubuntu/Debian-Systemen. Tailscale erstellt ein sicheres Netzwerk zwischen Ihren Geräten mit WireGuard.

## Funktionen
- **Automatisierte Installation** von Tailscale aus dem offiziellen Repository
- **Authentifizierungsunterstützung** über Auth-Keys oder manuelle Anmeldung
- **DNS-Konfiguration** mit MagicDNS-Unterstützung
- **Route-Advertising** für Subnetz-Routing
- **Idempotent** - sicher mehrfach ausführbar
- **Ubuntu/Debian** Unterstützung

## Anforderungen
- Ansible >= 2.15
- Ubuntu 20.04+ oder Debian 11+
- Tailscale-Konto (kostenlose Version verfügbar)

## Rollenvariablen

Verfügbare Variablen mit ihren Standardwerten (siehe `defaults/main.yml`):

```yaml
# Installationssteuerung
tailscale_install: "no"  # no|once|update|force|remove

# Paketstatus
tailscale_state: "present"  # present|latest|absent

# Authentifizierung
tailscale_auth_key: ""  # Optional: Tailscale Auth-Key für automatisiertes Setup

# Tailscale up Argumente
tailscale_up_args: ""  # Zusätzliche Argumente für 'tailscale up'

# Routen-Konfiguration
tailscale_accept_routes: false  # Routen von anderen Knoten akzeptieren
tailscale_advertise_routes: ""  # Routen bewerben (z.B., "192.168.1.0/24")

# Debug-Modus
tailscale_debug: false
```

## Abhängigkeiten

Keine.

## Beispiel-Playbook

### Basis-Installation

```yaml
---
- hosts: servers
  become: yes
  roles:
    - wit.tailscale
  vars:
    tailscale_install: "update"
```

### Installation mit Auth-Key

```yaml
---
- hosts: servers
  become: yes
  roles:
    - wit.tailscale
  vars:
    tailscale_install: "update"
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_up_args: "--accept-dns=false"
```

### Installation mit Subnetz-Routing

```yaml
---
- hosts: gateway
  become: yes
  roles:
    - wit.tailscale
  vars:
    tailscale_install: "update"
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_advertise_routes: "192.168.1.0/24,192.168.2.0/24"
```

### Vollständiges Beispiel mit DNS-Server

```yaml
---
- hosts: dns_server
  become: yes
  roles:
    - wit.unbound
    - wit.tailscale
  vars:
    # Unbound-Konfiguration
    unbound_access_control:
      - "127.0.0.0/8 allow"
      - "192.168.0.0/16 allow"
      - "100.64.0.0/10 allow"  # Tailscale-Netzwerk
    
    # Tailscale-Konfiguration
    tailscale_install: "update"
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_up_args: "--accept-dns=false"
```

## Verwendung

### 1. Auth-Key generieren (Optional aber empfohlen)

Für automatisiertes Setup:

1. Gehen Sie zu https://login.tailscale.com/admin/settings/keys
2. Generieren Sie einen neuen Auth-Key
3. Speichern Sie ihn in Ihrem Ansible-Vault:

```bash
ansible-vault edit host_vars/your_host/vault.yml
```

Hinzufügen:
```yaml
vault_tailscale_auth_key: "tskey-auth-xxxxx"
```

### 2. Host-Variablen konfigurieren

In `host_vars/your_host/vars.yml`:

```yaml
tailscale_install: "update"
tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
tailscale_up_args: "--accept-dns=false"
```

### 3. Playbook ausführen

```bash
ansible-playbook your_playbook.yml
```

### 4. Manuelle Authentifizierung (ohne Auth-Key)

Wenn Sie keinen Auth-Key angegeben haben, verbinden Sie sich per SSH mit dem Server und führen Sie aus:

```bash
sudo tailscale up
```

Öffnen Sie dann die bereitgestellte URL zur Authentifizierung.

## Konfigurationsoptionen

### tailscale_up_args

Häufige Argumente für `tailscale up`:

- `--accept-dns=false` - Tailscale-DNS nicht verwenden
- `--accept-routes` - Subnetz-Routen von anderen Knoten akzeptieren
- `--advertise-exit-node` - Als Exit-Node bewerben
- `--ssh` - Tailscale SSH aktivieren
- `--hostname=myhost` - Benutzerdefinierten Hostnamen setzen

Beispiel:
```yaml
tailscale_up_args: "--accept-dns=false --ssh --hostname=myserver"
```

### Subnetz-Routing

Um Routen zu Ihrem lokalen Netzwerk zu bewerben:

```yaml
tailscale_advertise_routes: "192.168.1.0/24"
```

Mehrere Routen:
```yaml
tailscale_advertise_routes: "192.168.1.0/24,10.0.0.0/8"
```

**Wichtig**: IP-Forwarding aktivieren und Routen in der Tailscale-Admin-Konsole genehmigen.

## Integrationsbeispiele

### Mit Unbound DNS

```yaml
# Tailscale-Netzwerk erlauben, Unbound abzufragen
unbound_access_control:
  - "100.64.0.0/10 allow"

# Tailscale konfigurieren
tailscale_install: "update"
tailscale_up_args: "--accept-dns=false"
```

Fügen Sie dann in der Tailscale-Admin-Konsole die Tailscale-IP Ihres Servers als Nameserver hinzu.

### Mit Docker-Diensten

Greifen Sie auf Docker-Dienste über Tailscale zu, indem Sie den Tailscale-Hostnamen oder die IP des Servers verwenden.

### Exit-Node

Um einen Server als Exit-Node zu verwenden:

```yaml
tailscale_up_args: "--advertise-exit-node"
```

In der Tailscale-Admin-Konsole aktivieren, dann auf Clients:
```bash
tailscale up --exit-node=your-server
```

## Überprüfung

Nach der Installation überprüfen Sie, ob Tailscale läuft:

```bash
# Status prüfen
tailscale status

# Tailscale-IP abrufen
tailscale ip -4

# Konnektivität testen
ping other-tailscale-device
```

## Fehlerbehebung

### Authentifizierung fehlgeschlagen

- Überprüfen Sie, ob der Auth-Key korrekt und nicht abgelaufen ist
- Prüfen Sie, ob der Auth-Key die entsprechenden Berechtigungen hat
- Versuchen Sie manuelle Authentifizierung: `sudo tailscale up`

### Routen funktionieren nicht

- IP-Forwarding aktivieren: `sysctl -w net.ipv4.ip_forward=1`
- Routen in der Tailscale-Admin-Konsole genehmigen
- Firewall-Regeln überprüfen

### DNS löst nicht auf

- Überprüfen Sie, ob MagicDNS in Tailscale Admin aktiviert ist
- Nameserver-Konfiguration prüfen
- Testen mit: `nslookup hostname.tail<ID>.ts.net`

## Sicherheitsüberlegungen

- **Auth-Keys**: In Ansible-Vault speichern, niemals in Git committen
- **Wiederverwendbare Keys**: Ablaufdaten festlegen
- **Subnetz-Routing**: Nur notwendige Netzwerke bewerben
- **Zugriffskontrolle**: Tailscale ACLs verwenden, um Zugriff einzuschränken

## Lizenz

MIT

## Autor

Manfred Wisniewski - WIT Solutions

## Links

- [Tailscale-Dokumentation](https://tailscale.com/kb/)
- [Tailscale GitHub](https://github.com/tailscale/tailscale)
- [WIT Solutions](https://github.com/ManfredWisniewski)
