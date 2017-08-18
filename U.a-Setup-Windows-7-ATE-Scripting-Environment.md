Before going through the following steps, please make sure that you know your Windows is 32bits or 64bits system, check the information in properties of my computer.

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE. If you have installed JRE in your computer, please uninstall JRE and reinstall JDK and JRE according to our procedure.**

**Note: When you install JDK, the software also install JRE. Please install JRE in the jre subdirectory of JDK    directory.**

1. Follow this link [Install Java 8 on Windows](http://docs.oracle.com/javase/8/docs/technotes/guides/install/windows_jdk_install.html#CHDEBCCJ) to install Oracle [Java JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html). 
  
2. Execute command 'java -version' and 'javac -version' in command line window to check if the system has set default java to the newly installed Java 8, if not, please set Java environment variable as follows:

* Click on the [computer], select [Properties], [Advanced environmental settings], in the bottom of the pop-up window [Advanced] tab, click [Environment variables].
    
* In the window [Environment Variables], click [System variables], click on [New], set the variable name as  JAVA_HOME, variable value as Java installation path, for example D:\Program Files\Java\jdk1.8.0_144. After click OK, this will add the environment variable JAVA_HOME.
    
* Then find the system variables PATH, select it and click [Edit], and then move the cursor to the top of the variable value, add [%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;] Click OK to save.

* Execute command 'java -version' and 'javac -version' to check if the system has set default java to the newly installed Java 8, if not, please check the system path variables to choose the right path.

3. Download STS 3.9.x RELEASE from [STS(Eclipse executable included)](http://spring.io/tools/sts/all),select the version according to your system.

4. Extract the downloaded STS. By default, browser will download this file into Downloads folder. 

5. Start STS under the folder of extracted STS(for example: sts-bundle\sts-3.9.0.RELEASE) 

6. Download the Maven library from (https://maven.apache.org/download.cgi), After download, extract it under folder, please check the system path variables to set the right path of Maven.

* Click on the [computer], select [Properties], [Advanced environmental settings], in the bottom of the pop-up window [Advanced] tab, click [Environment variables].
    
* In the window [Environment Variables], click [System variables], click on [New], set the variable name as M2_HOME, variable value as Java installation path, for example C:\Program Files\apache-maven-3.5.0. After click OK, this will add the environment variable M2_HOME.
    
* Then find the system variables PATH, select it and click [Edit], and then move the cursor to the top of the variable value, add [%M2_HOME%\bin] Click OK to save.

* Execute command 'mav -version' to check if the system has set maven to the newly installed maven, if not, please check the system path variables to choose the right path.  

7. Now the enviroment has set up, you can import the ATE project from Github or Download the ATE template sample project. NOTE: Depends on the browser that you want to test, the right version template should be downloaded.  

   [ATE Template IE Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_IE.zip?raw=true)

   [ATE Template Firefox Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Firefox.zip?raw=true)

   [ATE Template Chrome Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_chrome.zip?raw=true)

8. Extract the downloaded ATE template sample project.

9. In STS, click 'File->Import->Maven->Existing Maven Projects->Next->Browse->Select folder org.bigtester.ate.core.mavensample under the extracted template folder->Ok->Finish'. (Don't know what's Maven? Forget about it for now.)

10. In STS, click 'Window->Preferences->Java->Installed JREs', click on first available Installed JREs->Edit button->Directory->Choose your JAVA installation folder\jdk1.8.0_Update-Number\jre

11. For testing on IE browser, the following steps needed,
    1. Open IE
    2. Go to Tools -> Internet Options -> Security
    3. Set all zones to the same protected mode, enabled or disabled should not matter.


11. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the browser open and bigtester.com homepage appears, it is a proof of success setup of user scripting environment.

**Note: Enable graphic interface to edit test case. Right click on project->Spring tools->Add spring project nature**