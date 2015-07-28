Continuous integration uses Jenkins on an AWS EC2 instance.

Notes on setting up Jenkins on Windows Server 2012:

- Download zip from website, rename to war
- Install Java and run java -jar jenkins.war
- Unblock port 8080 on the firewall
- Unblock port 8080 on AWS security group settings
- Unblock http access on AWS security group settings
- Install Git
- Install Git plugin for Jenkins
- Configure correct path to Git.exe