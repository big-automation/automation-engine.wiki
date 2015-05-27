Before going through the following steps, please make sure that you know your Windows is 32bits or 64bits system, check the information in properties of my computer.

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE. If you have installed JRE in your computer, please uninstall JRE and reinstall JDK and JRE according to our procedure.**

**Note: When you install JDK, the software also install JRE. Please install JRE in the jre subdirectory of JDK    directory.**

1. Follow this link [Install Java 7 on Windows](http://docs.oracle.com/javase/7/docs/webnotes/install/windows/jdk-installation-windows.html) to install Oracle [Java JDK 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html). Note: to download JDK7, please click this link [JDK7 download link] (http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
  
2. Execute command 'java -version' and 'javac -version' in command line window to check if the system has set default java to the newly installed Java 7, if not, please check the system path variables to choose the right path.

3. Download STS 3.6.x RELEASE from [STS(Eclipse executable included)](http://spring.io/tools/sts/all),select the version according to your system.

4. Extract the downloaded STS. By default, browser will download this file into Downloads folder. 

5. Start STS under the folder of extracted STS(for example: sts-bundle\sts-3.6.4.RELEASE) 

6. Download the Maven library
  1. On the first time execution, maven is trying to re-sync all the library from the Internet. It take long time to finish. To shorten this process, a pre-compiled and zipped maven ate library, .m2.zip, could be downloaded from this link [ATE Execution Library](https://github.com/bigtester/ate-samples/blob/master/download/.m2.zip?raw=true)
  2. After downloaded the .m2.zip file, extract it under folder, On Windows 7 and Vista c:\Users\<username> and on XP it is c:\Documents and Settings\<username>\, Maven will automatically pick up those libraries from local disk instead of downloading them.
  3. This could shorten the Maven sync-up process to less than 10 minutes.

7. Download the ATE template sample project. NOTE: Depends on the browser that you want to test, the right version template should be downloaded.  

   [ATE Template IE Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_IE.zip?raw=true)

   [ATE Template Firefox Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Firefox.zip?raw=true)

   [ATE Template Chrome Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_chrome.zip?raw=true)

8. Extract the downloaded ATE template sample project.

9. In STS, click 'File->Import->Maven->Existing Maven Projects->Next->Browse->Select folder org.bigtester.ate.core.mavensample under the extracted template folder->Ok->Finish'. (Don't know what's Maven? Forget about it for now.)

10. In STS, click 'Window->Preferences->Java->Installed JREs', click on first available Installed JREs->Edit button->Directory->Choose your JAVA installation folder\jdk1.7.0_Update-Number\jre

11. For testing on IE browser, the following steps needed,
    1. Open IE
    2. Go to Tools -> Internet Options -> Security
    3. Set all zones to the same protected mode, enabled or disabled should not matter.


11. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the browser open and bigtester.com homepage appears, it is a proof of success setup of user scripting environment.

**Note: Enable graphic interface to edit test case. Right click on project->Spring tools->Add spring project nature**