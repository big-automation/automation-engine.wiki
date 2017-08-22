Before going through the following steps, please make sure that you know your Windows is 32bits or 64bits system, check the information in properties of my computer

**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

**Note: When you install JDK, the software also install JRE. Please install JRE in the jre subdirectory of JDK    directory.**

**Note: If you have setup your ATE scripting environment on the same computer, you can skip the step 1, step 2 and step 3.**

1. Follow this link [Install Java 8 on Windows](http://docs.oracle.com/javase/8/docs/technotes/guides/install/windows_jdk_install.html#CHDEBCCJ) to install Oracle Java JDK 8. (ATE runs only with Oracle JDK. Please don't use JRE for ATE.)

2. Set Java environment variable as follows:

  i. Click on the [computer], select [Properties], [Advanced environmental settings], in the bottom of the pop-up window [Advanced] tab, click [Environment variables].
  
  ii. In the window [Environment Variables], click [System variables], click on [New], set the variable name as  JAVA_HOME, variable value as Java installation path, for example D:\Program Files\Java\jdk1.8.0_144. After click OK, this will add the environment variable JAVA_HOME.
  
  iii. Then find the system variables PATH, select it and click [Edit], and then move the cursor to the top of the variable value, add [%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;] Click OK to save.
  
  iiii. Add another system variable CLASSPATH, the variable value [.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar]

3. Execute command 'java -version' and 'javac -version' to check if the system has set default java to the newly installed Java 7, if not, please check the system path variables to choose the right path.

4. Download ATE standalone execution Java package, according to your system, you can choose 64bits or 32bits:

   [ATE 64bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate64.jar?raw=true)

   [ATE 32bits standalone execution Java package](https://github.com/bigtester/ate-samples/blob/master/download/ate32.jar?raw=true)

5. Extract the downloaded ATE standalone execution Java package. By default, browser will download this file into ~/Downloads folder. 

6. Copy the downloaded ATE standalone execution Java package ate.jar into the parent folder of your script folder. ate.jar now is the sibling of your xml script folder. And it is also the sibling folder of 'browserdriver' folder under your project folder

6. Run the following command 
  
  java -jar ate32.jar ATE_XML_SCRIPT_FOLDER/testproject.xml
  
  or

  java -jar ate64.jar ATE_XML_SCRIPT_FOLDER/testproject.xml

7. For testing on IE browser, the following steps needed,
    1. Open IE
    2. Go to Tools -> Internet Options -> Security
    3. Set all zones to the same protected mode, enabled or disabled should not matter.

7. After above steps, you can see the informantion of ATE standalone execution Java package, if the browser open and bigtester.com homepage appears, it a proof of success setup of ATE standalone execution Java package.

**Note: depending on the browser you have set in script and available browser on your system, ate will start corresponding browser to run the test.** 