Before going through the following steps, please make sure that you know your Ubuntu's arch is 32bits or 64bits system, by executing the command 'uname -a' in terminal

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

1. Follow this link [Install Java 7 on Ubuntu 14.04](http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html) to install Oracle Java JDK 7. 

2. Execute command 'java -version' to check if the system has set default java to the newly installed Java 7, if not, please run this command 'sudo update-java-alternatives -s java-7-oracle' to choose the right version.

3. Download STS 3.9.x RELEASE from [STS(Eclipse executable included)](http://spring.io/tools/sts/all),select the version according to your system.

4. Extract the downloaded STS. By default, browser will download this file into ~/Downloads folder. Command to extract the downloaded file is 'tar -xvf spring-tool-suite-3.6.4.RELEASE-e4.4.2-linux-gtk-x86_64.tar.gz' for the downloaded file in this intruction.

5. Start STS by run command './STS' under the folder of extracted STS

6. Download the Maven library
 1. On the first time execution, maven is trying to re-sync all the library from the Internet. It take long time to finish. To shorten this process, a pre-compiled and zipped maven ate library, .m2.zip, could be downloaded from this link [ATE Execution Library](https://github.com/bigtester/ate-samples/blob/master/download/.m2.zip?raw=true)
 2. After downloaded the .m2.zip file, extract it under folder, On Windows 7 and Vista c:\Users\<username> and on XP it is c:\Documents and Settings\<username>\, Maven will automatically pick up those libraries from local disk instead of downloading them.
 3. This could shorten the Maven sync-up process to less than 10 minutes.

7. Download the ATE template sample project. NOTE: Depends on the browser that you want to test, the right version template should be downloaded.  

   [ATE Template Firefox Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Firefox.zip?raw=true)

   [ATE Template Chrome Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_chrome.zip?raw=true)
   
8. Extract the downloaded ATE template sample project

9. In STS, click 'File->Import->Maven->Existing Maven Projects->Browse->Root folder of the extracted ATE Template PROJECT->Finish'. (Don't know what's Maven? Forget about it for now.)

10. In STS, click 'Window->Preferences->Java->Installed JREs', click on first available Installed JREs->Edit button->Directory->Choose your Java installation folder\jdk1.7.0_UPDATE_NUMBER\jre

11. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the browser open and bigtester.com homepage appears, it is a proof of success setup of user scripting environment.  

  **Note: Enable graphic interface to edit test case. Right click on project->Spring tools->Add spring project nature**