## ATE major feature list (Beta1)
1. Test Management
    1. Priority and Severity
    1. Test project management
        1. Thinking time
    2. Test suite management
        1. Test case dependency
    3. Test case management
        1. Browser type supported: Firefox, Chrome on Windows, Mac and Linux. Safari on Mac. IE on Windows. Plus, HtmlUnit OS independent. Opera is supposed to work, but not fully tested yet.
        2. Remote Drivers in Grid
        3. SauceLabs cloud drivers
2. Report/Log

    1. Test reporting
        1. Test project report with step level granularity 
        2. File based report with step level granularity
    2. Test logging
        1. System level log
        2. Application level log
 
3. Test Execution

    1. Test step management
        1. Regular element step
        2. Step set service
        3. Case type service
        4. Repeat step
        5. Optional step (Conditional Step)
        6. Java Coded Step
    4. Step execution
        1. Browser profile
        2. Multi windows handling
        3. Automatic multi frames handling
        4. 9 element find methods and 2 window find methods. Open interface to extend test object find method
        5. 7 element actions and 2 window actions. Open interface to extend test object action 
    5. Result Comparison
        1. Element existence validation
        2. Page property validation
    6. Multiple browser support on project and test case levels
        1. Firefox (Windows, Mac and Linux)
        2. Chrome (Windows, Mac and Linux)
        3. IE (Windows, IE8,IE9,IE10,IE11)
        4. Opera (Windows, Mac and Linux, Chromium-based versions starting from version 26)
        5. HtmlUnit 
        6. alert dialog
        7. cookies
        8. PhatomJS

4. Test data management
    1. Expected result
    2. User input data
    3. On-the-fly data

5. Integration with native application automation api, Robot, AutoIt, Sikuli

5. ATE Exceptions
    1. TestDataException
    2. PageValidationException
    3. StepExecutionException
6. Test Configuration (Ongoing)
7. Mobile app support (Alpha phase)
8. CICD integration (Tested on Jenkins)
9. Cucumber Integration
10. Tear down
***