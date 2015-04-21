## ATE high level feature list (Alpha1)
1. Multi browser on test case level
2. Multi windows handling
3. Multi frame handling, Frame is automatically handled. No User intervention needed for multi frame handling.
4. Selenium 8 element find methods and 2 window find methods.
5. 6 element actions and 2 window actions
6. Test project management
7. Test suite management
3) Test Data
4) Test Report
5) Test Log
6) Test Cases
7) Test Steps 
8) Test Configuration and tear down
9) Test Services (Test Step Sets)
10) Conditional Steps/Services 
11) Loop-able Steps/Services
12) Exception Handling
13) Assertion

***

## The following technologies (libraries) are used to build the ATE features.

* Web Browser interfacing, Selenium
* Exception and Error handling, Probalematic2 and Spring AOP programming
* Low level Logging, Log4j/Logback, Spring AOP programming
* Test Suite and Tests Management, TestNG
* Test Reporting, TestNG xml report and Jenkins testNG plugin, ITestResult Hacking
* Test case bean creation error handling, TBD
* Screenshot on failed test case in report, Probalematic2 (Not done yet.)
* ATE itself's unit testing, TestNG, google Mock
* Plugin feature, plugin of new data type (sys config data), elementfinder and action - https://code.google.com/p/jspf/, TBD
* Test case retry feature, TestNG, TBD
* I18N, constant and properties, ate.constant package
* Test data management, Spring JPA, HSQLDB file database. Hibernate table mapping, UnitDB (for data initialization).<br/>
    1. Test Input Data is in db table ElementInputData <br/>
    2. Test Expected Result Data is in db table StepExpectedResult <br/>
    3. Test Execution Result is stored in TestNG object ITestResult and further printed in testNG xml report
    4. pageckage org.bigtester.ate.model.asserter has all the asserter classes will be used by test step to create test result
* Smart element finder, TBD
* Loop handling, TBD
* Assertion, TestNG assert, TBD