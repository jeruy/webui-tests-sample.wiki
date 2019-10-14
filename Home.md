Hello World~! This repo is to host my sample code for my [gig](https://www.fiverr.com/share/oDZ7V) in fiverr. This sample test code is how I implement web UI test automation using Selenium, .Net Core and xUnit. Feel free to clone this repo and extend the tests for your own testing requirements.

There are 10 sample tests that I automate to test GitHub's registration/join page. The tests are :

 1. ```Should_Be_Able_To_View_SignUp_LinkButton_On_HomePage```
 2. ```Should_Be_Able_To_Go_To_SignUpPage_From_HomePage```
 3. ```Should_Disabled_Next_Button_When_SignUp_Form_Is_Empty```
 4. ```Should_Be_Able_To_Enter_Valid_Username(validUsername: "ValidusernameAutomationTest123")```
 5. ```Should_Be_Able_To_Enter_Valid_Username(validUsername: "Validusername-AutomationTest123")```
 6. ```Should_Be_Able_To_Enter_Valid_Username(validUsername: "123Validusername-AutomationTest123")```
 7. ```Should_Display_Error_Validation_Message_When_Invalid_Username_Is_Entered(invalidUsername: "~!@#$%^&*(")```
 8. ```Should_Display_Error_Validation_Message_When_Invalid_Username_Is_Entered(invalidUsername: "!@#$%Invalidusername-AutomationTest")```
 9. ```Should_Display_Error_Validation_Message_When_Invalid_Username_Is_Entered(invalidUsername: "Invalidusername-AutomationTest123!@#$%")```
 10. ```Should_Display_Error_Validation_Message_When_Username_Is_Exceed_Max_Length```
 
 ![alt text](https://github.com/jeruy/webui-tests-sample/blob/master/docs/img/TestExplorer.PNG)

The test methods are using extensible steps class and follow [fluent interface](https://martinfowler.com/bliki/FluentInterface.html) and applying [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) style [Given-When-Then](https://martinfowler.com/bliki/GivenWhenThen.html) convention to increase tests readability.  

The selenium pages in this project are following [Page Object Model](https://www.pluralsight.com/guides/getting-started-with-page-object-pattern-for-your-selenium-tests) design pattern : 

**Advantages of POM model:**

-   **Reusability:**  We can reuse the page class if required in different test cases which means we don’t need to write code for identifying the web elements and methods to interact with them for every test case.
-   **Maintainability:**  Test case and page class are different from each other which means we can easily update the code if any new web element is added or existing one updated.
-   **Readability:**  Page code is separated form test code which helps to improve code readability.

 ![alt text](https://github.com/jeruy/webui-tests-sample/blob/master/docs/img/SampleTestMethods.PNG)

