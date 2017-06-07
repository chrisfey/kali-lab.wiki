# Intro to kali, nmap and metasploit

## Pre requisites
Make sure you have completed [lab setup](../lab-setup)

## Intro
This module explains some basic usage of nmap, a port scanning tool. It
also covers some basic setup and commands in metasploit which we will
use extensivley for further modules. By the end of this module you
should have metasploit up and running with a full list of imported
host/services and version numbers.

## Activity

### Kali

### Nmap

Port scanning and banner grabbing
---------------------------------
`nmap -sS -sV -O -oX nmap-results.xml 192.168.99.100 192.168.99.101` several ips can be specified
Performs a port scan
-sS                   : SYN scanning
-sV                   : Version detection
-O                    : OS detection
-oX nmap-results.xml  : store the scan results in a file we will use later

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


