# Procedure for Testing EDR/AV

## Setup - prepare endpoints for testing
* Install sensors to a virtual environment and verify connectivity
 * Microsoft Security, Microsoft Defender for Endpoint Protection
* Configure test policies, one with detection and another with prevention

## Create Testing Results Spreadsheet
* Located in my Capstone folder on Google Drive

## Description of Specific Attack
* Link to attack
* Reference
* Brief Description of what the attack does

## Endpoint Detection Testing Phase 1 - Single Endpoint
* Initial Access
  * Phishing
* Execution
  * Execute the file
* Discovery
  * Emulate commands being run
* Local Privilege Escalation
  * Process injection and pip impersonation
* Crendenital Access
  * Dump credentials

# Endpoint Detection Testing Phase 2
* Lateral Movement
  * Remote Service Execution
* Process Injection
  * Migrate Process
* Domain Credential Access
  * Unusual access to the domain controller
* Defense Evasion
  * Simulate clearing Windows logs
* Impact
  * Lock systems


## Testing: Visibility and Detection
### Scenario: Your organization is targeted by a large phishing campaign
* Want to see if you can tell who has opened up the malicious attachment since an EDR solution should detect every time a file was accessed and by who and should show a process tree.
* Record results in the spreadsheet of each EDR/antivirus -- put my likes and dislikes about how each software displayed and detected the information. 

### Scenario: Attackers are using native system tools in windows to contact out of LAN
* Making the assumption an attacker has access to the machine
* Test by running commands like: `whoami` `netuser` `netstat` `ipconfig` `wmic`
* Also ping to a known C2 domain
* Analyze what each solution was able to pick up -- record in spreadsheet

### Scenario: Attacker clearing their tracks

## Testing: In-memory and LSASS detection

### Scenario: Attacker wants to access endpoint data

## Testing: Fileless malware that is hidden within the registry

## Testing: Malware Detection and Blocking (Zero-Day)

## Testing: Automated Testing

### Dumpster Fire

### Atomic Red Team

### AttackIQ

## Testing: Ransomware Protection Test

## Testing: Virus and Spyware Protection Policy

## More tests I want to run --addmore--

* 

Sources:
[Reddit Post](https://www.reddit.com/r/msp/comments/ci3wm1/how_do_you_test_endpoint_protection_products/)
