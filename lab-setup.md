# Lab setup

## Pre requisites
None this is the first step

## Intro
During this tutorial we will build an isolated environment with several
deliberately vulnerable machines, at the end of this module your hacking
environment will be setup and ready to use

## Activity

- download lab
- install virtualbox
- add machines to virtualbox
- setup host only network
- start machines
- login to kali
- terminal - verify setup


### Host only network setup

setup a

run `ifconfig` on each machine to get their ip addresses - note these down



### Verify your setup
Confirm your isolated network is isolated use nmap to ping, the results should be:
192.168.99.1 - the virtual box adapter
192.168.99.6 - virtualbox dhcp server
one ip address for each vulnerable machine and kali
`nmap -sP 192.168.99.*`



## Extensions

[Intro to Nmap and Metasploit](intro-nmap-metasploit)
