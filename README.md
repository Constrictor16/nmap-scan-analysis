# Nmap Scan Analysis

## Objective
Perform a network scan to identify open ports, services, and versions.

## Tools Used
- Nmap

## Command Used
nmap -sS -sV scanme.nmap.org -oN resultado.txt

## Results
- 22/tcp open ssh (OpenSSH 6.6.1)
- 80/tcp open http (Apache 2.4.7)
- 9929/tcp open nping-echo
- 31337/tcp open tcpwrapped

## Analysis
- Port 22 (SSH) allows remote access and may be vulnerable to brute-force attacks.
- Port 80 (HTTP) indicates a web server without encryption.
- Port 31337 is protected (tcpwrapped), suggesting restricted access.

## Conclusion
The system exposes multiple services that could represent potential entry points if not properly secured.
