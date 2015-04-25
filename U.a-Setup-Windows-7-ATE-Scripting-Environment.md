Before going through the following steps, please make sure that you know your Windows is 32bits or 64bits system, check the information in properties of my computer.

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

**Note: When you install JDK, the software also install JRE. Please install JRE in the jre subdirectory of JDK    directory.**

1. Follow this link [Install Java 7 on Windows](http://docs.oracle.com/javase/7/docs/webnotes/install/windows/jdk-installation-windows.html) to install Oracle [Java JDK 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html). 

2. Set Java environment variable as follows:
  
  1. Click on the [computer], select [Properties], [Advanced environmental settings], in the bottom of the pop-up window [Advanced] tab, click [Environment variables].
  
  2. In the window [Environment Variables], click [System variables], click on [New], set the variable name as  JAVA_HOME, variable value as Java installation path, for example D:\Program Files\Java\jdk1.7.0_76. After click OK, this will add the environment variable JAVA_HOME.
  
  3. Then find the system variables PATH, select it and click [Edit], and then move the cursor to the top of the variable value, add [%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;], Click OK to save.
  
  4. Add another system variable CLASSPATH, the variable value [.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar]

3. Execute command 'java -version' and 'javac -version' in command line window to check if the system has set default java to the newly installed Java 7, if not, please check the system path variables to choose the right path.

4. Download STS 3.6.x RELEASE from [STS(Eclipse executable included)](http://spring.io/tools/sts/all),select the version according to your system.

5. Extract the downloaded STS. By default, browser will download this file into Downloads folder. 

6. Start STS under the folder of extracted STS(for example: sts-bundle\sts-3.6.4.RELEASE) 

7. Download the Maven library
  1. On the first time execution, maven is trying to re-sync all the library from the Internet. It take long time to finish. To shorten this process, a pre-compiled and zipped maven ate library, .m2.zip, could be downloaded from this link [ATE Execution Library](https://github.com/bigtester/ate-samples/blob/master/download/.m2.zip?raw=true)
  2. After downloaded the .m2.zip file, extract it under folder, On Windows 7 and Vista c:\Users\<username> and on XP it is c:\Documents and Settings\<username>\, Maven will automatically pick up those libraries from local disk instead of downloading them.
  3. This could shorten the Maven sync-up process to less than 10 minutes.

8. Download the ATE template sample project. NOTE: Depends on the browser that you want to test, the right version template should be downloaded.  

   [ATE Template IE Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_IE.zip?raw=true)

   [ATE Template Firefox Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Firefox.zip?raw=true)

   [ATE Template Chrome Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_chrome.zip?raw=true)

9. Extract the downloaded ATE template sample project.

10. In STS, click 'File->Import->Maven->Existing Maven Projects->Browse->Root folder of the extracted ATE Template Sample Project->Finish'. (Don't know what's Maven? Forget about it for now.)

11. In STS, click 'Window->Preferences->Java->Installed JREs', click on first available Installed JREs->Edit button->Directory->Choose your JAVA installation folder\jdk1.7.0_Update-Number\jre

12. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the browser open and bigtester.com homepage appears, it is a proof of success setup of user scripting environment.

**Note: Enable graphic interface to edit test case. Right click on project->Spring tools->Add spring project nature**