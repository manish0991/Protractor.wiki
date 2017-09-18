# Welcome to the QA wiki!
### The Cucumber Reference

*THE* must-read article about cucumber : https://github.com/cucumber/cucumber/wiki/Cucumber-Backgrounder

## Gerkin

**How to use a "table" in a Scenario ?**
* Use a "Scenario Outline with Examples"
```
Scenario Outline: eating
  Given there are <start> cucumbers
  When I eat <eat> cucumbers
  Then I should have <left> cucumbers

  Examples:
    | start | eat | left |
    |  12   |  5  |  7   |
    |  20   |  5  |  15  |
```
Reference : https://github.com/cucumber/cucumber/wiki/Gherkin

* You can also use a normal "scenario"

tbd

## Step definition (Ruby)

**Cucumber layer**
 
![cucumber layer](https://cloud.githubusercontent.com/assets/6956436/7238235/cf9a9f1e-e76e-11e4-887e-ac2aeed92f2a.png)

**What's a _good_ step definition ?**
* The matcher is short.
* The matcher handles both positive and negative (true and false) conditions.
* The matcher has at most two value parameters
* The parameter variables are clearly named
* The body is less than ten lines of code
* The body does not call other steps

**How to trap a matcher that hasn't been coded yet ?**
  Use "pending"
```
Given /this step is not implemented yet/ do
    pending "your message goes here"
end
```

**Simple definition step**
- How you trap the right word with the regexp ?
```
Scenario: Quotes surround value elements
  Given some "required" action

# step_definitions
When /some (.*) action/ do |a|
  a => "required"

When /some "(.*)" action/ do |a|
  a => required 
```

**Using function for re-usability**
* NOT re-using step-definition
```
When /“Bob” logs in/ do |user|
  create_new_user_session_for( user )
end
```

```
def create_new_user_session_for( user_in )
  # TODO create proper setter and getter methods for instance variables
  @current_user = User.find_by_username!( user_in ) # ! method raises exception on failure
  @current_session = UserSession.create!(@current_user)  # ! method raises exception on failure
  ...
end
```

**How to have one watcher that handle positive and negative case ?**
```
# product should belong to category
# product should not belong to category
When /product ([^\"]+) should( not)? belong to category ([^\"]+)/i do |product, boolean, category|
```

**How to show debug info in the Console ?**
```
puts "#{x} tip shown"
```

## Cucumber

**How to generate the report when running the test ?**
```
cucumber --format html --out report.html --format pretty
```

**How to run a specific set of task using the tags ?**
```
cucumber --tags @ready 
cucumber --tags @ready --tags @happy_path     #You can use multiple tag

```

**How to run a specific feature file ?**
```
cucumber features/login/login.feature
cucumber features/login/login.feature:46      #Will execute the Spec at line 46 of the file
cucumber features/products_import             #You can also specify just the folder
```

## Git Hub

- Before starting the automation of a feature, create a branch with the jira task number (ie: VEN-3300)
- After you have completed you work, push your branch to github
- Then go in GitHub and create a pull request
- Then assign this pull request to Marco.
- Then Marco will merge the branch to the Master

TODO : Add images of Github for the pull request !
