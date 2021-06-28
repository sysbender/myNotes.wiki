
# reference 
* Certified Jenkins Engineer
 https://www.cloudbees.com/sites/default/files/cje-study-guide-2017.pdf
* study notes - http://www.selikoff.net/wp-content/uploads/2016/02/Study-Notes.docx
* https://muralibala.gitbooks.io/cloudbees-certified-jenkins-engineer-2017/content/references.html
* 
* jenkins as code - https://github.com/devtail/jenkins-as-code
* windows 
https://dev.solita.fi/episerver/2017/11/21/Installing-Jenkins-with-PowerShell-DSC.html
https://dscottraynsford.wordpress.com/2016/04/14/install-jenkins-on-windows-server-core-part-1/


#  what is jenkins

Hudson
* what is  
1. - CI - continuous integration -  Develop, test
1. CD - continuous delivery - CI + stage + manual deployment
1. Continuous deployment - all automatically
* setup - prerequisite , install , start, accessing
* configure 
* SCM - git, maven, 
* distribute

software life cycle 
* build
* testing ,  notification , reporting
* code analysis
* deployment




# setup Jenkins
## install Jenkins
JDK
Web Server

on ubuntu
* become root - sudo –i 
* add the Jenkins key to apt-get - wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -
* add an entry to the sources list - echo "deb http://pkg.jenkins-ci.org/debian binary/" | tee -a /etc/apt/sources.list
* install Java JDK 8.  add the Java 8 repository first - add-apt-repository ppa:webupd8team/java -y
1. apt-get update
1. apt-get install oracle-java8-installer -y
* install Jenkins -
1. apt-get install jenkins –y 
* reach Jenkins on the standard HTTP port 80 instead of needing to type 8080 everytime using IP Tables.  
1. iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
apt-get install iptables-persistent –y

## start jenkins
* command
* service


# configure jobs
## create free style project
* pull git repo
## trigger job automatically : 
* poll scm, 
* webhook - build when a change is pushed to github
1. install github plugin
1. configure system > Github servers > convert login to token > 
* send email notification

## multiple node
# plugins



