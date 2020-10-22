# Futurum - Software Requirements Specification 

## Table of contents
- [Table of contents](#table-of-contents)
- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [References](#14-references)
    - [Overview](#15-overview)
- [Overall Description](#2-overall-description)
    - [Vision](#21-vision)
    - [Use Case Diagram](#22-use-case-diagram)
	- [Technology Stack](#23-technology-stack)
- [Specific Requirements](#3-specific-requirements)
    - [Functionality](#31-functionality)
    - [Usability](#32-usability)
    - [Reliability](#33-reliability)
    - [Performance](#34-performance)
    - [Supportability](#35-supportability)
    - [Design Constraints](#36-design-constraints)
    - [Online User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)
    - [Purchased Components](#purchased-components)
    - [Interfaces](#39-interfaces)
    - [Licensing Requirements](#310-licensing-requirements)
    - [Legal, Copyright And Other Notices](#311-legal-copyright-and-other-notices)
    - [Applicable Standards](#312-applicable-standards)
- [Supporting Information](#4-supporting-information)

## 1. Introduction

This Software Requirements Specification (SRS) describes all specifications for the application "Futurum". It includes an overview about this project and its vision, detailed information about the planned features and boundary conditions of the development process.

### 1.1 Purpose
This Software Requirements Specification (SRS) describes all specifications for the application "Futurum". It includes an overview about this project and its vision, detailed information about the planned features and boundary conditions of the development process.

### 1.2 Scope
This project is going to be an exclusive Android app/game.
  
Planned Subsystems are: 
* Main View: This is the main part of the game where it is possible to access the different resources and indirectly shows the complete progress of the resource tree.
* Resource Views: Each resource will have a window where all the information about each resource will be visible.
* Clicker Views: Some base resources will have a view where the user can manually generate these resources by clicking.

### 1.3 Definitions, Acronyms and Abbreviations
| Abbrevation | Explanation                            |
| ----------- | -------------------------------------- |
| SRS         | Software Requirements Specification    |
| n/a         | not applicable                         |
| UCD         | overall Use Case Diagram               |

### 1.4 References

| Title                                                              | Date       | Publishing organization   |
| -------------------------------------------------------------------|:----------:| ------------------------- |
| [Futurum Blog](https://futurumgame.wordpress.com)    | 15.10.2020 | Futurum    |
| [GitHub](https://github.com/D45Hub/Futurum)              | 15.10.2020 | Futurum    |
| [YouTrack](https://dhbw-karlsruhe.myjetbrains.com/youtrack/projects/3319bb56-ddbf-48c3-b46d-058e13e0df52)              | 15.10.2020 | Futurum    |


### 1.5 Overview
The following chapter provides an overview of this project with vision and Overall Use Case Diagram. The third chapter (Requirements Specification) delivers more details about the specific requirements in terms of functionality, usability and design parameters. Finally there is a chapter with supporting information. 
    
## 2. Overall Description

### 2.1 Vision
The vision of this project is to create an idle clicker game for the Android platform. This idea is inspired by already existing idle game like the extremely well known "Cookie Clicker" and more in depth idle games like "Antimatter Dimensions" or "Realm Grinder". The main game consists of one screen where all of the resources are layed down in a graph-like structure with nodes as the resources. In there there will be the ability to click on these nodes to open up windows to view statistics about these resources and for some resources there will be also the ability to open another specialized view where it is possible to generate these resources manually by clicking. The main goal is to automate the resource generation with factories and generate more advanced resources down the road. Then the high scores of certain resources will also be uploaded to form a leader board of each resource so all players can compete against the high scores.

### 2.2 Use Case Diagram

[Here](https://drive.google.com/file/d/1WofilJ15BfwmoGATAJ9Ep5YFLuaMzWTS/view?usp=sharing) is a link to the UCD. The green requirements are planned until December and the blue ones are planned for July.

![image](https://drive.google.com/uc?export=view&id=1WofilJ15BfwmoGATAJ9Ep5YFLuaMzWTS)

### 2.3 Technology Stack

Code Base:
Android with Java and XML

IDE:
- Android Studio (Based on IntelliJ)
- Eclipse

Project Management:
- YouTrack
- GitHub
- Discord

Testing:
- JUnit
- Android JUnit

### 2.4 User Characteristics
Our general target audience is a little bit limited since in the genre of idle games the vision is to be more in-depth than more popular entries in this genre like "Cookie Clicker". While our game is not really restricted by the gameplay itself, since it should be well suited for players of all ages it is rather restricted by it's complexity of the resources and resource management. This is why the main target user is more well versed inside this genre of game.

### 2.5 Dependencies
Futurum does not require any dependencies besides the main Android libraries. This allows that the end user is able to download the game from an app store if the user has an Android phone with the version 7.0 or higher.

## 3. Specific Requirements

### 3.1 Functionality
This section will explain the different use cases, you could see in the Use Case Diagram, and their functionality.  

### 3.1.1 The main view
When the game starts it should directly lead to the main graph or tree view of the game. In here there is a graph that reminicenses a tree representation of the corresponding data type.
Inside this view the user can look around and with the total progress inside this game.

### 3.1.2 The resource overview
Whenever the user clicks on a resource node inside the main view a little window will pop up. Inside this window there will be all kinds of information about this resource like the amount of resources a user currently has or how much of that resource is getting produced currently in a certain amount of time. This will be the main source of information about each resource. On some base resources you will also have the ability to go to a corresponding "clicker screen".

### 3.1.3 The clicker view
This view only exists for certain base resources but whenever you access this view the user will see some sort of scenery representing the selected resource and the current amount of the resource with the amount of resources generated in a certain time frame. In there the user can click anywhere on the screen to generate more of that resource. Some little animations will also play out showing the progress of resource generation. This will be the main way users can generate basic resources at the start of the game before further automation of these resources can be achieved.

### 3.1.4 The upgrade system
If the user has a corresponding amount of resources it is possible to construct so called "Factories". With these factories the user can generate resources automatically without manually producing them. These factories need to be constantly supplied with certain resources to generate new resources automatically. If they aren't constanltly supplied this automatic production is shut off until the factories can be supplied with resources again. These factories can also be upgraded later down the road to optimize the automatic resource production. Even later down the road there will also be a "prestige system" which resets the upgrade process for permanent modifiers on resource generation to generate even more resources with the corresponding upgrades.

### 3.2 Usability
Besides a smaller learning curve, especially when the user tries to optimize the resource production to the maximum the basic game in itself should be intuitive in itself. We are also planning some sort of explanation but this won't be most likely nessesary since every action comes across by icons and animations.

#### 3.2.1 No training time needed
Our goal is that a user installs the android application, opens it and is able to use all features without any explanation or help.

#### 3.2.2 Familiar Feeling
We want to implement an app with familiar designs and functions. This way the user is able to interact in familiar ways with the app without having to get to know new interfaces.

### 3.3 Reliability

#### 3.3.1 Availability
Since there is no real multiplayer capabilities or other major online capabilities, basic availability of the game should be 100%. Since we plan on using an external service for saving and viewing high scores online full availability won't be always given. Since it is an external service it is rather impossible to control this parameter but we are planning around this by creating a feature to allow complete offline play. With that the game won't even try to connect to the online servers responsible for the high scores and a basic availability can always be given.

#### 3.3.2 Defect Rate
Our goal is that we have no loss of any data. This is important so that the game sessions can carry on, even after a downtime of the server.

### 3.4 Perfomance

#### 3.4.1 App perfomance
The general goal when it comes to app performance is that all Android phones in the pre-defined target should run the game in a smooth manner. This will also increase the user experience by a lot since there won't be any hiccups during gameplay.

#### 3.4.2 Storage 
Besides the nessasary game files we only strive to save a single file with the current amount of resources for each resource. This allows a basic offline saving functionality. Besides that we try to minimize the needed storageto allow a better user experience.

To provide the best App perfomance we aim to keep the response time as low as possible. This will make the user experience much better.

### 3.5 Supportability

#### 3.5.1 Coding Standards
We are going to write the code by using all of the most common clean code standards. For example we will name our variables and methods by their functionalities. This will keep the code easy to read by everyone and make further developement much easier.

#### 3.5.2 Testing Strategy
The application will have a high test coverage and all important functionalities and edge cases should be tested. Further mistakes in the implementation will be discovered instantly and it will be easy to locate the error. 

#### 3.5.3 Updates
Generally the first released version will be the final version created in the course. Updates after this may follow but aren't mandatory.

### 3.6 Design Constraints
Futurum will be developed with Java, XML and the Android framework. Therefore the final result will be an exclusive Android app which will only be runnable on Android platforms. Our design-wise our main goal is to create the game with the simplest/minimalistic layout possible.
During development Git/Github will be used for version control, Android Studio as the development environment and Jetbrains YouTrack for project management.

The supported Platforms will be:
* Android 7.0 and higher
* Java 8 and higher

### 3.7 On-line User Documentation and Help System Requirements
The usage of the app should be as intuitive as possible so it won't need any further documentation. But there will be some general help documents that document the basic gameplay. Some basic help may also be included inside the game but this will only include very basic information to get unexperienced users started if the intuitive signals aren't clear enough.

### 3.8 Purchased Components
There aren't any planned purchased components inside this game. But later down the road if the final product is up to the team's standards a release on Android app stores are planned, mainly the Google Play Store. For this to happen developer accounts need to be purchased from the representative app stores. These releases aren't in the main plan of this project though but rather a voluntary feature.

### 3.9 Interfaces

#### 3.9.1 User Interfaces
The User interfaces that will be implented are:
- The main view - The base view that 
- The resource view - The view that shows all information of each resource
- The clicker view - View to generate more base resources.
- Settings - shows the settings

#### 3.9.2 Hardware Interfaces
(n/a)

#### 3.9.3 Software Interfaces
The app will be runnable on Android 7.0 and higher. iOS won't be featured at the moment.

#### 3.9.4 Communication Interfaces
(n/a)

### 3.10 Licensing Requirements

### 3.11 Legal, Copyright, and Other Notices
Any images or logos are licensed by the Futurum team and are only allowed to use for the application. We do not take responsibilty for any incorrect data or errors in the application.

### 3.12 Applicable Standards
The development will follow the common clean code standards and naming conventions. Also we will create a definition of d which will be added here as soon as its complete.

## 4. Supporting Information
For any further information you can contact the Futurum Team or check our [Blog](https://futurumgame.wordpress.com). 
The Team Members are:
- Denis Thiessen
- Jonas Etzbach
