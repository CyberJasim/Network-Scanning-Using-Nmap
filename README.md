# Nmap Security Assessment: Metasploitable 2

A reconnaissance exercise against Metasploitable 2, a deliberately vulnerable virtual machine, in an isolated VirtualBox lab.

> Scan only systems you own or have permission to test.

## Lab setup

| Item | Value |
|---|---|
| Target | 192.168.56.101 |
| Scanning host | 192.168.56.102 |
| Tool | Nmap 7.99 |
| Scan date | 30 December 2026 |

## Scans

| File (in `Results/`) | Command options | Purpose |
|---|---|---|
| `01-ping.txt` | `ping` | Connectivity |
| `02-host.txt` | `-sn` | Host discovery |
| `03-basic.txt` | default | Top 1,000 TCP ports |
| `04-full.txt` | `-p- -T4` | All TCP ports |
| `05-syn.txt` | `-sS` | SYN scan |
| `06-xmas.txt` | `-sX` | Xmas scan |
| `07-service.txt` | `-sV` | Service versions |
| `08-os.txt` | `-O` | OS detection |
| `09-http.txt` | `--script http-vuln* -p 80` | HTTP checks |
| `10-smb.txt` | `--script smb-vuln* -p 445` | SMB checks |
| `11-default.txt` | `-sC` | Default scripts |
| `12-aggressive.txt` | `-A` | Combined detection |
| `13-traceroute.txt` | `--traceroute` | Network path |

## Summary of results

- The host responded to all 4 pings.
- Host discovery confirmed 192.168.56.101 was up on the lab network.
- The default scan found 23 open TCP ports. The full scan found 30.
- OS detection reported Linux 2.6.9 - 2.6.33, one network hop away.
- The Xmas scan reported 23 ports as `open|filtered`, meaning they sent no reply.

## Key findings

| Port | Observation | Potential risk | Recommendation |
|---|---|---|---|
| 1524 | Identified as a root shell | Unauthenticated root access | Remove the bindshell |
| 21 | vsftpd 2.3.4, anonymous login allowed | Known backdoor in this version (CVE-2011-2523) | Replace the package and disable anonymous access |
| 139, 445 | Samba 3.0.20, message signing disabled | Command execution (CVE-2007-2447) | Upgrade Samba and require signing |
| 3632 | Listed as distccd in the full scan, version not confirmed | Command execution if unrestricted (CVE-2004-2687) | Disable or restrict to trusted hosts |
| 6667 | UnrealIRCd, version not shown | Some 3.2.8.1 builds are backdoored | Verify the build or remove the service |
| 23, 512-514 | Telnet and r-services | Weak or cleartext remote access | Disable and use SSH |
| 25 | SSLv2 supported, expired certificate | Weak encryption | Disable SSLv2 and renew the certificate |
| 3306, 5432 | Databases reachable over the network | Larger attack surface | Restrict with a firewall |

CVEs are matched from service names and versions. They were not tested or confirmed by exploitation.

## Limitations

- Version and script scans covered the top 1,000 ports only. Of the seven extra ports in the full scan, rpcinfo identified three as RPC services (37553, 50904, 56576); the rest were not version-scanned.
- One HTTP script and one SMB script failed to run, so those checks are inconclusive.
- UDP ports were not scanned.


## Screenshots

### Host discovery
![Host discovery](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_13_33.png)

### Basic scan
![Basic scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_17_42.png)

### Full scan
![Full scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_18_38.png)

### SYN scan
![SYN scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_19_02.png)

### Xmas scan
![Xmas scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_19_16.png)

### Service scan
![Service scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_19_26.png)

### OS detection
![OS detection](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_19_36.png)

### HTTP and SMB vulnerability checks
![HTTP and SMB vulnerability checks](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_19_59.png)

### Default scripts
![Default scripts](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_22_15.png)

### Aggressive scan
![Aggressive scan](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_23_04.png)

### Traceroute
![Traceroute](Nmap-Project/Nmap-Project/Screenshots/Screenshot_2026-12-30_23_26_14.png)


## Conclusion

The target exposes many outdated and unnecessary services. The first priorities are removing the root shell, replacing backdoored or vulnerable software and limiting network access.
