# Cybersecurity Tools Reference

This repository contains a categorized list of essential cybersecurity tools frequently mentioned across **CompTIA CySA+**, **Network+**, **PenTest+**, and **Security+** objectives. Each entry includes a brief description, tool link, and documentation/resources to learn more.

---

## 1. Packet Capture and Network Analysis Tools
- [Wireshark](https://www.wireshark.org/) — [Docs](https://www.wireshark.org/docs/) : Graphical packet capture and analysis tool.  
- [tcpdump](https://www.tcpdump.org/) — [Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html) : Command-line packet capture utility.  
- [Scapy](https://scapy.net/) — [Docs](https://scapy.readthedocs.io/) : Python library for packet manipulation and crafting.

---

## 2. Log Management and Security Orchestration Tools
- **SIEM**: [Graylog](https://www.graylog.org/) | [ELK (Elastic Stack)](https://www.elastic.co/elastic-stack/) | [Splunk](https://www.splunk.com/) — [SIEM Overview](https://www.ibm.com/topics/siem).  
- **SOAR**: [Splunk SOAR](https://www.splunk.com/en_us/software/splunk-security-orchestration-and-automation.html) | [Palo Alto Cortex XSOAR](https://www.paloaltonetworks.com/cortex/xsoar) — [SOAR Overview](https://www.gartner.com/en/information-technology/glossary/security-orchestration-automation-response-soar).

---

## 3. Endpoint Security and Malware Analysis Tools
- **EDR/XDR**: [CrowdStrike Falcon](https://www.crowdstrike.com/), [Microsoft Defender XDR](https://learn.microsoft.com/en-us/security/defender-xdr/).  
- **Antivirus**: [ClamAV](https://www.clamav.net/).  
- [Strings](https://learn.microsoft.com/en-us/sysinternals/downloads/strings) — Sysinternals tool for file analysis.  
- [VirusTotal](https://www.virustotal.com/) — Online malware/file analysis.  
- [Joe Sandbox](https://www.joesecurity.org/) — Automated sandbox malware analysis.  
- [Cuckoo Sandbox](https://cuckoosandbox.org/) — [Docs](https://cuckoo.readthedocs.io/) : Open-source sandbox for malware.  
- **Keyloggers** (concept): [Overview](https://owasp.org/www-community/attacks/Keylogging).  
- **MDM**: [VMware Workspace ONE](https://www.vmware.com/products/workspace-one.html) | [Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/fundamentals/what-is-intune).

---

## 4. Vulnerability Scanning and Assessment Tools
- [Nessus](https://www.tenable.com/products/nessus) — [Docs](https://docs.tenable.com/nessus/) : Proprietary vulnerability scanner.  
- [OpenVAS/Greenbone](https://www.greenbone.net/en/) — [Docs](https://greenbone.github.io/docs/) : Open-source vuln scanner.  
- [Nikto](https://github.com/sullo/nikto) — [Docs](https://cirt.net/Nikto2) : Web server scanner.  
- [Grype](https://github.com/anchore/grype) — [Docs](https://anchore.com/opensource/grype/) : Container vulnerability scanner.  
- [Trivy](https://github.com/aquasecurity/trivy) — [Docs](https://aquasecurity.github.io/trivy/) : Scanner for containers, filesystems, and repos.  
- [Kube-hunter](https://github.com/aquasecurity/kube-hunter) — [Docs](https://aquasecurity.github.io/kube-hunter/) : Kubernetes vuln discovery.  
- **SAST/DAST**: [OWASP SAST/DAST Overview](https://owasp.org/www-community/Source_Code_Analysis_Tools).

---

## 5. Web Application Security Tools
- [Burp Suite](https://portswigger.net/burp) — [Docs](https://portswigger.net/burp/documentation).  
- [OWASP ZAP](https://www.zaproxy.org/) — [Docs](https://www.zaproxy.org/docs/).  
- [Arachni](https://github.com/Arachni/arachni) — Web app security scanner.  
- [Postman](https://www.postman.com/) — [Docs](https://learning.postman.com/).  
- [sqlmap](https://sqlmap.org/) — [Docs](https://github.com/sqlmapproject/sqlmap/wiki).  
- [Gobuster](https://github.com/OJ/gobuster) / [DirBuster](https://www.kali.org/tools/dirbuster/) — Web dir brute-forcing.  
- [Wfuzz](https://github.com/xmendez/wfuzz) — Web parameter fuzzer.  
- [WPScan](https://wpscan.com/) — [Docs](https://wpscan.com/wordpress-security-scanner).

---

## 6. Network Scanning and Enumeration Tools
- [Nmap](https://nmap.org/) — [Docs](https://nmap.org/book/).  
- [Angry IP Scanner](https://angryip.org/).  
- [Recon-ng](https://github.com/lanmaster53/recon-ng).  
- [Maltego](https://www.maltego.com/).  
- [WHOIS](https://whois.domaintools.com/).  
- [nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) / [dig](https://linux.die.net/man/1/dig).  
- [Shodan](https://www.shodan.io/).  
- [SpiderFoot](https://www.spiderfoot.net/).  
- [Censys.io](https://censys.io/).  
- [Hunter.io](https://hunter.io/).  
- [DNSdumpster](https://dnsdumpster.com/).  
- [Amass](https://github.com/owasp-amass/amass).  
- [theHarvester](https://github.com/laramies/theHarvester).  
- [WiGLE.net](https://wigle.net/).  
- [InSSIDer](https://www.metageek.com/products/inssider/).  
- [OSINT Framework](https://osintframework.com/).

---

## 7. Authentication and Credential Attack Tools
- [Hydra](https://github.com/vanhauser-thc/thc-hydra).  
- [hashcat](https://hashcat.net/hashcat/).  
- [John the Ripper](https://www.openwall.com/john/).  
- [Medusa](https://github.com/jmk-foofus/medusa).  
- [Mimikatz](https://github.com/gentilkiwi/mimikatz).  
- [Rubeus](https://github.com/GhostPack/Rubeus).  
- [Certify](https://github.com/GhostPack/Certify).  
- [Responder](https://github.com/lgandx/Responder).

---

## 8. Host-Based Exploitation and Post-Exploitation Tools
- [Metasploit](https://www.metasploit.com/) — [Docs](https://docs.rapid7.com/metasploit/).  
- [Netcat](https://nc110.sourceforge.io/).  
- [Impacket](https://github.com/fortra/impacket).  
- [CrackMapExec](https://github.com/Porchetta-Industries/CrackMapExec).  
- [msfvenom](https://www.offsec.com/metasploit-unleashed/msfvenom/) : Payload generator.  
- **PowerShell**: [Docs](https://learn.microsoft.com/en-us/powershell/). Includes [PowerSploit](https://github.com/PowerShellMafia/PowerSploit), [PowerView](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon), [PowerUpSQL](https://github.com/NetSPI/PowerUpSQL).  
- [PsExec](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec).  
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm).  
- [Seatbelt](https://github.com/GhostPack/Seatbelt).  
- [Covenant](https://github.com/cobbr/Covenant).  
- [sshuttle](https://github.com/sshuttle/sshuttle).  
- [Proxychains](https://github.com/haad/proxychains).  
- [Immunity Debugger](https://www.immunityinc.com/products/debugger/) / [GDB](https://www.sourceware.org/gdb/).

---

## 9. Wireless and RF Hacking Tools
- [Aircrack-ng](https://www.aircrack-ng.org/).  
- [Kismet](https://www.kismetwireless.net/).  
- **WPAD Attack Overview**: [OWASP WPAD](https://owasp.org/www-community/attacks/WPAD).  
- [WiFi-Pumpkin](https://github.com/P0cL4bs/WiFi-Pumpkin).  
- [Wi-Fi Analyzer (Android)](https://play.google.com/store/apps/details?id=com.farproc.wifi.analyzer).

---

## 10. Social Engineering Tools
- [SET (Social Engineering Toolkit)](https://github.com/trustedsec/social-engineer-toolkit).  
- [Gophish](https://getgophish.com/).  
- [Evilginx](https://github.com/kgretzky/evilginx2).  
- [BeEF](https://github.com/beefproject/beef).

---

## 11. Cloud Security Assessment Tools
- [Scout Suite](https://github.com/nccgroup/ScoutSuite).  
- [Prowler](https://github.com/prowler-cloud/prowler).  
- [Pacu](https://github.com/RhinoSecurityLabs/pacu).  
- [Docker Bench](https://github.com/docker/docker-bench-security).

---

## 12. Automation and Scripting Frameworks
- [Bash](https://www.gnu.org/software/bash/manual/).  
- [Python](https://docs.python.org/3/tutorial/).  
- [Caldera](https://github.com/mitre/caldera).  
- [Infection Monkey](https://www.guardicore.com/infectionmonkey/).  
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team).

---

## 13. Specialized Systems Tools
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF).  
- [Frida](https://frida.re/).  
- [Drozer](https://labs.f-secure.com/tools/drozer/).  
- [ADB](https://developer.android.com/studio/command-line/adb).  
- [Bluestrike](https://www.usenix.org/legacy/event/woot09/tech/full_papers/dagon.pdf).  
- **NFC/RFID Cloning**: [Overview](https://www.proxmark.org/).  
- [SDR (Software-Defined Radio)](https://www.rtl-sdr.com/about-rtl-sdr/).

---

## 14. Cryptography and Key Management Tools
- [TPM Overview](https://trustedcomputinggroup.org/resource/tpm-library-specification/).  
- [HSM Overview](https://csrc.nist.gov/glossary/term/hardware_security_module).  
- [Key Management (NIST)](https://csrc.nist.gov/projects/key-management).  
- [Secure Enclave (Apple)](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/web).

---

## 15. Network Troubleshooting and Monitoring Tools
- [ping](https://linux.die.net/man/8/ping).  
- [traceroute](https://linux.die.net/man/8/traceroute) / [tracert](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert).  
- [netstat](https://man7.org/linux/man-pages/man8/netstat.8.html).  
- [ifconfig/ip](https://man7.org/linux/man-pages/man8/ip.8.html) / [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig).  
- [arp](https://man7.org/linux/man-pages/man8/arp.8.html).  
- [LLDP/CDP](https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol).  
- [Speedtest](https://www.speedtest.net/).  
- [Cable Tester](https://www.flukenetworks.com/datacom-cabling/copper-testing/microscanner2).  
- [Network Taps Overview](https://www.ixiacom.com/solutions/network-taps).  
- [NetFlow](https://www.cisco.com/c/en/us/products/ios-nx-os-software/ios-netflow/index.html).  
- `show` commands — [Cisco IOS Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/cfgmgmt/command/cfgmgmt-cr-book/cfgmgmt-cr-a1.html).

---

## 16. General Penetration Testing Frameworks
- [Kali Linux](https://www.kali.org/).  
- [Commando VM](https://github.com/mandiant/commando-vm).  
- [Metasploitable](https://sourceforge.net/projects/metasploitable/).  

---

## 📚 Additional Learning
- [OWASP Top 10](https://owasp.org/www-project-top-ten/).  
- [MITRE ATT&CK](https://attack.mitre.org/).  
- [SANS Resources](https://www.sans.org/tools/).  

---
