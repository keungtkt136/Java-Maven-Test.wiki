# Welcome to the Qual IT Practical Assessment Session

## Assessment - Brief

This Session of the Practical Assessment uses Java/Maven/Selenium to evaluate your ability with
the following:

- Taking an existing automation  framework and applying it to a new situation
- Adding BDD / Cucumber test to an existing framework
- using your experience with Java + Maven + Selenium Webdriver  
- using good practice approaches to test automation (e.g. code conventions, DAMP/DRY coding, etc)

You should complete the list of tasks below.
You may confirm requirements or clarify your understanding with your facilitator.

## Tasks

1. Login to the VM **"DEV-EXAM"**
2. Create a folder with your name in **"C:\EPP - Assessment 2020"**
3. Fork & clone this repository (please use the supplied GitHub credentials).
4. Clone the existing code from GitHub to the folder created in the step above. (But if you choose to work on workspace of your choice, <i><u>**ensure** 
   </u></i> that you move all your work over to your folder <i>**after**</i> finishing the task)
5. Run the framework via command prompt and confirm it runs smoothly (mvn command supplied below).
6. <u>_**Re-purpose**_</u> this framework and build a smoke test automation suite which includes just tests for the following story:
      * Given I am in "https://at.govt.nz/"
      * When I click 'Log in' 
      * And login as “John” with password “Doe”
      * Then my login should be rejected with an error message
7. Execute the modified suite and ensure an error free run
8. Ensure that your suite follows a **page object pattern**
9. Commit the change as though you were working as part of a larger team
10. Finally push changes back to Git
11. Create a Pull Request for your changes back to this repository


## About this Framework 

This Cucumber/Selenium Webdriver/Maven framework is designed to be run from within Eclipse or IntelliJ.  Test execution is
performed from the command prompt using the following maven command:
* `mvn clean test process-resources`

You can also set up a Eclipse or Intellij Maven run configuration with the parameters above - it's up to you.  If you want to run the cucumber features within Eclipse you will need to install both the Cucumber and TestNG Plugin from the Eclipse Marketplace.

## Framework pre-requisites 

Don't worry about this if you are taking the assessment, the VM supplied will meet these
- for Eclipse use C:\eclipse\eclipse.exe
- for Intellij use C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2020.2\bin\idea64.exe

This project requires the following:
- Eclipse (latest) or 
- Intellij (latest)
- Eclipse TestNG plugin (if executing via Eclipse) or
- Intellij TestNG plugin (if executing via Intellij)
- JDK 8+
- Maven 3.5+
- Chrome
- Git client (or use Eclipse built-in GIT integration)