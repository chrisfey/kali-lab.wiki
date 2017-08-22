# The long setup


Downloads
---------
Virtualbox -
Kali image -
Metasploitable2 image -
UltimateLAMP-0.2.zip


Convert the kali vmware image to virtualbox
VBoxManage clonehd Metasploitable.vmdk Metasploitable2-Linux.vdi -format VDI

Create the kali VM
sudo apt-get upgrade


Build metasploit 3
------------------
- brew install packer
- Install vagrant
- vagrant plugin install vagrant-reload
- git clone https://github.com/rapid7/metasploitable3.git
- build_win2008.sh
- vagrant up

Metasploitable 2
----------------
- download from rapid 7
- convert from vmware to virtualbox
- VBoxManage clonehd Metasploitable.vmdk Metasploitable2-Linux.vdi -format VDI*.vmdk



Links and resources used to produce this lab
============================================
http://raidersec.blogspot.ch/2013/01/cracking-unix-passwords-with-john.html
https://null-byte.wonderhowto.com/how-to/upgrade-normal-command-shell-metasploit-meterpreter-0166013/
https://information.rapid7.com/metasploitable-download.html