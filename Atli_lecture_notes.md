--Lecture 1--
## Attack sufae
is the suma of all potential vulnurabilities in a system where an attacker could try to attack.

1. Digital
- puplic facing websites 
- API open network ports 
- unpatched os
- third party supply chain
2. Phisical
- any port or other divice
3. Human
- Social manipilation
- links 

## History of attacks

1. Creeper 1971
- prof of consept that computers can be hacked
- jump from computer to computer and prints a messige
2. North korea 1986
- hired Russians to tryn cyber worriors
- place, Mirim Command automation college

## Morris worm 1988
- Student accidentaly makes malevere that turns 6000+ pc useless
- malwere dublicates and slowes down pc,s
- if convicted = 5 years in prison and $250.000 fine

## $10 million dollar citibank attack 1994
- rusiian hackers hack a bank
- stole $10 mill+

## windowes 98 Melissa Email worm 1999
- reads 50 entries from a Microsoft addres and mailes itself out with subject inportabt information

## Aurora Generator test 2007
- 30 lines of code ruins turbines in powergenerator
- madi it unsicronise so they had to re sincronice to much load caused extreme damage

## Ukrane powergrid 2015
- Phising for admin credidential
- KillDisk wiped system and blocked reboots; Tdos swamped the call senter
- 225.000 lost power

## Maria botnet 2016
- scanned internet for devices using factori passwords
- Launch DDoS sttacks
- many services down like, netflix, amazon, Twitter, Github, spotify, paypal, reddit, Airbnb

## Methods
- Worm self propagates across machines and network
- Trojan hides in legitament software 
- Ransomware encrypts data demands payment
- Persistance survives reboots via services, tasks or rootkits
- Command and controle: remote controles comprimised machines

## Cyber Defence
- Find vulnarabilities befor attackers
- honypots
- stop human errors aka opening links

## protect
- protect what you can
- detect what you cannot protect
- backups/ recovery if shit goes south

- CAI Confidentiality, Integrity, Avalability

## security threats
- Unotharised access
- Unotharised modifacation
- Unotharised disclosure
- Denial of authorised access
- Forgery
- Reputation
- spoofing
- denial of service 
- Modify information
- Phisical distruction
- Infrasttructure attack
- Ransomware
- Masquaredes as victim
- Add files
- Corparate Espionage
- Information Warfare

 --Lecture 2--
## Virtualization
dividing physical computing resources into virtual machines or containers.
 
- Host: physical machine and its OS
- Guest (VM): isolated computer running on the host
- Hypervisor: creates and runs VMs
- Orchestrator: runs containers across many hosts (Kubernetes)
- Why: isolation, sandboxing, multi-tenancy, cost
 
## Hypervisors and methods
- Type 1 bare metal: runs on hardware (ESXi, Hyper-V)
- Type 2 hosted: app on an OS (VirtualBox, VMware Workstation)
- Full virtualization: guest runs unmodified
- Paravirtualization: guest knows, uses hypercalls
- Containers: share host kernel (Docker, Podman)
- Emulation: fakes other hardware, very slow
 
## Risks
- VM/container escape
- hypervisor bug hits every guest
- one guest eats all resources
- management console = the host
- bad images (xz backdoor)
- side channels on shared CPU/GPU (Downfall, LeftoverLocals)
 
## Defence
- patch, least privilege, segment network, trusted images, logging
 
## Running a guest
- disk is a file (raw, qcow2, vmdk, vdi)
- snapshot is not a backup
- guest memory can be read by whoever owns the hypervisor
 
## Questions
- can you trust a container image?
 
## Connects to
- L4 least privilege, L5 SSH keys
 
---
 
 --Lecture 3--
## Command line
- composes, complete, repeatable, works on headless servers
- Bash, Zsh, PowerShell, CMD, WSL
 
## Commands
- pwd, ls -a, cd, touch, cp, mv, rm, man, history
- cat, less, head, tail -f, grep, find
- tr swaps characters, sed replaces text
- cut and awk take columns
- sort, uniq, comm, jq (JSON), sha256sum
 
```bash
ls -l | sort -nk5 | tail -n3      # 3 largest files
find . -name '*.log'              # quote the pattern
cmd > out.txt 2> err.txt          # stdout and stderr
```
 
