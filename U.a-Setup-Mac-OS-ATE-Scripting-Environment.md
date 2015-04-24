**Note: ATE runs only with Oracle JDK. Please don't use JRE for ATE.**

**Note: When you install JDK, the software also install JRE. Please install JRE in the jre subdirectory of JDK directory.**

0. To test Safari on Mac, SafariDriver browser extension needs to be manually installed on Safari. Simply download and open the latest copy of [SafariDriver.safariextz version 2.45 currently supported by ATE](http://selenium-release.storage.googleapis.com/2.45/SafariDriver.safariextz) in Safari and click the "install" button. 

1. Restart safari browser. In Safari, click Preferences->Extensions and see if the extension has been correctly installed. 

1. Follow this link [Install Java 7 on Mac](http://docs.oracle.com/javase/7/docs/webnotes/install/mac/mac-jdk.html) to install Oracle [Java JDK 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html). 

4. Download STS 3.6.x RELEASE from [STS(Eclipse executable included)](http://spring.io/tools/sts/all), select the version according to your system.

5. Extract the downloaded STS. By default, browser will download this file into Downloads folder. 

6. Start STS under the folder of extracted STS (should be in subfolder: sts-bundle\sts-3.6.4.RELEASE) 

7. Download the Maven library
  1. On the first time execution, maven is trying to re-sync all the library from the Internet. It take long time to finish. To shorten this process, a pre-compiled and zipped maven ate library, .m2.zip, could be downloaded from this link [ATE Execution Library](https://github.com/bigtester/ate-samples/blob/master/download/.m2.zip?raw=true)
  2. After downloaded the .m2.zip file, extract it under folder, /Users/YOUR_MAC_USERNAME/, Maven will automatically pick up those libraries from local disk instead of downloading them.
  3. This could shorten the Maven sync-up process to less than 10 minutes.

8. Download the Ate template sample project. NOTE: Depends on the browser that you want to test, the right version template should be downloaded. Safari browser needs to install an extension to be testable by Selenium ATE. The step1 and step2 have addressed how to install the extension. 

   [ATE Template Safari Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Mac.zip?raw=true)

   [ATE Template Chrome Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_chrome.zip?raw=true)

   [ATE Template Firefox Sample Project](https://github.com/bigtester/ate-samples/blob/master/download/ateTemplate_Firefox.zip?raw=true)

9. Extract the downloaded ATE template sample project.

10. In STS, click 'File->Import->Maven->Existing Maven Projects->Browse->Root folder of the extracted ATE Template Sample Project->Finish'. (Don't know what's Maven? Forget about it for now.)

11. In STS, click 'Window->Preferences->Java->Installed JREs', click on first available Installed JREs->Edit button->Directory->Choose your Java installation folder\jdk1.7.0_Update-Number\jre

12. After above steps, you got the first executable project in STS. Open the project, find the file pom.xml. Right click on pom.xml->Run As->Maven install. after a while, if the browser open and bigtester.com homepage appears, it is a proof of success setup of user scripting environment.

**Note: Enable graphic interface to edit test case. Right click on project->Spring tools->Add spring project nature**