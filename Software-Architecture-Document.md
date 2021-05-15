# Software Architecture Document

# Table of Contents
- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [References](#14-references)
    - [Overview](#15-overview)
- [Architectural Representation](#2-architectural-representation)
- [Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
- [Use-Case View](#4-use-case-view)
- [Logical View](#5-logical-view)
    - [Overview](#51-overview)
    - [Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
- [Process View](#6-process-view)
- [Deployment View](#7-deployment-view)
- [Implementation View](#8-implementation-view)
- [Data View](#9-data-view)
- [Size and Performance](#10-size-and-performance)
- [Quality](#11-quality)

## 1. Introduction

### 1.1 Purpose
This document provides an overview of our software architecture. With several different architectural views it depicts different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made for the system.

### 1.2 Scope
This document describes the architecture of the Futurum project.

### 1.3 Definitions, Acronyms and Abbreviations

| Abbrevation | Description                            |
| ----------- | -------------------------------------- |
| MVC         | Model view controller                  |
| REST        | Representational state transfer        |
| UC          | Use case                               |
| n/a         | not applicable                         |
| tbd         | to be determined                       |

### 1.4 References

| Title                                                              		| Date       | Publishing organization   |
| --------------------------------------------------------------------------|:----------:| ------------------------- |
| [Futurum Blog](https://futurumgame.wordpress.com/blog/)   		| 2020-12-03 | Futurum     |
| [GitHub](https://github.com/D45Hub/Futurum)		| 2018-10-09 | Futurum     |
| [YouTrack](https://dhbw-karlsruhe.myjetbrains.com/youtrack/agiles/108-110/current)                                      | 2020-12-03 | Futurum     |
| [SRS](https://github.com/D45Hub/Futurum/wiki/Software-Requirements-Specification)                      		| 2020-10-22 | Futurum     |

### 1.5 Overview
This document contains the architectural representation, goals and constraints as well 
as the logical, deployment and implementation views.

## 2. Architectural Representation
The architecture of the application is divided in the categories of "Model", "View" and "Controller". 
The view receives and visualizes the data from the controller. The model consists of the logical objects as well as patterns for its attributes. Lastly the Controller is a central element which controls the whole application.
The typical Android-MVC-Model is defined like the following diagram:
![android-mvc](http://drive.google.com/uc?export=view&id=1AyMm46rLRyw2Xezs9D5cdJUQQkOATwTT) [Image Link](https://drive.google.com/file/d/1AyMm46rLRyw2Xezs9D5cdJUQQkOATwTT/view?usp=sharing)

## 3. Architectural Goals and Constraints

As the programming language we are using Java and Android Studio as the programming environment. Because of this fact most aspects important in the architecture are covered by our chosen framework. Because we aren't using any other third-party frameworks or databases we aren't bound to any special constraints except the ones given by the Android framework.
The only architectural decisions we have to face are the ones about our game logic.

## 4. Use-Case View
This is our Use-Case-Diagram, which shows all different planned UC.
![use-case-diagram](https://drive.google.com/uc?export=view&id=1WofilJ15BfwmoGATAJ9Ep5YFLuaMzWTS) [Image Link](https://drive.google.com/uc?export=view&id=1WofilJ15BfwmoGATAJ9Ep5YFLuaMzWTS)

## 5. Logical View

### 5.1 Overview
The logical view for our application follows the MVC architecture as shown in the basic Android MVC diagram.

![mvc-diagram](http://drive.google.com/uc?export=view&id=1tHsuIYWzSYk9Aj-xyTnqOAD_AiSewLTH) [Image Link](https://drive.google.com/file/d/1tHsuIYWzSYk9Aj-xyTnqOAD_AiSewLTH/view?usp=sharing)

![updated-class-diagram](http://drive.google.com/uc?export=view&id=1TH1s8fCDyRrc8SRnjNCjhNJ6iUK3bv40)
(Updated Class Diagram with Factory Pattern marked in blue)

### 5.2 Architecturally Significant Design Packages
The module com.futurumgame.ui contains all of the different views inside the application.
Other than that controller/model classes are spread between different packages. Sometimes classes from one packages are also from different MVC categories, which means that no real other specific package can be determined as "significant".

## 6. Process View
n/a

## 7. Deployment View
Currently application is planned to run locally without any connection to servers and databases. In the future as a **voluntary** task a high score system is planned but this would use an external service which would allow us to just post the scores via a REST API to the corresponding server. The service would then manage all of the other significant factors that come with managing a scoring system. So any deployment view, if one is applicable is tbd.

## 8. Implementation View
n/a
### 8.1 Overview
n/a
### 8.2 Layers
n/a

## 9. Data View
n/a

## 10. Size and Performance
An important factor about the performance will most likely be the constant handling of numbers larger than any basic datatype's limit. Those general calculation which happen constantly will most likely be the main factor which limits the performance. Other than that there aren't any significant performance bottlenecks.

## 11. Quality/Metrics
(n/a)