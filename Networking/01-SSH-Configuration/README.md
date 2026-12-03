# Cisco Packet Tracer Lab: Secure Switch Management with SSH

## Overview
This lab configures a Cisco switch for secure remote administration by replacing Telnet access with SSH. It also enables password encryption in the device configuration.

**Platform:** Cisco Packet Tracer  
**Devices:** Switch S1 and PC1  
**Status:** Completed and verified in Packet Tracer

## Objectives
1. Enable password encryption for plaintext passwords in the device configuration.
2. Configure SSH using a domain name and RSA key pair.
3. Create a local administrator account.
4. Restrict VTY remote access to SSH.
5. Verify that Telnet is rejected and SSH succeeds.

## Topology and addressing

The Packet Tracer topology consists of PC1 connected directly to switch S1. Both link indicators were green in the completed workspace screenshot.

| Device | Interface | IP address | Subnet mask |
|---|---|---|---|
| S1 | VLAN 1 | 10.10.10.2 | 255.255.255.0 |
| PC1 | NIC | 10.10.10.10 | 255.255.255.0 |

## Configuration performed

The following commands document the configuration used in the activity. The lab's supplied credentials are intentionally not reproduced here.

### 1. Enable password encryption
```text
configure terminal
service password-encryption
end
```

### 2. Configure the SSH domain and generate RSA keys
```text
configure terminal
ip domain-name netacad.pka
crypto key generate rsa
```

RSA modulus selected for this Packet Tracer activity: **1024 bits**.

### 3. Create the local administrator
```text
username administrator secret <lab-password>
```

### 4. Restrict VTY access to SSH
```text
line vty 0 15
login local
transport input ssh
no password
end
```

The Packet Tracer switch accepted the VTY range and commands.

### 5. Verify and save
```text
show ip ssh
show running-config
copy running-config startup-config
```

## Verification results

| Test | Observed result |
|---|---|
| Password encryption command | Accepted; plaintext line passwords displayed in Type 7 form |
| RSA key generation | Successful with 1024-bit modulus |
| Local administrator account | Created; shown as a secret in the running configuration |
| SSH status | `show ip ssh` reported SSH enabled, version 1.99 |
| Telnet attempt after SSH-only VTY configuration | TCP connection opened, then the switch closed the Telnet session |
| SSH login using the local administrator | Successful |
| Privileged EXEC access | Reached `S1#` |
| Configuration save | `copy running-config startup-config` completed with `[OK]` |

## Evidence captured

The following evidence was captured during the lab and should accompany this README in the repository:

1. **Topology:** Packet Tracer workspace showing PC1 connected to S1 with green link indicators.
2. **Telnet and SSH verification:** PC1 command prompt showing the Telnet session being closed by the switch, followed by successful SSH authentication and privileged EXEC access.
3. **Configuration verification:** Switch CLI showing SSH enabled, the domain name, local user secret, password-encryption setting and VTY SSH-only configuration.
4. **Save confirmation:** CLI output showing the startup configuration save completed with `[OK]`.

## Screenshots:
1. `Topology`
<img width="2048" height="999" alt="image" src="https://github.com/user-attachments/assets/67840e92-066b-4421-b600-24cc50379cf2" />

2. `switch-configuration`
<img width="1170" height="1186" alt="image" src="https://github.com/user-attachments/assets/a4ad32de-1655-48b2-840f-6cb4d4333ee6" />

3. `ssh-telnet-verification.png`
<img width="504" height="306" alt="image" src="https://github.com/user-attachments/assets/723a76c8-d93a-498c-8182-a3bf847fd1a9" />




## Key learning points

- Telnet does not encrypt its management session and should not be used for secure device administration.
- SSH provides an encrypted remote management session.
- `login local` tells the VTY lines to authenticate against the switch's local username database.
- `transport input ssh` limits inbound VTY management access to SSH.
- `service password-encryption` obfuscates plaintext passwords in the configuration; Cisco Type 7 is reversible and should not be treated as strong password protection.
- The 1024-bit RSA key length was used because it was explicitly required by this training activity. It is a legacy lab setting, not a recommended choice for a new production deployment.
- The switch reported SSH version 1.99 in Packet Tracer. This is the simulator's reported implementation/version string; it should not be presented as proof of a modern production SSH baseline.

## Notes and limitations

This was a simulated Packet Tracer exercise, not a production switch deployment. The results above reflect the tests observed in the lab. No claim is made that this configuration represents a complete production hardening baseline.

## Skills demonstrated
- Cisco IOS command-line configuration
- Secure remote device management
- SSH and RSA key setup
- Local user authentication
- VTY line access control
- Configuration verification and saving
