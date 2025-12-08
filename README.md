# Red Team Lab: External to Domain Admin Attack Path

This project documents a full red team attack simulation performed inside a controlled lab environment. The objective was to demonstrate how an external attacker can breach a public facing service, pivot into an internal network, escalate privileges, and ultimately compromise an Active Directory domain.

The attack path mirrors real world adversary behavior and is designed to showcase practical offensive security skills including reconnaissance, exploitation, pivoting, lateral movement, credential harvesting, Kerberos abuse, and domain persistence.

<img width="1671" height="568" alt="image" src="https://github.com/user-attachments/assets/b8f7739d-a502-42b4-8fcc-742d4597b53a" />

<img width="1011" height="1051" alt="image" src="https://github.com/user-attachments/assets/125a7c46-39c9-4201-8364-c3b51ea61cf9" />



---

## Lab Goals

- Identify and exploit vulnerabilities in an exposed web application  
- Gain initial foothold on a perimeter Linux host  
- Enumerate system artifacts to recover credentials  
- Pivot into an isolated internal network using Ligolo-ng  
- Enumerate Active Directory hosts and users  
- Capture sensitive credentials and escalate privileges  
- Forge Golden Tickets using KRBTGT hashes  
- Compromise both Child and Parent Domain Controllers  

This scenario demonstrates a complete attack life cycle from initial access to enterprise level compromise.

---

## High Level Attack Flow

1. Discover open services on the external web server  
2. Exploit command injection to read sensitive files  
3. Use recovered credentials to gain SSH access  
4. Extract additional credentials from browser artifacts  
5. Pivot into the internal network with Ligolo-ng  
6. Use CrackMapExec for credential spraying and privilege escalation  
7. Dump LSA secrets to obtain new credentials  
8. Access the Child Domain Controller  
9. Extract the KRBTGT hash and forge a Golden Ticket  
10. Move laterally to the Parent Domain Controller  
11. Dump Administrator credentials and gain full domain compromise  

This chain highlights the importance of proper segmentation, credential hygiene, detection, and monitoring.

---

## Skills Demonstrated

- Linux privilege escalation and post exploitation  
- Configuring pivot tunnels using Ligolo-ng  
- Active Directory enumeration and credential attacks  
- LSA secret extraction and NTLM hash harvesting  
- Kerberos Golden Ticket creation  
- Lateral movement across domain boundaries  
- Use of red team tools such as CME, Impacket, PsExec, Nmap, Burp Suite  

---

## Tools Used

- Kali Linux  
- Ligolo-ng  
- CrackMapExec  
- Impacket Suite (secretsdump, ticketer, psexec, getST, lookupsid)  
- Nmap  
- Burp Suite  
- SQLite3  
- Firefox artifact analysis  

---

## Disclaimer

This lab was performed in a controlled and isolated environment strictly for educational and professional development purposes. Do not attempt these techniques on systems you do not own or have explicit permission to test.

---

## Full Walkthrough

The complete step by step attack chain is documented below in this README. It includes all commands, screenshots, and explanations to make the methodology clear and reproducible.

