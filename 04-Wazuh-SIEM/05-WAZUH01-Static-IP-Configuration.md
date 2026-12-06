# WAZUH01 – Static IP Configuration

## 1. Overview

WAZUH01 was initially using a DHCP-assigned IP address. Its address changed during network configuration, which created a connectivity issue for the Wazuh agents configured to communicate with the manager using its previous IP address.

To provide a consistent management address, WAZUH01 was configured with a static IPv4 address.

## 2. Network Configuration

| Setting | Configuration |
|---|---|
| Hostname | WAZUH01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Network Interface | ens33 |
| Previous IP Address | 192.168.0.27 |
| New Static IP Address | 192.168.0.200 |
| Subnet Mask | 255.255.255.0 (/24) |
| Default Gateway | 192.168.0.1 |
| Primary DNS | 192.168.0.1 |
| Secondary DNS | 102.66.255.11 |
| MAC Address | 00:0c:29:52:1d:17 |

The new address was selected outside the commonly observed DHCP allocation range of 192.168.0.20–192.168.0.35.

**Note:** The router's DHCP range could not be independently confirmed because router administration access was unavailable. The selected address should therefore be checked for conflicts if router access becomes available.

## 3. Problem Identified

WAZUH01 was using DHCP:

- Its network interface was configured to obtain an address automatically.
- The manager's IP address was not fixed.
- Wazuh agents configured with the previous manager address could lose connectivity when that address changed.

The objective was to assign WAZUH01 a permanent address on the home network.

## 4. Configuration Backup

Before changing the network configuration, a backup was created.

Command:

```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
```

**Explanation:**

- `cp` copies a file.
- The original Netplan configuration was preserved.
- The `.bak` file provides a recovery copy if the configuration needs to be restored.

## 5. Netplan Configuration

The configuration file was opened:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

The original DHCP configuration:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

It was replaced with the following static IP configuration:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.0.200/24
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses:
          - 192.168.0.1
          - 102.66.255.11
```

### Configuration Explanation

| Parameter | Purpose |
|---|---|
| `dhcp4: false` | Disables automatic IPv4 configuration through DHCP. |
| `addresses` | Assigns the static IP address and subnet prefix. |
| `routes` | Defines the default route through the home router. |
| `nameservers` | Specifies the DNS servers used for name resolution. |

## 6. Configuration Validation

Before applying the changes, Netplan configuration was validated.

Command:

```bash
sudo netplan generate
```

**Result:** No errors were returned.

This confirmed that Netplan could generate the network configuration from the YAML file.

## 7. Applying the Configuration

The configuration was applied using:

```bash
sudo netplan try
```

**Why `netplan try` was used:**

This command temporarily applies the network configuration and requests confirmation. If the configuration is not confirmed within the timeout, Netplan can revert to the previous configuration.

The existing SSH connection was reset when the network address changed.

A new SSH connection was established using:

```powershell
ssh solitude-analyst@192.168.0.200
```

**Result:** SSH connectivity was successfully restored using the new IP address.

## 8. Verification

### 8.1 Verify the IP Address

Command:

```bash
ip addr show dev ens33
```

Observed result:

```text
inet 192.168.0.200/24 brd 192.168.0.255 scope global ens33
valid_lft forever preferred_lft forever
```

The `valid_lft forever` value confirms that the address is not operating as a DHCP lease.

### 8.2 Verify the Default Gateway

Command:

```bash
ip route
```

Observed result:

```text
default via 192.168.0.1 dev ens33 proto static
192.168.0.0/24 dev ens33 proto kernel scope link src 192.168.0.200
```

**Result:** The default gateway and connected network route were correctly configured.

### 8.3 Verify DNS Configuration

Command:

```bash
resolvectl status ens33
```

Observed DNS servers:

```text
DNS Servers: 192.168.0.1 102.66.255.11 fe80::1
```

**Result:** The configured IPv4 DNS servers were present.

## 9. Final Result

WAZUH01 was successfully changed from DHCP to a static IPv4 configuration.

| Verification | Result |
|---|---|
| Netplan validation | Passed |
| Static IP assignment | Verified |
| Default gateway | Verified |
| DNS configuration | Verified |
| SSH reconnection | Successful |

**Final Manager Address:**

`192.168.0.200`

## 10. Next Steps

- Test internet connectivity from WAZUH01.
- Verify Wazuh Manager service status.
- Check connectivity on TCP ports 1514 and 1515.
- Update Windows and Linux Wazuh agents if they still reference the previous manager address.
- Confirm that all registered agents reconnect successfully.

## 11. Lessons Learned

- Static IP addressing provides a consistent destination for SIEM agents.
- Netplan allows Ubuntu Server network configuration through YAML.
- Always back up network configuration before making changes.
- Use `netplan generate` to validate configuration before applying it.
- Use `netplan try` when changing network settings remotely to reduce the risk of losing access.
- Verify IP addressing, routing and DNS independently after making network changes.
