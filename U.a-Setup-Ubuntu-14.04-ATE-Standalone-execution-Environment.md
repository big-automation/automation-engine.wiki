Before going through the following steps, please make sure that you know your Ubuntu's arch is 32bits or 64bits system, by executing the command 'uname -a' in terminal

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

**Note: If you have setup your ATE scripting environment on the same computer, you can skip the step 1 and step 2. **

1. Follow this link [Install Java 7 on Ubuntu 14.04](http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html) to install Oracle Java JDK 7. 

2. Execute command 'java -version' to check if the system has set default java to the newly installed Java 7, if not, please run this command 'sudo update-java-alternatives -s java-7-oracle' to choose the right version.

3. Download ATE standalone execution Java package, according to your system, you can choose 64bits or 32bits:

   [ATE 64bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate64.jar?raw=true)

   [ATE 32bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate32.jar?raw=true)

4. Extract the downloaded ATE standalone execution Java package. By default, browser will download this file into ~/Downloads folder. 

6. Copy the downloaded ATE standalone execution Java package ate.jar into the parent folder of your script folder. ate.jar now is the sibling of your xml script folder. And it is also the sibling folder of 'browserdriver' folder under your project folder

6. Run the following command 
  
  java -jar ate32.jar ATE_XML_SCRIPT_FOLDER/testproject.xml
  
  or

  java -jar ate64.jar ATE_XML_SCRIPT_FOLDER/testproject.xml

7. After above steps, you can see the informantion of ATE standalone execution Java package, if the browser open and bigtester.com homepage appears, it a proof of success setup of ATE standalone execution Java package.

   NOTE: depending on the browser you have set in script and available browser on your system, ate will start corresponding browser to run the test. 