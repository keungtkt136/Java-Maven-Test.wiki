# Welcome!!

This example is designed to run by utilizing maven and selenium webdriver. Execution require to run a command prompt with administration right and the maven command required to execute the test is listed: 

> mvn -DURL=https://twitter.com clean test process-resources

This project requires an installed maven in the running host machine and consist the components:
•	utilizes TestNG (my preference)
•	uses Cucumber (twitter handle is used as a sample test)
•	framework can add other test types (plain TestNG classes) when needed.
•	uses Surefire plugin
## Tasks
1.	Create a pull request from the git of your choice (VSTS Git or GitHub)
2.	Execute the example via command prompt using the given command from above and ensure it runs smoothly.
3.	Using the example to include the following story
-	Given I am in “ https://at.govt.nz/”
-	When I click “Log in”
-	And login as “John” with password “Doe”
-	Then my login should be rejected with an error message 
4.	Execute the modified and ensure an error free run
5.	Commit the change 
6.	Push changes back to Git.
