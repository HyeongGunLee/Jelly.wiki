# Description
## What is SRS?
    A SRS is a description of software system to be developed. It lays out functional and non-functional requirements and may include a set of use cases that describe user interactions that the software must provide.

## Why SRS?
    In order to fully understand one's project, it is very important that they come up with a SRS listing out their requirements, how are they going to meet it and how will they complete the project. It helps the team to save upon their time as they are able to comprehend how are going to go about this project. Doing this enables the team to find out about the limitations and risks early on.

# Project Plan: Jelly (TBD)
## 1. Introduction  
  The purpose of this document is to build an online website for personal. The goal of the personal website is to introduce someone's career experiences, skills, extracurricular activities and their talks related to its field effectively. There are 4 main components in this website includes About Me, Portfolio, Blogging(talks), Resume(contact me). The website will be built with vue.js, Django, and AWS services like EC2, RDS, Beanstalk, S3.. etc with docker, jenkins, terraform or serverless (infra as code). The detail of this service will be elaborated in the below sections. 

## 2. Overall Description
### 2.1 Product Perspective
* **homepage**: It includes a personal photo, introduction to skills and experiences, SNS(Instagram) pictures, along with links to portfolio, talks, and resume

* **portfolio**: It includes a quick snapshot of one's work portfolio(images). The projects should be able to categorize and each project has its own page for detailed description along with introduction, role, date, URL, and images

* **talks & blogging**: It includes a quick snapshot of one's talks with categorization. This feature needs to be more descriptive in the further process. The client only can see the talks and Admin should be able to create, update and delete the talks and categories.

* **resume**: It includes owner's resume with own design. A client can see and download the resume from the page.

* **contact me**: It includes a link to LinkedIn, Github, Facebook .. etc(optional)

### 2.2 Functionality
  The clients and admin should have following functionalities:

#### Client

* home - can see information, images for oneself and from Instagram. link to portfolio, home, talks, resume. contact link to Twitter, Instagram, Facebook, GitHub etc

* portfolio - A quick snapshot of one's work portfolio. link to each portfolio and can see the detail of the project.

* talks - A quick snapshot of talks with categorization, dates. link to each article.

* resume - can see pdf of resume and download it.

#### Admin

* Talks 

** should be able to create, update, and delete articles.

** should be able to create, update, and delete categories.

** each article can have a date and multiple categories.

** each article may be built with markdown format(TBD)

### 2.3 Platform
* Client/Server System: Vue.js as Front-end, Django as Back-end

* Database: AWS RDS MySQL (free tier), S3(optional storage)

* Operating System: MacOS, Linux

* Deploy, CI/CD: EC2, (BeansTalk), Jenkins, Docker, (terraform or serverless)

* Project Management: Github, Gitbook

## 3. Design and Implementation Constraints
* Responsive Web  APP

* All the data resides at the server sites

* All applications execute at the client sites.

## 4. Non-Functional Requirements
* Normalization

* Safety Requirements

* Security Requirements

* Software Quality Attributes

* Availability

** Correctness

** Maintainability

** Usability

## 6. Scheduling and Estimates (TBD)
Milestone

Description

Release Date

M1

SRS, View Design

Jan 2, 2019

M2

Front-end Development

Jan 12th, 2019

M3

Back-end Development

Jan 12th, 2019

M4

Integrating Front and Backend

Jan 14th, 2019

M5

Testing and Deploy Prep

Jan 16th, 2019

M6

Final Release & Retrospective

Jan 17th, 2019

**_References_** 

https://techwhirl.com/writing-software-requirements-specifications/

https://www.bmc.com/blogs/software-requirements-specification-how-to-write-srs-with-examples/

https://www.geeksforgeeks.org/how-to-write-a-good-srs-for-your-project/

https://krazytech.com/projects/sample-software-requirements-specificationsrs-report-airline-database
