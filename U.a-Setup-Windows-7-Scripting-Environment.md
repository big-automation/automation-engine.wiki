Before going through the following steps, please make sure that you know your Windows is 32bits or 64bits system, by check the information in properties of my computer

## 1. Follow this link [Install Java 7 on Windows](http://docs.oracle.com/javase/7/docs/webnotes/install/windows/jdk-installation-windows.html) to install Oracle Java JDK 7. (ATE runs only with Oracle JDK. Please don't use JRE for ATE.)

## 2.Specific operation configuration of JAVA environment variable as follows:

### a. Click on the [computer], select [Properties], [senior environmental settings], in the bottom of the pop-up window [Advanced] tab, click [Environment variables].

### b. In the window [Environment Variables], click [System variables], click on [New], set the variable name as  JAVA_HOME, variable value as Java installation path, for example D:\Program Files\Java\jdk1.7.0_05. Afert click OK, this will add the environment variable JAVA_HOME.

### c. Then find the system variables PATH, select it and click [Edit], and then move the cursor to the top of the variable value, add [%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;] Click OK to save.

### d. Add another system variable CLASSPATH, the variable value [;.%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar]

## 3. Execute command 'java -version' to check if the system has set default java to the newly installed Java 7, if not, please check the system path variables to choose the right path.

## 4. Download STS 3.6.x RELEASE from [Download STS release (Eclipse executable included)](http://spring.io/tools/sts/all)

## 5. Extract the downloaded STS. By default, browser will download this file into ~/Downloads folder. 

## 6. Start STS under the folder of extracted STS

## 7. Download the startup sample project from [ATE Startup Sample Project](http://bigtester.com)

## 8. Extract the downloaded startup project

## 9. In STS, click 'File->Import->Existing Maven Projects->Browse->ROOT FOLDER OF THE EXTRACTED STARTUP PROJECT->Finish'. Don't know what's Maven? Forget about it for now.

## 10. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the Firefox browser open and bigtester.com homepage appears, it a proof of success setup of user scripting environment.