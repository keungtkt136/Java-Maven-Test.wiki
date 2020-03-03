# Welcome to the Qual IT Practical Exam Session 2 

## Exam Session 2 - Brief

Session 2 of the Practical Exam uses Java/Maven/Selenium to evaluate your ability with
the following:

- Taking an existing automation  framework and applying it to a new situation
- Adding BDD / Cucumber test to an existing framework
- using your experience with Java + Maven + Selenium Webdriver  
- using good practice approaches to test automation (e.g. code conventions, DAMP/DRY coding, etc)

You should complete the list of tasks below.
You may confirm requirements or clarify your understanding with you exam
facilitator (they won't give you the answers though).

## Tasks

1. Fork & clone this repository (please use the supplied GitHub credentials)
2. Run the framework via command prompt and confirm it runs smoothly (mvn command supplied below).
3. Re-purpose this framework and build a smoke test automation suite which includes just tests for the following story:
    
      * Given I am in the twitter home page
      * And login as "johndoe310718@yahoo.com" with password "testaccount#1"
      * Then I should land on my personal landing page "John Doe"

4. Add the following feature after "Then" and create step definitions accordingly.

    *  And I verify profile ID "@JohnDoe07901945"
    *  And I logout from twitter account

5. Execute the modified suite and ensure an error free run
6. Ensure that your suite follows a page object pattern
7. Commit the change as though you were working as part of a larger team
8. Finally push changes back to Git
9. Create a Pull Request for your changes back to this repository

## About this Framework 

This Cucumber/Selenium Webdriver/Maven framework is designed to be run from within Eclipse or IntelliJ.  Test execution is
performed from the command prompt using the following maven command:
* mvn -DURL=[https://twitter.com/](https://twitter.com/) clean test process-resources

You can also set up a Eclipse Maven run configuration with the parameters above - it's up to you.  If you want to run the cucumber features within Eclipse you will need to install both the Cucumber and TestNG Plugin from the Eclipse Marketplace.

## Framework pre-requisites 

Don't worry about this if you are taking the exam, the VM supplied will meet these
- for Eclipse use C:\java-photon\eclipse\eclipse.exe

This project requires the following:
- Eclipse (latest) 
- Eclipse TestNG plugin (if executing via Eclipse)
- JDK 8+
- Maven 3.5+
- Chrome
- Git client (or use Eclipse built-in GIT integration)