## Shell rules
- `>` overwrites, `>>` appends, `|` passes output on
- "double quotes" keep spaces but expand $var
- 'single quotes' keep everything literal
- glob is read by shell, regex by the tool
- `$?` = exit status, 0 is success
 
## PowerShell
- Verb-Noun names (Get-ChildItem)
- pipes carry objects not text
 
## Dangers
- unquoted variables, use `rm -- "$file"`
- `curl ... | sudo bash`
- passwords saved in history
- `.` in $PATH (path hijacking)
- chmod 777, working as root
- wildcard injection (file named -rf)
 
---
 
 --Lecture 4--
## Operating system
bridge between apps and hardware.
 
- Kernel mode (ring 0): full access
- User mode (ring 3): restricted
- System call: how programs ask the kernel
- Does: scheduling, virtual memory, interrupts, file system
- Linux is monolithic, a bad driver = kernel exploit
- Windows uses the Registry, Unix uses text files
 
## Security
- TCB: everything that enforces the security policy
- Authentication = who are you (passwords stored as hashes)
- Authorization = what can you do
- DAC: owner decides (chmod)
- MAC: system decides (SELinux)
- Least privilege limits the blast radius
 
## Logs and auditing
- Linux: /var/log, journalctl
- macOS: log show
- Windows: Event Viewer, Get-WinEvent
- auditctl / auditpol watch system calls and files
- File integrity monitoring: hash critical files
 
## Vulnerabilities
- Buffer overflow (ASLR and DEP/NX help)
- TOCTOU race condition
- Command injection
- Privilege escalation
- Rootkits hide themselves
- Zero-day: vendor doesnt know, use defence in depth
 
## Permissions
- chmod 755, chown, sudo -l
- SUID runs as file owner, find with `find / -perm -4000`
- `sudo find . -exec /bin/sh \; -quit` gives root (GTFOBins)
- cron runs jobs on a timer

---
 
 --Lecture 5--
## Cryptography
| tool | gives |
|---|---|
| Hash | integrity |
| Symmetric | confidentiality, fast, shared key |
| Asymmetric | confidentiality, no shared key, slow |
| MAC (HMAC) | integrity + authenticity |
| Signature | integrity, authenticity, non-repudiation |
 
## Broken hashes
- preimage: find input from hash
- second preimage: other input, same hash
- collision: any two with same hash
- Flame 2012 (MD5), SHAttered 2017 (SHA-1)
 
## Passwords
- use Argon2id, scrypt, bcrypt (PBKDF2 for compliance)
- salt: unique per user, not secret
- pepper: secret, per system
- nonce: used once
 
## Randomness
- use CSPRNG (/dev/urandom, getrandom())
- Debian 2008: patch removed entropy, keys guessable
- PS3 reused nonce, private key leaked
- eMudhra 2026: CA keys were numbers below 256
 
## Keys and certificates
- Diffie-Hellman: agree a key in public
- use asymmetric to agree key, symmetric for data
- key exchange alone = man in the middle possible
- certificate: this public key belongs to this name
- chain: leaf -> intermediate -> root
- Certificate Transparency: public log of certificates
- dont roll your own crypto
 
---
 
 --Lecture 6a--
## OSINT
collecting and analyzing publicly available information. No hacking.
 
- Sources: internet, public records, publications, media
- Red team: recon before touching a server
- Blue team: watch for leaked passwords and code
- Bad use: profiling, spear phishing, doxing
 
## Tools
- Google dorks: site: filetype: intitle:
- Sherlock (usernames), Whois, DNSDumpster
- Wayback Machine, reverse image search
- crt.sh: subdomains from certificate logs
- `dig target.is MX` (also TXT, NS)
- exiftool / pdfinfo: document metadata
- Wappalyzer: what the site runs
 
## OPSEC
- protect small info that adds up
- use VM or Tails, VPN or Tor
- sock puppet = fake persona
- never log into personal accounts in the research VM
 
---
 
 --Lecture 6b--
## Networks part 1
- switch: sends frames to a port
- router: between networks
- packet switching: packets may take any path
 
## Addresses
- MAC: local network
- IP: across the internet
- Domain name: mapped to IP by DNS
- Ports: 0-1023 well known (SSH 22, HTTP 80)
- Protocol: rules for message format, order, timing
 
