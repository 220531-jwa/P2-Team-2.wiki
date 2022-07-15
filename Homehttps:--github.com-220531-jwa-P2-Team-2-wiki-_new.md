# Day 2: July 7

### Yesterday: 
- Defined MVPs and Stretch Goals, user stories 
- General Project setup (Maven project, kanban, etc.)

### Today: 
- Possible further setup
- Create Test Plan
- Cucumber Feature Files
- Test Cases

### Roadblocks: 
- What is test plan???????????????????????
- At what point in the BDD process does the database come in?


# Day 3: July 8

### Yesterday: 
- Worked on Test Plan, Database Schema, Site Map.
- Made two feature files and worked on more.

### Today: 
- More feature files.
- Start making unit tests.
- Spruce up the test plan.

### Roadblocks: 
- We are still not too sure on the test-driven work-flow.


# Day 4: July 11

### Kevin:
   - Yesterday: Reviewed some changes.
   - Today: Begin development, keep adding tests as we go.
   - Roadblocks: Not enough test coverage yet, but TDD was beneficial for planning development.

### Jude:
   - Yesterday: Created skeleton classes for User Service, UserDAO, User model, as well as the ConnectionUtility. 
   - Today: Start actually running tests, and thus write the code that the tests need to run. 
   - Roadblocks: Still feel kind of directionless, not sure if I am doing things in the correct order.

### Evan:
   - Yesterday: Created Skeleton classes and tests for our Builds object.  
   - Today: More tests, implementation for tests.
   - Roadblocks: Feel like we need more test coverage.

### Mohamed:
   - Yesterday: Reviewed our ongoing changes.  
   - Today: Tests.
   - Roadblocks: None!

# Day 5: July 12

### Kevin:
   - Yesterday: Began Part Search Implementation, some DAO methods
   - Today: Part Search Testing
   - Roadblocks: Lots of refactoring as the project progresses

### Jude:
   - Yesterday:  Finished implementing the Cucumber/Selenium tests for logins. This required some HTML and JS too.
   - Today:      Added more to the HTML beyond the login page, finished the test for create account. Did some work on implementing CreateBuild feature                                             
   - Roadblocks: My own lack of energy.

### Evan:
   - Yesterday: Added base implementation to Build service and DAO classes.
   - Today: Add more implementation to Build layers as work on CreateBuild feature.
   - Roadblocks: None.

### Mohamed:
   - Yesterday: None.
   - Today: Finishing up test case documenting.
   - Roadblocks: None.

# Day 6: July 13

### Kevin:
   - Yesterday: Finished Part Feature, PartDAO, PartService.
   - Today: PartService Junit tests, PartSerch frontend.
   - Roadblocks: Roadblocks: Limited/no integration yet.


### Jude:
   - Yesterday: Finished most of the Login/Create Account functionality; Started to sketch out the home-page's JS function to populate table of user's                    builds 
   - Today: Finish up homepage JS functionality of fetching the user's builds on login.                                                   
   - Roadblocks: Making sure my code matches up my team's when writing different parts that build off each other.

### Evan:
   - Yesterday: Started working on frontend for CreateBuild feature
   - Today: Try to finish CreateBuild feature (and pass tests)
   - Roadblocks: None

### Mohamed:
   - Yesterday: Test case document.
   - Today: Finish Test case document, some backend.
   - Roadblocks: Merge conflicts.


# Day 7: July 14

### Kevin:
   - Yesterday: Mashup of a few different sections
   - Today: Finish Part backend including tests, hopefully more as time is getting low
   - Roadblocks: Not focusing as much as I need to be

### Jude:
   - Yesterday: Started work on front-end of Part Search feature (html, js, javalin-endpoints and controller layer).
                Begun some peer-review of Parts tests (which I did not code).
   - Today: Will need to explore the exact results of sending empty or 'null' query params to controller, to get the search method(s) working safely.          
   - Roadblocks: Integrating the work of multiple team members in a way that doesn't overwrite or accidentally reinvent wheels.

### Evan:
   - Yesterday: Did some more work on JS for CreateBuild feature and helped Mohamed with setting up his project
   - Today: Try to finish CreateBuild feature
   - Roadblocks: Helping others too much :)

### Mohamed:
   - Yesterday: Creating a method for userbuilds
   - Today: Finishing up the method
   - Roadblocks: How to execute the method

# Day 8: July 15

### Kevin:
   - Yesterday: Peer Reviews 
   - Today: editBuild page & script
   - Roadblocks: running low on time

### Jude:
   - Yesterday: Finishing touches on many different features.
   - Today:     Get MVP working, work on slideshow thing. Make an attempt on the webhosting.
   - Roadblocks:
* *  Strange Github issues where old problems reappear (file name case changes being reverted)
                
* *   Some Cucumber tests refuse to work for reasons we do not understand; the links they click are the same as in other tests that work.


### Evan:
   - Yesterday: Finished implementation of CreateBuild feature and worked on fixing selenium test
   - Today: Finish fixing test, work on presentation, testing docs, and logging, then maybe attempt webhosting
   - Roadblocks: Selenium test for CreateBuild is bugging out

### Mohamed:
   - Yesterday: Method for getOtherUserBuilds
   - Today: Adding more stuff to the service and adding a DAO Layer
   - Roadblocks: None so far