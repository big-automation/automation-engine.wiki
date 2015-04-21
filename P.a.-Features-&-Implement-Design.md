## ATE major feature list (Alpha1)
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

* Web browser driver, Selenium 2.0 (WebDriver)
* Mobile app driver, Appium (Alpha2)
* Probalematic2 
* Spring AOP programming
* Log4j/Logback
* TestNG
* Jenkins testNG plugin
* Spring JPA & Hibernate
* Spring Extensible XML authoring
* HSQLDB file database. 
* UnitDB (for data initialization).<br/>
* Smart element finder (AI), TBD
* Java custom annotation
* Maven
* Java Dynamic Compiling
* Capability based interface extension
* PMD coding inspection
* XStream
* Spring general features
* Eclipse jdt null point error handling
* Java code parser