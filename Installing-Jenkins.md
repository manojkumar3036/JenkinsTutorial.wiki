# Welcome to the JenkinsTutorial wiki!
---
##  Steps for downloading and installing Jenkins in the windows system  
 
1. Download Jenkins from the following link:http://mirrors.jenkins.io/war-stable/latest/jenkins.war
2. Open the terminal from the download directory and run java -jar jenkins.war
3. If the previous step leads to a error "Already Bind " or something similar to already used then rewrite the command java -jar jenkins.war --httpPort=8082. (You can assign any port in my case it is 8082)
4. After it loads and downloads everything, the terminal will end up with a info "Jenkins is fully up and running". Open your browser and type the following url: localhost://8082
5. It will ask for signup, do it carefully as the username and password will be  created as per the inputs.
6. After entering the credentials, you will be able to see the Jenkins panel. Click on Manage Jenkins option and then select Install it as Windows Service.
7. After sometime, the jenkins service will be started and you can stop and restart it from system services.
8. To open the system services in window, press Windows+R and type services.msc. Locate the Jenkins services and do the necessary actions like(start/stop/restart) 

