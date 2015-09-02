## ATE major feature list (Beta1)
1. Test Management
    1. Test project management
        1. Thinking time
    2. Test suite management
        1. Test case dependency
    3. Test case management
        1. Browser type supported: Firefox, Chrome on Windows, Mac and Linux. Safari on Mac. IE on Windows. Plus, HtmlUnit OS independent. Opera is supposed to work, but not fully tested yet.
2. Report/Log
    1. Test reporting
        1. TestNG compatible xml report
    2. Test logging
        1. System level log
        2. Application level log
        3. Logback compatible 
3. Test Execution
  1. Test step management
     a. Regular element step
     b. Step set service
     c. Case type service
     d. Repeat step
  2. Optional step (Conditional Step)
  3. Java Coded Step
  4. Step execution
     a. Browser profile
     b. Multi windows handling
     c. Automatic multi frames handling
     d. 9 element find methods and 2 window find methods. Open interface to extend test object find method
     e. 7 element actions and 2 window actions. Open interface to extend test object action 
  5. Result Comparison
     a. Element existance validation
     b. Page property validation
  6. Multiple browser support
     a. Firefox (Windows, Mac and Linux)
     b. Chrome (Windows, Mac and Linux)
     c. IE (Windows, IE8,IE9,IE10,IE11)
     d. Opera (Windows, Mac and Linux, Chromium-based versions starting from version 26)
     e. HtmlUnit 
     f. alert dialog
     g. cookies
     h. PhatomJS (Beta1)

4. Test data management
  1. Expected result
  2. User input data
  3. On-the-fly data, for example, repeatStep iteration index
5. ATE Exceptions
  1. TestDataException
  2. PageValidationException
  3. StepExecutionException
6. Test Configuration and tear down (Alpha2)
7. Mobile app support (Alpha2)

***