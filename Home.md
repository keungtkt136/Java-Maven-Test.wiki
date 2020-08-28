# Welcome to the Qual IT Practical Assessment Session

## Assessment - Brief

This Session of the Practical Assessment uses Java/Maven/Selenium to evaluate your ability with
the following:

- Taking an existing automation  framework and applying it to a new situation
- Adding BDD / Cucumber test to an existing framework
- using your experience with Java + Maven + Selenium Webdriver  
- using good practice approaches to test automation (e.g. code conventions, DAMP/DRY coding, etc)

You should complete the list of tasks below.
You may confirm requirements or clarify your understanding with your facilitator

## Tasks

1. Fork & clone this repository (please use the supplied GitHub credentials)
2. Run the framework via command prompt and confirm it runs smoothly (mvn command supplied below).
3. Re-purpose this framework and build a smoke test automation suite which includes just tests for the following story:
      * Given I am in “https://at.govt.nz/”
      * When I click 'Log in'
      * And login as “John” with password “Doe”
      * Then my login should be rejected with an error message
4. Execute the modified suite and ensure an error free run
5. Ensure that your suite follows a page object pattern
6. Commit the change as though you were working as part of a larger team
7. Finally push changes back to Git
8. Create a Pull Request for your changes back to this repository

## About this Framework 

This Cucumber/Selenium Webdriver/Maven framework is designed to be run from within Eclipse or IntelliJ.  Test execution is
performed from the command prompt using the following maven command:
* mvn clean test process-resources

You can also set up a Eclipse or Intellij Maven run configuration with the parameters above - it's up to you.  If you want to run the cucumber features within Eclipse you will need to install both the Cucumber and TestNG Plugin from the Eclipse Marketplace.

## Framework pre-requisites 

Don't worry about this if you are taking the assessment, the VM supplied will meet these
- for Eclipse use C:\Eclipse\eclipse\eclipse.exe
- for Intellij use C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2020.2\bin\idea64.exe

This project requires the following:
- Eclipse (latest) or 
- Intellij (latest)
- Eclipse TestNG plugin (if executing via Eclipse)
- Intellij TestNG plugin (if executing via Intellij)
- JDK 8+
- Maven 3.5+
- Chrome
- Git client (or use Eclipse built-in GIT integration)