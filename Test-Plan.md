# Test plan

- [Test plan](#test-plan)
    - [1. Introduction](#1-introduction)
        - [1.1 Purpose](#11-purpose)
        - [1.2 Scope](#12-scope)
        - [1.3 Intended Audience](#13-intended-audience)
        - [1.4 Document Terminology and Acronyms](#14-document-terminology-and-acronyms)
        - [1.5  References](#15--references)
        - [1.6 Document Structure](#16-document-structure)
    - [2. Evaluation Mission and Test Motivation](#2-evaluation-mission-and-test-motivation)
        - [2.1 Background](#21-background)
        - [2.2 Evaluation Mission](#22-evaluation-mission)
        - [2.3 Test Motivators](#23-test-motivators)
    - [3. Target Test Items](#3-target-test-items)
    - [4. Outline of Planned Tests](#4-outline-of-planned-tests)
        - [4.1 Outline of Test Inclusions](#41-outline-of-test-inclusions)
        - [4.2 Outline of Other Candidates for Potential Inclusion](#42-outline-of-other-candidates-for-potential-inclusion)
        - [4.3 Outline of Test Exclusions](#43-outline-of-test-exclusions)
    - [5. Test Approach](#5-test-approach)
        - [5.1 Testing Techniques and Types](#51-testing-techniques-and-types)
            - [5.1.1 Unit Testing](#511-unit-testing)
            - [5.1.2 User Interface Testing](#512-user-interface-testing)
            - [5.1.3 System Testing](#513-system-testing)
    - [6. Entry and Exit Criteria](#6-entry-and-exit-criteria)
        - [6.1 Test Plan](#61-test-plan)
            - [6.1.1 Test Plan Entry Criteria](#611-test-plan-entry-criteria)
            - [6.1.2 Test Plan Exit Criteria](#612-test-plan-exit-criteria)
    - [7. Deliverables](#7-deliverables)
        - [7.1 Test Evaluation Summaries](#71-test-evaluation-summaries)
        - [7.2 Reporting on Test Coverage](#72-reporting-on-test-coverage)
        - [7.3 Perceived Quality Reports](#73-perceived-quality-reports)
        - [7.4 Incident Logs and Change Requests](#74-incident-logs-and-change-requests)
        - [7.5 Smoke Test Suite and Supporting Test Scripts](#75-smoke-test-suite-and-supporting-test-scripts)
    - [8. Testing Workflow](#8-testing-workflow)
    - [9. Environmental Needs](#9-environmental-needs)
        - [9.1 Base System Hardware](#91-base-system-hardware)
        - [9.2 Base Software Elements in the Test Environment](#92-base-software-elements-in-the-test-environment)
        - [9.3 Productivity and Support Tools](#93-productivity-and-support-tools)
    - [10. Responsibilities, Staffing, and Training Needs](#10-responsibilities-staffing-and-training-needs)
        - [10.1 People and Roles](#101-people-and-roles)
        - [10.2 Staffing and Training Needs](#102-staffing-and-training-needs)
    - [11. Iteration Milestones](#11-iteration-milestones)
    - [12. Risks, Dependencies, Assumptions, and Constraints](#12-risks-dependencies-assumptions-and-constraints)
    - [13. Management Process and Procedures](#13-management-process-and-procedures)

## 1. Introduction

### 1.1 Purpose

The purpose of the Iteration Test Plan is to gather all of the information necessary to plan and control the test effort for a given iteration. It describes the approach to testing the software.
This Test Plan for Futurum supports the following objectives:

- Identifies the items that should be targeted by the tests.
- Identifies the motivation for and ideas behind the test areas to be covered.
- Outlines the testing approach that will be used.
- Identifies the required resources and provides an estimate of the test efforts.

### 1.2 Scope

This test plan will cover tests assuring the functionality of the application.
This document shows the following types of testing:

- Unit Testing
- Function Testing
- User Interface Testing
- System Testing

Not covered are any tests related to performance and scale or usability.

### 1.3 Intended Audience

This test plan is written primarily for internal documentation reasons. It is meant to provide orientation to the developers to work from and as a documentation to measure the fullfillment of quality requirements against.

### 1.4 Document Terminology and Acronyms

| Abbr | Abbreviation                        |
|------|-------------------------------------|
| n/a  | not applicable                      |
| SRS  | Software Requirements Specification |
| tbd  | to be determined                    |
| UI   | User Interface                      |
| VC   | Version Control                     |
| TDD  | Test Driven Development             |

### 1.5  References

| Title                                                                   | Date       | Publishing organization   |
| ------------------------------------------------------------------------|:----------:| ------------------------- |
| [Blog](https://futurumgame.wordpress.com)                          | May. 2021  | Futurum                 |
| [GitHub Repository](https://github.com/nilskre/CommonPlayground)        | May. 2021  | Futurum                 |
| [UC1 Factory Upgrade](https://github.com/D45Hub/Futurum/wiki/Use-Case:-Factory-Upgrade)               | May. 2021  | Futurum                 |
| [UC2 Manual Resource Generation](https://github.com/D45Hub/Futurum/wiki/Use-Case:-Manual-Resource-Generation)              | May. 2021  |  Futurum                 |
| [SRS](https://github.com/D45Hub/Futurum/wiki/Software-Requirements-Specification)                          | May. 2021  | Futurum                 |
| [SAD](https://github.com/D45Hub/Futurum/wiki/Software-Architecture-Document)                               | May. 2021  | Futurum                 |

### 1.6 Document Structure

n/a

## 2. Evaluation Mission and Test Motivation

### 2.1 Background

Testing serves to ensure that the written code does what it is intended to do. It also prevents future code changes to break existing functionality unnoticed. In the context of integration it can also prevent broken software states to be merged into secured VC branches.

### 2.2 Evaluation Mission

Testing is a crucial phase in the development cycle. It is necessary in order to fix technical bugs and important functional problems. With TDD we define the test first and can fix bugs before they even occur.

### 2.3 Test Motivators

The tests are done to ensure quality and mitigate risks and fulfill functional requirements. Their purpose is to provide stability for our application.

## 3. Target Test Items

- Futurum game (Android)

## 4. Outline of Planned Tests

### 4.1 Outline of Test Inclusions

*Android Client*:

- UI testing of views
- Unit testing
- System testing on different platforms.

The tests themself will not be tested and will not account into code coverage.

### 4.2 Outline of Other Candidates for Potential Inclusion

n/a

### 4.3 Outline of Test Exclusions

Because of time and resource constraints we will not do:

- Stress test
- Load/performance tests
- any further tests

## 5. Test Approach

### 5.1 Testing Techniques and Types

#### 5.1.1 Unit Testing

Unit testing ensures, that the tested sourcecode works as expected. Therefore small parts of the sourcecode are tested independently.

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    | Ensure that the implemented code works as expected.                  |
|Technique              | Implement test methods using JUnit Framework.   |
|Required Tools         | JUnit 4 & 5 Dependencies                   |
|Success Criteria       | All tests pass. Coverage is above 45% |
|Special Considerations | -                                                                   |

#### 5.1.2 User Interface Testing

By UI testing the application is tested from the perspective of the user. The goal of UI testing is to ensure that the UI behaves as expected.

|                       | Description                                                          |
|-----------------------|----------------------------------------------------------------------|
|Technique Objective    | Test application automated from the perspective of the user through UI Test |
|Technique              | Writing Gherkin `.feature` files with clearly defined steps and the expected result. The test implementation of the steps use the Android Green Coffee library to serve the emulator. [Further information](https://futurumgame.wordpress.com/2020/11/01/week-5-even-more-testing/) |
|Oracles                | Expect that the steps of the test are executed successfully and the UI behaves as planned. |
|Required Tools         | Dependencies of Cucumber and Green Coffee (Android Library for running Gherkin tests) and an Implementation of a test runner based on JUnit 4 to execute UI tests with Cucumber and Green Coffee |
|Success Criteria       | All UI tests pass. |
|Special Considerations | - |

#### 5.1.3 System Testing

Systems testing tests whether the software is able to be executed on all targeted platforms and meets the needed requirements.

|                       | Description                                                          |
|-----------------------|----------------------------------------------------------------------|
|Technique Objective    | Ensure that the software runs on all required platforms                                |
|Technique              | Deployment and execution of the software ideally on different hardware devices. (at least software emulators)  |
|Required Tools         | Android hardware devices, Android software emulators.                                    |
|Success Criteria       | All tests pass.                             |
|Special Considerations | -                                           |

## 6. Entry and Exit Criteria

### 6.1 Test Plan

#### 6.1.1 Test Plan Entry Criteria

A new version of our app is developed and pushed onto the GitHub repository.

#### 6.1.2 Test Plan Exit Criteria

All tests have passed successfully.

## 7. Deliverables

## 7.1 Test Evaluation Summaries

Currently every time the tests run the corresponding logs from the execution get saves in the IDE.
Additionally Code/Testing reports can be generated via the "Metrics Reloaded" plugin.
 
## 7.2 Reporting on Test Coverage

Test coverage numbers will be generated by the IDE and JUnit/Cucumber.
Additional reports can be retrieved from the generated reports from the "Metrics Reloaded" plugin.

## 7.3 Perceived Quality Reports

The percieved quality and reports of the code/test quality are available via the "Metrics Reloaded" plugin.

## 7.4 Incident Logs and Change Requests

The Logs/Reports will be found on the local machine and in the IDE.

## 7.5 Smoke Test Suite and Supporting Test Scripts

n/a

## 8. Testing Workflow

1) Local testing in the IDE
2) Unit tests trigger and execute.
3) Trigger of UI tests inside the IDE.
4) Run metrics/test reports from the "Metrics Reloaded" plugin.

## 9. Environmental Needs

### 9.1 Base System Hardware

The following table sets forth the system resources for the test effort presented in this Test Plan.

| Resource              | Quantity | Name and Type                |
|-----------------------|:--------:|------------------------------|
| local test machine    |    1     | PC (Denis, Jonas)       |
| Android test device   |    min. 1     | Android device (Denis, Jonas) |

### 9.2 Base Software Elements in the Test Environment

The following base software elements are required in the test environment for this Test Plan.

| Software Element Name |  Type and Other Notes                        |
|-----------------------|----------------------------------------------|
| Android Studio        | Test Runner / IDE                            |
| IntelliJ              | Test Runner / IDE                            |
| JUnit 4 & 5           | Unit testing library                         |
| Green Coffee          | UI testing library                           |
| Cucumber              | human readable test definitions              |

### 9.3 Productivity and Support Tools

The following tools will be employed to support the test process for this Test Plan.

| Tool Category or Type | Tool Brand Name                              |
|-----------------------|----------------------------------------------|
| Repository            | [github.com](http://github.com/)             |
| Metrics Report Tool   | [Metrics Reloaded](https://plugins.jetbrains.com/plugin/93-metricsreloaded)             |

## 10. Responsibilities, Staffing, and Training Needs

### 10.1 People and Roles

| Role          | Person Assigned |  Specific Responsibilities or Comments |
|---------------|:--------------:|----------------------------------------|
| Test Manager | Denis | Provides management oversight. |
| Test Designer | Denis | Defines the technical approach to the implementation of the test effort. |
| Test System Administrator | Jonas | Ensures test environment and assets are managed and maintained. |

### 10.2 Staffing and Training Needs

n/a

## 11. Iteration Milestones

We want to keep over 45% code coverage.

## 12. Risks, Dependencies, Assumptions, and Constraints

| Risk | Mitigation Strategy | Contingency (Risk is realized) |
|------|---------------------|--------------------------------|
| Code has lots of side effects | Refactor code (Clean Code principles) | publish new refactored tests |
| Test Runner is not able to execute tests | Use standard libraries which include working Test Runner | fix test execution configuration |
| UI tests fail | Refactor test | publish refactored test and restart |

## 13. Management Process and Procedures

n/a
