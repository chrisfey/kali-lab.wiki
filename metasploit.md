# Metasploit

## Pre requisites
Make sure you have completed [Nmap port scanning and banner grabbing](Nmap-port-scanning-and-banner-grabbing)

## Intro

## Activity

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

