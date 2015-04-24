Before going through the following steps, please make sure that you know your Ubuntu's arch is 32bits or 64bits system, by executing the command 'uname -a' in terminal

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

1. Follow this link [Install Java 7 on Ubuntu 14.04](http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html) to install Oracle Java JDK 7. 

2. Execute command 'java -version' to check if the system has set default java to the newly installed Java 7, if not, please run this command 'sudo update-java-alternatives -s java-7-oracle' to choose the right version.
