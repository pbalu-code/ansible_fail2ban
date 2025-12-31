Ansible Fail2Ban Role
=====================

A comprehensive Ansible role for installing and configuring Fail2Ban to protect your servers from brute-force attacks. This role automatically detects and configures jails for installed services including Apache2, Nginx, SSH, Postfix, and Courier.

## Features

- **Automatic service detection**: Detects installed Apache2, Nginx, SSH, Postfix, and Courier services
- **Configurable jails**: Set ban times, max retry counts, and find times per jail
- **UFW integration**: Installs and configures UFW firewall alongside Fail2Ban
- **Log path overrides**: Automatically configures correct log paths for Apache2
- **Persistent bans**: Database-backed ban tracking with incremental ban time increases
- **Multi-platform support**: Works on Debian and Ubuntu systems

## Requirements

- Ansible 2.9+
- Ubuntu or Debian Linux system
- Root or sudo access

## Role Variables

### Global Configuration Variables

These variables control the overall behavior of Fail2Ban and apply to all jails unless overridden at the jail level.

| Variable | Default | Description |
|----------|---------|-------------|
| `FAIL2BAN_IGNOREIP` | `127.0.0.1/8 ::1` | List of IP addresses/CIDR ranges to whitelist (never ban). Separate multiple entries with spaces. |
| `FAIL2BAN_BANTIME` | `15m` | Duration for which an IP is banned. Accepts time units: `s` (seconds), `m` (minutes), `h` (hours), `d` (days). Examples: `600`, `10m`, `3h`, `1d` |
| `FAIL2BAN_FINDTIME` | `15m` | Time window within which failures are counted before banning. Same time unit format as bantime. |
| `FAIL2BAN_MAXRETRY` | `5` | Number of failures allowed within findtime before an IP is banned. |
| `FAIL2BAN_BANACTION` | `ufw` | Action to take when banning an IP. Common values: `ufw`, `iptables-multiport`, `iptables-tcp`, `iptables-udp`. |

### SSH Jail Variables

Specific configuration for SSH protection (when SSH service is detected):

| Variable | Default | Description |
|----------|---------|-------------|
| `FAIL2BAN_SSHD_MAXRETRY` | `3` | Number of failed SSH login attempts before banning (stricter than global default). |
| `FAIL2BAN_SSHD_FINDTIME` | `20m` | Time window for counting SSH failures. |
| `FAIL2BAN_SSHD_BANTIME` | `3h` | Ban duration for SSH brute-force attacks. |

### Automatic Variables (Read-Only)

These variables are automatically populated by the role and should not be modified:

| Variable | Description |
|----------|-------------|
| `ansible_facts.packages` | Detected installed packages (used internally to determine which jails to enable). |

### Service Detection Variables

The role automatically detects these services and configures corresponding jails:

| Service | Detected By | When Enabled |
|---------|------------|--------------|
| Apache2 | `apache2` package | When Apache2 is installed |
| Nginx | `nginx` package | When Nginx is installed |
| SSH | `openssh-server` package | When SSH server is installed |
| Postfix | `postfix` package | When Postfix mail server is installed |
| Courier | `courier` package | When Courier IMAP/POP is installed |

### Per-Jail Configuration

While the role uses templates for initial configuration, you can customize individual jail settings by editing `/etc/fail2ban/jail.d/` configuration files after deployment.

#### Common Jail Configuration Parameters

These parameters can be set in `jail.local` or jail-specific configuration files:

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `enabled` | boolean | Enable or disable the jail | `enabled = true` |
| `port` | string | Ports to monitor for this jail | `port = http,https` or `port = 22` |
| `filter` | string | Fail2Ban filter to use for pattern matching | `filter = nginx-http-auth` |
| `logpath` | path | Log file(s) to monitor | `logpath = /var/log/nginx/*error.log` |
| `bantime` | time | How long to ban this IP (overrides DEFAULT) | `bantime = 3600` |
| `findtime` | time | Time window for counting failures | `findtime = 600` |
| `maxretry` | integer | Max failures before banning | `maxretry = 5` |
| `action` | string | Action to take when banning | `action = ufw` |
| `backend` | string | File monitoring backend | `backend = auto` |

### Usage Examples

#### Setting Global Ban Time to 1 Hour

```yaml
---
- hosts: all
  become: true
  vars:
    FAIL2BAN_BANTIME: "1h"
    FAIL2BAN_MAXRETRY: 3
  roles:
    - ansible_fail2ban
```

#### Stricter SSH Protection

```yaml
---
- hosts: all
  become: true
  vars:
    FAIL2BAN_SSHD_MAXRETRY: 2
    FAIL2BAN_SSHD_BANTIME: "24h"
    FAIL2BAN_SSHD_FINDTIME: "10m"
  roles:
    - ansible_fail2ban
```

