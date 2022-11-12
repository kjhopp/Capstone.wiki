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
> There are guidelines for incident prioritization. This shows the criteria that identify the right amount of response for different situations related to malware.
* How did the malware enter the environment and if it traveled to other hosts, how is it doing that?
* What type of malware is it? (example: Trojan horse, worm, virus)
* Are there any attacker tools placed on the host through that malware?
* What hosts are affected by the malware and how is it affecting them?
* Is the impact of this malware/attack going to increase over time if not contained?

## Containment Through Automated Detection
> Most malware should be contained through an automated technology such as an AV, content filtering, or Next-Gen Antivirus
* Many malware threats are new and novel, so AV has a difficult time detecting them and flagging them as malicious
* Blacklisting is essential to restrict some executables form being from being run on a device

## Preventing Ransomware
* Employ zero trust
* NIST also recommends that you always have an AV or EDR running and updated and ensure that it can scan USB and emails

# NIST Cybersecurity Framework
> Voluntary framework that takes existing standards, guidelines, and practices that allow organizations to manage and reduce their cybersecurity risk

## Detect
* This part of the cybersecurity framework ensures that there is timely detection of cybersecurity events -- “Develop and implement appropriate activities to identify the occurrence of a cybersecurity event.”
* Main categories: anomalies and events, security continuous monitoring, the detection process
* Example events given by NIST: successful login, user account created, user changed their local group

# NIST 800-53 - Carbon Black documentation for their customers who need or want to utilize this framework
> [RESOURCE](https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/docs/vmwcb-solution-brief-nist-special-publication-800-53.pdf)