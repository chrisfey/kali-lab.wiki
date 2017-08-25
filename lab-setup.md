# Lab setup

## Pre requisites
None this is the first step

## Intro
During this tutorial we will build an isolated environment with several
deliberately vulnerable machines, at the end of this module your hacking
environment will be setup and ready to use

## Activity

### Get and install the lab
To setup the lab you will need Virtualbox and the Virtualbox appliance that I have built, these will be distributed during camp via USBs.
Copy the files to your computer so that others can use the USB. These USBs are the cheapest I could find, so they are slow, allow 20-30 minutes to copy the files.

Install VirtualBox, then import the appliance with File > Import Appliance...

You should see three new machines:
- Kali (Linux distribution for pen-testing/evil)
- Metasploitable2 (Linux based machine with many vulnerabilities)
- Metasploitable3 (Windows server 2008 based machine with many vulnerabilities)

If you get errors about virtualbox extensions when starting these machines, you may need to disable the USB Controllers on these machine. To do this:
1. open the machines settings
2. click on ports
3. click on the USB tab
4. make sure Enable USB controller is unchecked

### Start machines and verify setup

Start all three machines, the order is not important. Once started you will see a windows login screen, a terminal based login, and a GUI based login for Kali. We will use the kali box for everything in this lab, there should be no need to use the other machines.

**The login for kali is username: root, password toor**

We need to make sure that all machines are connected to the same virtual network. to do this we will run a ping sweep with nmap but first we will find out our own ip address.

open a terminal on kali and run:
`ifconfig`

you should see an ip address like: 192.168.99.something

next run:

`nmap -sP 192.168.99.100-255`

This will ping all ips between 192.168.99.100 and 192.168.99.255
There should be three IPs, one of them should be yours, the other two are our victims.

This is our first piece of reconnaissance **note these IP addresses down, we will need them later.**

## Extensions

[Intro to Nmap and Metasploit](intro-nmap-metasploit)
