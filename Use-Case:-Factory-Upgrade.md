# 1 Use-Case Name
Upgrade factory operation

## 1.1 Brief Description
Every resource has the possibility to create so called "factories". These factories automatically produce this type of resources without any interaction of the user. For a set amount of resources the user can create/upgrade these factories and thus increase the maximum resource output.

# 2 Flow of Events
## 2.1 Basic Flow
- User selects a resource
- User presses the "upgrade" button.
- The game checks if the user has enough resources and if the user has enough the factory will be upgraded.
- The user gets notified if the upgrade was successful or not.

### 2.1.1 Activity Diagram
![Diagram](https://drive.google.com/uc?export=view&id=1aRCp4v4gwifLsZpe_Y7ttrO-UhhJ-tJ1)

### 2.1.2 Mock-up

![BasicMockup](https://drive.google.com/uc?export=view&id=1IcXtg5dP2rN0BSIPdDMafjeHdFRWgl2V)

![Finished Mockup](https://drive.google.com/uc?export=view&id=1YDw0XqeORzOqMu2OZdMO45vJWM-AkAHH)

### 2.1.3 Narrative

The newest state of this feature file can be found [here](https://github.com/D45Hub/Futurum/blob/features/app/src/androidTest/java/com/futurumgame/features/assets/upgradeFeature.feature) but this will be the basic narrative behind this use case.

```gherkin
Feature: Use Case Factory Upgrade
    As a USER
    I want to upgrade to upgrade the resource factories.

  Scenario: Upgrade Success
    Given the USER has enough resource
    When the USER presses the Upgrade button
    Then the amount of resources of USER are subtracted
    And the USER get notified that the upgrade was successful.

  Scenario: Upgrade Failed
    Given the USER has not enough resources
    When the USER presses the Upgrade button
    Then the USER gets notified that the upgrade failed.

```

## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)

# 4 Preconditions
As the precondition the user only has to be in the main tree view to select the resource. If the user wants the operation to be successful the needed resources for the upgrade need to be in the total resource balance of the user.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
(n/a)

# 7 Function Points

![Complexity Adjustment Table](https://drive.google.com/uc?export=view&id=1o9OMDyaPaw1tL3Ls28a1zdDSMhWacayh
)

![Function Points Factory Upgrade](https://drive.google.com/uc?export=view&id=1pGOQRS_pj-LFrs8NNBFDTAU7BwK1YRsT)
