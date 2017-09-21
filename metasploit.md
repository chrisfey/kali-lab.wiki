# Metasploit

## Pre requisites
Make sure you have completed [Nmap port scanning and banner grabbing](Nmap-port-scanning-and-banner-grabbing)

## Intro

## Activity

### metasploit setup and database
Metasploit uses a database to make searching for exploits faster, it will also store your workspaces.
The database will store everything we discover or import during our session
ie hosts, ports, stolen files etc. Start it, initialise it and open the Metaspoilt console with:

`service postgresql start`

`msfdb init`

`msfconsole`

### Creating a workspace
You can view workspaces with:

`workspace`

Add one with:

`workspace --add zuhlke-lab`

and switch to it with:

`workspace zuhlke-lab`

You can get help at anytime by typing `help` or by adding `--help` to any command 

`workspace --help`

### Import our Nmap scan results
`db_import nmap-results.xml`

We can now query our database for hosts or services for example:

`hosts -c address,os_name -S Linux`

`services -c name,info,port -S ftp`

`-c`        : filters which columns will be displayed

`-S Linux`  : search for the word Linux

## Extensions

[Vsftpd Backdoor](vsftpd-backdoor)

[Elastic Search Directory Traversal](elastic-search-directory-traversal)

[Samba usermap remote command execution](samba-usermap-remote-command-ex)

[Brute force weak credentials in postgresql](Brute-force-weak-credentials-in-postgresql)

[Hack like the NSA - ETERNALBLUE](hack-like-the-nsa-eternalblue)