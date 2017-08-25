# Intro to kali, nmap and metasploit

## Pre requisites
Make sure you have completed [lab setup](lab-setup)

## Intro
This module explains some basic usage of nmap, a port scanning tool. It
also covers some basic setup and commands in metasploit which we will
use extensivley for further modules. By the end of this module you
should have metasploit up and running with a full list of imported
host/services and version numbers.

## Activity

### Nmap Port scanning and banner grabbing

Nmap is a network discovery and port scanning tool. We will be using this for active reconnaissance in order to determine hosts on our network, which ports they have open, what services are running on them and which operating system they are using.

Nmap can be extended with scripts which can check for vulnerabilities and has evasive options to avoid intrusion detection systems (decoy scans/ IP spoofing / obfuscated or encoded requests etc), there is also dnmap, which will run a distrubuted scan originating from many hosts which can avoid IP blacklisting.

We will run the following command with options displayed below:

`nmap -sS -sV -O -oX nmap-results.xml VICTIM_IP_1 VICITM_IP_2` several IPs can be specified
-sS                   : SYN scanning (Sends only the first part of the TCP handshake)
-sV                   : Gets banners from each service and tries to determine the service and version
-O                    : OS detection, attempts to fingerprint the OS and guesses the operating system with a confidence value
-oX nmap-results.xml  : store the scan results in a file we will import to metasploit later

Once this command finishes (takes a minute) you will see a list of service running on each machine, the port numbers and versions. You will also see a summary of the host with a guess of the operating system.

We will now refer to our victims as VICTIM_WINDOWS and VICITM_LINUX

### Metasploit


metasploit setup and database
=============================
`service postgresql start`
The database will store everything we discover or import during our session
ie hosts, ports, stolen files etc
`msfdb init`
`msfconsole`
starts metasploit

`workspace`
`workspace --add zuhlke-lab`
`workspace zuhlke-lab`
`workspace --help`
Create a workspace for our work
`db_import nmap-results.xml`
import the nmap scans we did earlier
`hosts -c address,os_name -S Linux`
list the hosts
-c        : filters which columns will be displayed
-S Linux  : search for the word Linux
`set RHOSTS 192.168.99.100`
`hosts -R`


services
`services -c name,info,port -S ftp`

the -R switch will also work


## Extensions

[Vsftpd Backdoor](vsftpd-backdoor)

[Elastic Search Directory Traversal](elastic-search-directory-traversal)

[Samba usermap remote command execution](samba-usermap-remote-command-ex)


