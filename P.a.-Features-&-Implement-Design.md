## ATE high level feature list (Alpha1)
1. Test project management
  1. Thinking time
2. Test suite management
  1. Test case dependency
3. Test case management
  1. Browser type supported: Firefox, Chrome, IE, Safari, Opera, HtmlUnit on Windows and Linux
4. Test reporting
  1. TestNG compatible xml report
5. Test logging
  1. System level log
  2. Application level log
  3. Logback compatible 
6. Test step management
  1. Regular element step
  2. Step set service (Alpha2)
  3. Case type service
  4. Repeat step
  5. Optional step (Conditional Step)
7. Step execution
  1. Browser profile
  2. Multi windows handling
  3. Automatic multi frames handling
  4. 9 element find methods and 2 window find methods. Open interface to extend test object find method
  5. 7 element actions and 2 window actions. Open interface to extend test object action 
8. Test data management
  1. Expected result
  2. User input data
  3. On-the-fly data, for example, repeatStep iteration index
9. Result Comparison
  1. Element existance validation
  2. Page property validation
10. ATE Exceptions
  1. TestDataException
  2. PageValidationException
  3. StepExecutionException
11. Test Configuration and tear down (Alpha2)
12. Mobile app support (Alpha2)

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