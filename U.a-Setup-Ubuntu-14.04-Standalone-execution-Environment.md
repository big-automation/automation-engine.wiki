Before going through the following steps, please make sure that you know your Ubuntu's arch is 32bits or 64bits system, by executing the command 'uname -a' in terminal

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

1. Follow this link [Install Java 7 on Ubuntu 14.04](http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html) to install Oracle Java JDK 7. 

2. Execute command 'java -version' to check if the system has set default java to the newly installed Java 7, if not, please run this command 'sudo update-java-alternatives -s java-7-oracle' to choose the right version.

3. Download ATE standalone execution Java package, according to your system, you can choose 64bits or 32bits:

   [ATE 64bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate64.jar?raw=true)

   [ATE 32bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate32.jar?raw=true)

4. Extract the downloaded ATE package. By default, browser will download this file into ~/Downloads folder. 

5. run standalone execution Java package with test suite under the folder of extracted ATE in command line:
  java -jar ate.jar filename (test suite file name(XML file))
  
6. After above steps, you can see the informantion of ATE standalone execution Java package, if the Firefox browser open and bigtester.com homepage appears, it a proof of success setup of ATE standalone execution Java package.