## Link layer
- Ethernet, Wi-Fi, Bluetooth, USB, ARP
 
## Attacks
- wiretapping, jamming, rogue devices
- ARP poisoning -> man in the middle
- MAC flooding: switch broadcasts everything
- Rogue access point
- Deauthentication
- BadUSB: USB pretends to be keyboard
 
## Defence
- port security, dynamic ARP inspection, 802.1X
- BadUSB: disable the port
- physical access beats software controls
 
---
 
 --Lecture 7--
## Network layer
- IP is best effort, no guarantees
- IPv4 = 32 bits
- CIDR: 10.137.0.18/28 = 16 addresses, 14 hosts
- private: 10/8, 172.16/12, 192.168/16
- localhost 127.0.0.1
- NAT: many hosts behind one address, not a firewall
- Routing: hop by hop, longest prefix wins
- BGP hijack: nobody verifies (Pakistan took down YouTube 2008)
 
## Transport
- TCP: handshake SYN, SYN-ACK, ACK, reliable
- UDP: no handshake, fast
- SYN flood (fix: SYN cookies), UDP spoofing
 
## Protocols
| protocol | port | note |
|---|---|---|
| HTTP / HTTPS | 80 / 443 | HTTPS = HTTP in TLS |
| SSH | 22 | encrypted, use keys |
| Telnet | 23 | cleartext |
| DNS | 53 | cache poisoning |
| DHCP | 67/68 | rogue DHCP |
| FTP | 20/21 | not encrypted |
| SMB | 445 | EternalBlue, WannaCry |
 
- Email: SMTP sends, IMAP/POP3 fetch, SPF DKIM DMARC check sender
- TLS hides content, not addresses or timing
 
## Security
- Firewall: default deny
- VPN: encrypted tunnel, not anonymity
- Tor: site sees exit node, not you
- Hardening SSH: no passwords, no root login, fail2ban
 
## Tools
```bash
ping / traceroute ru.is
ip addr ; ip route ; ip neigh
ss -tunlp
dig ru.is MX
nmap -sn 10.137.0.0/28       # who is there
nmap -sV -p- 10.137.0.5      # all ports
tcpdump -i eth0 port 80
```
- only scan with permission
 
---
 
 --Lecture 8--
## Web security
never trust the client. Validate on the server.
 
- Attack surface: server, client, person
- OWASP Top 10: most critical web risks
 
## Vulnerabilities
- SQL injection: `' OR '1'='1` (fix: parameterised queries)
- IDOR: change id, see others data (fix: check ownership)
- Path traversal / LFI: `../../etc/passwd`
- XSS: script runs in other users browser
  (fix: encoding, HttpOnly cookies, CSP)
- Broken authentication (fix: MFA, standard libraries)
 
## Login
- OAuth 2.0: access token, app never sees password
- OIDC: adds who you are
- SSO: one login, many apps
- Passkeys: private key stays with you, nothing to phish
 
## Defence
- defence in depth, least privilege, less attack surface
- no security by obscurity
- logging and testing
 
## Tools
- F12, curl, Burp Suite, OWASP ZAP
- Gobuster/Dirb, Nikto, SQLMap, nmap --script vuln
 
---
 
 --Lecture 9--
## AI security
- normal software is deterministic, AI is probabilistic
- instructions and data share one context window
- Agent = model in a loop with tools, run by a harness
 
## Attacks against the model
- Prompt injection: "ignore previous instructions"
- Jailbreaking: roleplay tricks (DAN)
- Encoding, translating, splitting the request
- Indirect injection: hidden text in a web page or email
- Model inversion: leaks training data
- Data poisoning
 
## Attacks using the model
- polymorphic malware, better phishing, deepfakes, finding zero-days
 
## Development risks
- trusting output (eval of LLM code)
- Hallucination squatting: attacker registers fake package names
 
## Defence
- treat output as untrusted
- guardrails and sandwich defence (not a fix)
- human approves irreversible actions
- least privilege, sandbox, logging, red teaming
- no secrets in system prompt
 
## Society
- GDPR right to be forgotten is hard for models
- bias, Sybil attacks, liars dividend, model collapse
 
---
 
 --Lecture 10--
