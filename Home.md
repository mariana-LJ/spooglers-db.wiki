# Introduction

The purpose of this project is to build a Database-like application to automate the process of adding new members to 
the Bay Area Spooglers group. The Bay Area Spooglers is a group of spouses or partners from Google employees that 
reside in the San Francisco Bay Area and Silicon Valley. The main purpose of this group is to be of assistance to 
anyone who recently moved to this area due to a spouse getting a job at Google. 

## Objective

As of July 2015, the addition of new members to the Bay Area Spooglers group has been done manually by the ambassadors 
in charge of managing the group. The objective of this application is to create an web form that will automate 
the process of verifying that the new member is in fact, a partner or spouse of a Google employee. Based on the data 
gathered through this web form and with some filters, the application will generate simple views of the members in the 
admin page. 

When a new member fills out the form, an email is sent to the Google email of her spouse and he will click on a link to 
confirm that the new member is a Spoogler. Once a new member has been verified, an email will be automatically sent to 
the ambassadors and they will be able to give access to the private website of the group and the private groups at 
Facebook to this new member.

## Overview

The following flowchart demonstrates the workflow of the application. As the development process continues, the 
necessary adjustments will be made to this flowchart to reflect changes in the design of the application.

![flowchart](https://github.com/mariana-LJ/spooglers-db/blob/master/01_imgs/Spooglers_DB_Flowchart_08162015.png)

This application is developed using Google App Engine with Python and Datastore and it is meant to be a database to 
keep track of membership for this group. It is divided in two main web pages: the membership intake form and the Admin 
page.

### The Membership Intake Form

This is the new intake form to take members in. It can be found at 
[https://baspooglers.appspot.com/signup](https://baspooglers.appspot.com/signup). The application will ask the user to 
select her Google account in order to view the page. As of today, there exists a bug that prevents a user logged in 
with more than 5 Google accounts to access a page created with Google App Engine. A solution to this bug has not been 
implemented and it is recommended that the user either logs off of most of her accounts or access the page via 
incognito mode in her browser.

The form contains 15 questions and four of them are required. The required questions are:
1. Spoogler's Full Name  
2. Spoogler's primary email  
3. Googler's ldap  
4. If you have children or if you are expecting, would you like to join our Facebook KidsZone group?  

### The Admin Page

This is a group management page for the ambassadors of the group. It requires admin privileges to be accessed and 
these privileges are given through the Google App Engine developer's console.

Within this page the ambassadors are able to view the members' information. There are different filters that can be 
applied to the members' data such that language, time in the area, region, country, etc.

### Google App Engine with Python

As mentioned above, the Google App Engine is the set of development and hosting tools used in this project. Among the 
programming languages supported by App Engine, Python was selected to speed up the development process.
 
There are some restrictions on using App Engine for free and some fees can be expected if the application starts to 
consume a lot of resources (e.g., thousands of writes to the server or tens of thousands of requests on a single day). 
At this time, however, this application does not consume a lot of resources and it won't cost anything to the group. 

### Datastore

Two options were considered to store members' information into a database: SQL and Datastore. Datastore was selected 
because unlike SQL, it does not require a fee in order to use its services. Datastore is a schemaless database that 
uses either the DB or [NDB API](https://cloud.google.com/appengine/docs/python/ndb/) to store and manipulate 
information. This project uses the NDB API and through this API, a series of data structures called entities are 
generated to store users' information. Each entity corresponds to a specific user and it can have several properties 
that characterize a user. For each member of this group there is an entity called Spoogler.

# Structure of the App Engine Project

All the files and folders of this project are contained inside the *spooglers-db* folder. This section explains the 
file and folder structure of this project such that the current developer can better understand it.

## Files and Folders

Inside the *spooglers-db* folder there are three sub folders: the *01_imgs*, the *javascript_files*, and the 
*spooglers-db.wiki*. There are files that are directly inside the *spooglers-db* folder which are described at the end 
of this subsection. 

### 01_imgs Folder

The most important image is the flowchart that explains the flow of the project. The *Spooglers_DB_Flowchart.dia* is 
a [Dia file](http://dia-installer.de/) that can be modified according to the requirements of this project. 

### javascript_files Folder

As its name indicates, it contains the javascript files needed to control the appearance and some of the behavior of 
the web pages of the project.

#### css Folder

This folder contains two files: the *admin.css* and the *form.css*

##### admin.css

This file contains a single instruction to avoid breaking the contents of a cell inside an HTML table into more than 
one line.

##### form.css

It contains the definition of four classes:
1. *.error*: Defines a red color to use on any element that indicates an error occurred  
2. *.important*: Uses the same red color and indicates that any characters written using this class should be italic. 
It is used to emphasize important instructions or messages inside the intake form.  
3. *.required*: Defines a blue color and indicates that any character written using this class should be bold. This 
class is used to indicate required information in the intake form. As red was used to emphasize or indicate errors, 
blue was selected to distinguish required elements.
4. *.informative*: This class defines a green color to be used whenever some text needs to be emphasized without being 
as critic as an important message or an error message. It is currently not used to avoid overwhelming the user of the 
intake form.

#### admin.js



#### common.js
#### form.js
#### jquery.validate.js
#### jquery-1.11.3.js
### spooglers-db.wiki Folder
#### Home.md
### .gitignore
### \__init__.py
### admin.html
### admin.py
### app.yaml
### confirmation.html
### csv_parser.py
### form.html
### index.yaml
### languages.py
### LICENSE
### main.html
### main.py
### models.py
### test_validation.html

## Configuration of the App Engine Project

## Libraries Used

# Development Process
## Making Changes and Testing Them Locally
## Uploading Changes to the App Engine Server
## Updating the Git Repository

# Using Datastore to Store Members' Information
## The Spoogler Entity
## Updating Entities in the Datastore
### Adding properties
### Removing properties

# The Membership Intake Form

The Googler's ldap is required in order to send a confirmation email to the Googler before accepting a new member.

It was decided to make the last question as required due to the large number of users that were asking to be added to 
the Facebook KidsZone group after being accepted as members.

If a new member selects *United States of America* as her country of origin, a new question will appear below asking 
her to select a U.S. state. Currently there are 244 countries listed in the form below the question *Spoogler's 
country of origin*

# The Admin Page

# Costs of Using Google's App Engine Services

# Improvements
