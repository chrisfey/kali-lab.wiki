# Nmap port scanning and banner grabbing

## Pre requisites
Make sure you have completed [lab setup](lab-setup)

## Intro
This module explains some basic usage of nmap, a port scanning tool. It
also covers some basic setup and commands in metasploit which we will
use extensivley for further modules. By the end of this module you
should have metasploit up and running with a full list of imported
host/services and version numbers.

## Activity

Nmap is a network discovery and port scanning tool. We will be using this for active reconnaissance in order to determine hosts on our network, which ports they have open, what services are running on them and which operating system they are using.

Nmap can be extended with scripts which can check for vulnerabilities and has evasive options to avoid intrusion detection systems (decoy scans/ IP spoofing / obfuscated or encoded requests etc), there is also dnmap, which will run a distrubuted scan originating from many hosts which can avoid IP blacklisting.

We will run the following command with options displayed below:

`nmap -sS -sV -O -p0-9500 -T5 -oX nmap-results.xml VICTIM_IP_1 VICITM_IP_2` 

- `-sS`                   : SYN scanning (Sends only the first part of the TCP handshake)
- `-sV`                   : Gets banners from each service and tries to determine the service and version
- `-O`                    : OS detection, attempts to fingerprint the OS and guesses the operating system with a confidence value
- `-p0-9500` : ports 0 - 9500
- `-T5` : run at full speed
- `-oX nmap-results.xml`  : store the scan results in a file we will import to Metasploit later


Once this command finishes (takes a minute) you will see a list of service running on each machine, the port numbers and versions. You will also see a summary of the host with a guess of the operating system.

You can hit enter while the scan is running to view progress

We will now refer to our victims as VICTIM_WINDOWS and VICITM_LINUX

## Extensions

[Metasploit](metasploit)