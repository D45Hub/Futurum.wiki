# 1 Use-Case Name
Manual Resource Generation

## 1.1 Brief Description
Some resources allow the possibility of manual resource generation. These resources have a dedicated screen where the user can generate these resources manually by tapping of the screen of the phone.

Inside this screen there is a basic scenery displayed with the current amount of that resources the user currently has. 

When the user taps on the screen some animations corresponding the production of that resource will be displayed and a set amount of resources dependent of the total game progress will be awarded to the user for each tap on the screen.

# 2 Flow of Events
## 2.1 Basic Flow
- User clicks on the button (Harvest button) which leads to the manual resource generation view.
- User taps on the screen as long as he/she wants to generate more resources.
- User exits this view by pressing a dedicated "back" button.

### 2.1.1 Activity Diagram
![Diagram](https://drive.google.com/uc?export=view&id=1tERbCgX-Vap1Z6W9rVszEaEjIyRelgUK)

### 2.1.2 Mock-up
![Basic Mockup](https://drive.google.com/uc?export=view&id=1IcXtg5dP2rN0BSIPdDMafjeHdFRWgl2V)

![Production](https://drive.google.com/uc?export=view&id=1THXRpmKoeaTvWPJYMfF7IOtagEZmJ8iP)

### 2.1.3 Narrative

The newest state of this feature file can be found [here](https://github.com/D45Hub/Futurum/blob/features/app/src/androidTest/java/com/futurumgame/features/assets/manualResourceGenerationFeature.feature) but this will be the basic narrative behind this use case.

```gherkin
Feature: Use Case Factory Upgrade
    As a USER
    I want generate more resources manually.

    Scenario: Generate Resources manually.
        When the USER taps on the screen.
        Then calculate the generated amount of resources
        And add the amount of resources to USER
        And play background animation
        And update the label witht the amount of resources
    
    Scenario: No actions are executed.
        When the USER doesn't tap on the screen.
        Then update the total amount of resources with the automatically generated resources each tick.

```

## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)

# 4 Preconditions
The preconditions for this use case are the following:
- The user has opened the resource information window.
- The resource is one of the resources eligible for manual resource generation.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
(n/a)

# 7 Function Points

![Complexity Adjustment Table](https://drive.google.com/uc?export=view&id=1o9OMDyaPaw1tL3Ls28a1zdDSMhWacayh
)

![Function Points Manual Resource Generation](https://drive.google.com/uc?export=view&id=1vhCKk6XO1t8SVTsf4p4LqIQ37_sbFJ9d)
