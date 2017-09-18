Welcome to the QA wiki!

The Cucumber Reference

THE must-read article about cucumber : https://github.com/cucumber/cucumber/wiki/Cucumber-Backgrounder

Gerkin

How to use a "table" in a Scenario ?

Use a "Scenario Outline with Examples"

`Scenario Outline: eating`
  `Given there are <start> cucumbers`
  `When I eat <eat> cucumbers`
  `Then I should have <left> cucumbers`

  `Examples:`
    `| start | eat | left |`
    `|  12   |  5  |  7   |`
    `|  20   |  5  |  15  |`
***

Reference : https://github.com/cucumber/cucumber/wiki/Gherkin

You can also use a normal "scenario"
tbd