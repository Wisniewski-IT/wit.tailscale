# wit.tailscale

Ansible role to install and configure Tailscale VPN on Ubuntu/Debian systems. Tailscale creates a secure network between your devices using WireGuard.

## Features
- **Automated installation** of Tailscale from official repository
- **Authentication support** via auth keys or manual login
- **DNS configuration** with MagicDNS support
- **Route advertising** for subnet routing
- **Idempotent** - safe to run multiple times
- **Ubuntu/Debian** support

## Requirements
- Ansible >= 2.15
- Ubuntu 20.04+ or Debian 11+
- Tailscale account (free tier available)

## Role Variables

Available variables with their default values (see `defaults/main.yml`):

```yaml
# Installation control
tailscale_install: "no"  # no|once|update|force|remove

# Package state
tailscale_state: "present"  # present|latest|absent

# Authentication
tailscale_auth_key: ""  # Optional: Tailscale auth key for automated setup

# Tailscale up arguments
tailscale_up_args: ""  # Additional arguments for 'tailscale up'

# Route configuration
tailscale_accept_routes: false  # Accept routes advertised by other nodes
tailscale_advertise_routes: ""  # Advertise routes (e.g., "192.168.1.0/24")

# Debug mode
tailscale_debug: false
```

## Dependencies

None.

## Example Playbook

### Basic Installation

```yaml
---
- hosts: servers
  become: yes
  roles:
    - wit.tailscale
  vars:
    tailscale_install: "update"
```

### Installation with Auth Key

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

### Installation with Subnet Routing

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

### Complete Example with DNS Server

```yaml
---
- hosts: dns_server
  become: yes
  roles:
    - wit.unbound
    - wit.tailscale
  vars:
    # Unbound configuration
    unbound_access_control:
      - "127.0.0.0/8 allow"
      - "192.168.0.0/16 allow"
      - "100.64.0.0/10 allow"  # Tailscale network
    
    # Tailscale configuration
    tailscale_install: "update"
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_up_args: "--accept-dns=false"
```

## Usage

### 1. Generate Auth Key (Optional but Recommended)

For automated setup:

1. Go to https://login.tailscale.com/admin/settings/keys
2. Generate a new auth key
3. Store it in your Ansible vault:

```bash
ansible-vault edit host_vars/your_host/vault.yml
```

Add:
```yaml
vault_tailscale_auth_key: "tskey-auth-xxxxx"
```

### 2. Configure Host Variables

In `host_vars/your_host/vars.yml`:

```yaml
tailscale_install: "update"
tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
tailscale_up_args: "--accept-dns=false"
```

### 3. Run the Playbook

```bash
ansible-playbook your_playbook.yml
```

### 4. Manual Authentication (if no auth key)

If you didn't provide an auth key, SSH to the server and run:

```bash
sudo tailscale up
```

Then open the provided URL to authenticate.

## Configuration Options

### tailscale_up_args

Common arguments for `tailscale up`:

- `--accept-dns=false` - Don't use Tailscale's DNS
- `--accept-routes` - Accept subnet routes from other nodes
- `--advertise-exit-node` - Advertise as exit node
- `--ssh` - Enable Tailscale SSH
- `--hostname=myhost` - Set custom hostname

Example:
```yaml
tailscale_up_args: "--accept-dns=false --ssh --hostname=myserver"
```

### Subnet Routing

To advertise routes to your local network:

```yaml
tailscale_advertise_routes: "192.168.1.0/24"
```

Multiple routes:
```yaml
tailscale_advertise_routes: "192.168.1.0/24,10.0.0.0/8"
```

**Important**: Enable IP forwarding and approve routes in Tailscale admin console.

## Integration Examples

### With Unbound DNS

```yaml
# Allow Tailscale network to query Unbound
unbound_access_control:
  - "100.64.0.0/10 allow"

# Configure Tailscale
tailscale_install: "update"
tailscale_up_args: "--accept-dns=false"
```

Then in Tailscale admin console, add your server's Tailscale IP as nameserver.

### With Docker Services

Access Docker services via Tailscale by using the server's Tailscale hostname or IP.

### Exit Node

To use a server as exit node:

```yaml
tailscale_up_args: "--advertise-exit-node"
```

Enable in Tailscale admin console, then on clients:
```bash
tailscale up --exit-node=your-server
```

## Verification

After installation, verify Tailscale is running:

```bash
# Check status
tailscale status

# Get Tailscale IP
tailscale ip -4

# Test connectivity
ping other-tailscale-device
```

## Troubleshooting

### Authentication Failed

- Verify auth key is correct and not expired
- Check auth key has appropriate permissions
- Try manual authentication: `sudo tailscale up`

### Routes Not Working

- Enable IP forwarding: `sysctl -w net.ipv4.ip_forward=1`
- Approve routes in Tailscale admin console
- Check firewall rules

### DNS Not Resolving

- Verify MagicDNS is enabled in Tailscale admin
- Check nameserver configuration
- Test with: `nslookup hostname.tail<ID>.ts.net`

## Security Considerations

- **Auth keys**: Store in Ansible vault, never commit to git
- **Reusable keys**: Set expiration dates
- **Subnet routing**: Only advertise necessary networks
- **Access control**: Use Tailscale ACLs to restrict access

## License

MIT

## Author

Manfred Wisniewski - WIT Solutions

## Links

- [Tailscale Documentation](https://tailscale.com/kb/)
- [Tailscale GitHub](https://github.com/tailscale/tailscale)
- [WIT Solutions](https://github.com/ManfredWisniewski)
