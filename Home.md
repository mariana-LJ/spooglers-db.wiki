# Table of Contents
**[Introduction](#introduction)**  
**[Structure of the App Engine Project](#structure-of-the-app-engine-project)**  
**[Development Process](#development-process)**  
**[Using Datastore to Store Members' Information](#using-datastore-to-store-members'-information)**  
**[The Membership Intake Form](#the-membership-intake-form)**  
**[The Admin Page](#the-admin-page)**  
**[Costs of Using Google's App Engine Services](#costs-of-using-google's-app-engine-services)**  
**[Improvements](#improvements)**  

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
keep track of membership for this group. It is divided in two web pages: the membership intake form and the Admin page.

### The Membership Intake Form


### The Admin Page

### Google App Engine with Python

### Datastore

# Structure of the App Engine Project

## Files and Folders
## 01_imgs Folder
## javascript_files Folder
### css Folder
#### admin.css
#### form.css
### admin.js
### common.js
### form.js
### jquery.validate.js
### jquery-1.11.3.js
## spooglers-db.wiki Folder
### Home.md
## .gitignore
## \__init__.py
## admin.html
## admin.py
## app.yaml
## confirmation.html
## csv_parser.py
## form.html
## index.yaml
## languages.py
## LICENSE
## main.html
## main.py
## models.py
## test_validation.html

## Configuration of the App Engine Project

## Libraries Used

# Development Process

# Using Datastore to Store Members' Information
## The Spoogler Entity
## Updating Entities Stored in the Datastore
### Adding properties
### Removing properties

# The Membership Intake Form

# The Admin Page

# Costs of Using Google's App Engine Services

# Improvements
