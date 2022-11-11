# NIST 800-83

## Vulnerability Mitigation
* Hardening in an Organization
  * Least Privilege
  * Disable or remove services that are unneeded like network services -- this can cause malware to spread
  * Change default passwords
  * Disable automatic execution of scripts and binaries
 
* Antivirus
  * NIST states that having an antivirus is a technical control for malware threat mitigation
  * They also recommend using both host-based and network-based antivirus scanning and should be on all hosts
  
## Prioritize Incident Response
> There are guidelines for incident prioritization. This shows the criteria that identifies the right amount of response for different situations related to malware.
* How did the malware enter the environment and if it tramissing to other hosts, how is it doing that?
* What type of malware is it? (example: Trojan horse, worm, virus)
* Are there any attacker tools placed on the host through that malware?
* What hosts are affected by the malware and how is it affecting them?
* Is the impact of this malware/attack going to increase over time if not contained?

## Containment Through Automated Detection