## Binary exploitation (guest, Milan Petrusic)
- RIP: next instruction
- RSP: top of stack
- RBP: base of stack frame
- stack grows down on Linux
- Linux args: RDI, RSI, RDX... Windows: RCX, RDX, R8, R9
 
## Buffer overflow (ret2win)
- buffer holds 32, program reads up to 512
- overflow overwrites the return address
- point it to another function (reachMe)
- in the example offset to RIP = 40
- address is written backwards: `\x56\x34\x12\x00\x00`
 
```
[ 'A' * 40 ][ address of reachMe ]
```
 
## Tools
- objdump -d, GDB, checksec, ROPgadget, pwntools
 
## Defence
- compiler warnings and protections
- dont use gets, use fgets
 
---
 
 --Lecture 11--
## Principles of defence
- attacker needs one path
- CIA: Confidentiality, Integrity, Availability
- Risk = Likelihood x Impact
- Likelihood = Threat x Vulnerability
- Handle risk: mitigate, avoid, accept, transfer
- too hard security gets bypassed
 
## Design principles
- least privilege
- fail-safe defaults (default deny)
- economy of mechanism (keep simple)
- complete mediation (check every access)
- open design
- psychological acceptability
 
## Defence in depth
- layers: physical, technical, administrative
- preventive, detective, corrective
- patching: owner, inventory, exposed first, test
 
## Frameworks and law
- ISO 27000, NIST CSF, CIS Controls, OWASP
- GDPR, NIS2, CRA, DORA, PCI-DSS, HIPAA, SOC 2
- Iceland law: article 228 (access), 257 (damage)
 
## Incident response
- assume breach, have a plan, keep evidence
- ship logs to another host
- RPO: how much data can we lose
- RTO: how long can we be down
- 3-2-1: 3 copies, 2 media, 1 offsite
 
## CTF and bug bounty
- stay in scope
- coordinated disclosure, 90 days, CERT-IS
- Zero Trust: never trust, always verify

---
 
 --Lecture 12--
## Threat modelling
- Asset: what you protect
- Threat: what could happen
- Adversary: who does it
- Control: what you do about it
 
## Four questions
1. what does it protect against, from whom
2. what does it not protect against
3. what does it cost
4. who does it, and what if they dont
 
## STRIDE
- Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege
 
## Example: automatic updates
- protects: bugs already fixed
- not: unfixed bugs, or a bad update
- cost: reboots, untested change
- who: you once, then the owner

---
 
 --Lecture 13--
## So AI will save us? (Jacky Mallett)
- AI is many techniques, not one
- trained on web, books (also pirated), GitHub, user chats, paid experts
- expert trainers get about $10-250 an hour
- what if the training answer is wrong? who keeps it updated?
 
## Agents
| level | what |
|---|---|
| L1 Chatbot | answers, no tools |
| L2 Tool user | calls tools when asked |
| L3 Task solver | solves a given task |
| L4 Autonomous | sets own goals |
| L5 Self improving | improves itself |
 
## Tokens
- crude measure of load, used to charge and detect loops
 
## ARTEX
- open source AI agent that does penetration testing
- removed Oct 2026 after attackers used it
- clones may be backdoored, dont run it
 
## AI or UI
- natural language is a user interface, not intelligence

---
 
 --Lecture 14--
## AI and phishing websites (Giovanni Apruzzese)
- phishing keeps growing, blocklists are main defence
- ML detectors use URL, HTML, reputation, looks
- logo/visual detectors only cover brands on their list
 
## Evading detectors
- cheap tricks: change URL or HTML
- adversarial logos fool the logo check
- LogoMorph: diffusion model makes new logos
- delayed rendering (pixelation, curtain) beats visual detectors
 
## Humans
- attacker must fool detector AND person
- user study N=150: only 23% who spotted phishing mentioned the logo
- about 70% of delayed rendering pages were trusted
- people noticed when render took 4s
 
---
 
 --Lecture 15--

## Same idea everywhere
- never trust data the attacker controls
- default deny
- detection is often missing: how would you know?
 
## Tools to know
nmap, curl, smbclient, gobuster, dirb, exiftool, find, grep, journalctl, log show, Get-WinEvent, dmesg, sha256sum, sudo -l, chmod, strings, objdump, checksec, ROPgadget, gdb, qemu-img, volatility, nc, ssh, scp, unzip, chown, file
 