#### Whitelist Multiple IP Ranges

```yaml
---
- hosts: all
  become: true
  vars:
    FAIL2BAN_IGNOREIP: "127.0.0.1/8 ::1 192.168.1.0/24 10.0.0.0/8 203.0.113.50"
  roles:
    - ansible_fail2ban
```

#### Use iptables Instead of UFW

```yaml
---
- hosts: all
  become: true
  vars:
    FAIL2BAN_BANACTION: "iptables-multiport"
  roles:
    - ansible_fail2ban
```

## Managed Services

### Apache2
- **Jail**: `apache-auth`, `apache-badbots`, `apache-limit-req`, `apache-noscript`, `apache-overflows`, `apache-shellshock`
- **Log paths**: Automatically configured to `/var/log/apache2/*error_log` and `/var/log/apache2/*access_log`

### Nginx
- **Jail**: `nginx-http-auth`, `nginx-limit-req`, `nginx-noscript`, `nginx-badbots`, `nginx-shell`
- **Configuration file**: `/etc/fail2ban/jail.d/f2b_nginx_jail.local`

### SSH
- **Jail**: `sshd`
- **Protects**: SSH brute-force attacks

### Postfix
- **Jail**: `postfix`
- **Protects**: Mail server from authentication attacks

### Courier
- **Jail**: `courier`
- **Protects**: POP3/IMAP authentication attacks

## Example Playbook

### Basic Usage

The simplest way to use this role is to just include it in your playbook:

```yaml
---
- hosts: webservers
  become: true
  roles:
    - ansible_fail2ban
```

### With Apache2

```yaml
---
- hosts: webservers
  become: true
  pre_tasks:
    - name: Install Apache2
      ansible.builtin.apt:
        name: apache2
        state: present
  roles:
    - ansible_fail2ban
```

### With Nginx

```yaml
---
- hosts: webservers
  become: true
  pre_tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
  roles:
    - ansible_fail2ban
```

### With Multiple Services

```yaml
---
- hosts: mail_servers
  become: true
  pre_tasks:
    - name: Install mail services
      ansible.builtin.apt:
        name:
          - postfix
          - courier-imap
        state: present
  roles:
    - ansible_fail2ban
```

## How It Works

1. **Installation**: Installs `fail2ban` and `ufw` packages
2. **Service Detection**: Uses `package_facts` to detect installed services
3. **Conditional Configuration**:
   - If Apache2 is installed, sets up Apache-specific log paths
   - If Nginx is installed, creates Nginx-specific jail configuration
   - Other services use their default Fail2Ban jails
4. **Service Management**: Enables and starts the Fail2Ban service

#
## Verifying Installation

Check Fail2Ban status:

```bash
sudo fail2ban-client status
```

List active jails:

```bash
sudo fail2ban-client status
```

Check a specific jail:

```bash
sudo fail2ban-client status sshd
```

View banned IPs:

```bash
sudo fail2ban-client get sshd banip
```

Manually unban an IP:

```bash
sudo fail2ban-client set sshd unbanip 192.168.1.100
```

## Testing Fail2Ban

### Test SSH Jail

Simulate failed SSH login attempts:

```bash
# From another host, attempt to login with wrong password multiple times
ssh user@your.server.com  # wrong password
ssh user@your.server.com  # wrong password
ssh user@your.server.com  # wrong password
ssh user@your.server.com  # wrong password
ssh user@your.server.com  # wrong password
# After maxretry attempts, your IP should be banned
```

### Test with Fail2Ban Regex

Test Fail2Ban filters manually:

```bash
# Test Apache filter
sudo fail2ban-regex /var/log/apache2/access.log /etc/fail2ban/filter.d/apache-auth.conf

# Test Nginx filter
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-http-auth.conf
```


### Custom Email Alerts

Configure email notifications when IPs are banned:

```ini
[DEFAULT]
action = %(action_mwl)s
destemail = admin@example.com
sendername = Fail2Ban
```

## Troubleshooting

### Fail2Ban Not Starting

```bash
sudo systemctl status fail2ban
sudo journalctl -xe
```

### Check Jail Status

```bash
sudo fail2ban-client status jail_name
```

### View Fail2Ban Logs

```bash
sudo tail -f /var/log/fail2ban/fail2ban.log
```

### Reset All Bans

```bash
sudo fail2ban-client reload
```

## Dependencies

None. The role is self-contained and only depends on Ansible core modules.

## License

GPL-2.0-or-later

## Author Information

**balazspetik**

For issues or questions, please refer to the role repository.
