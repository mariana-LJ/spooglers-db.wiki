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
1. *error*: Defines a red color to use on any element that indicates an error occurred  
2. *important*: Uses the same red color and indicates that any characters written using this class should be italic. 
It is used to emphasize important instructions or messages inside the intake form.  
3. *required*: Defines a blue color and indicates that any character written using this class should be bold. This 
class is used to indicate required information in the intake form. As red was used to emphasize or indicate errors, 
blue was selected to distinguish required elements.
4. *informative*: This class defines a green color to be used whenever some text needs to be emphasized without being 
as critic as an important message or an error message. It is currently not used to avoid overwhelming the user of the 
intake form.

#### admin.js

At the beginning of this file, there are three AJAX functions that define the behavior of the checkboxes that indicate 
if a user is part of each social media group (Google group, Facebook, and Facebook Kids Zone) on the Admin web page. 
When the admin clicks a checkbox, it will mean that a user has been added to a social media group, therefore, an update 
is sent to the Datastore database to update the status of the user regarding that particular social media group. These 
functions also allow the status of the checkbox to be persisted between page loads.

Below these functions, there are other smaller javascript functions that control the behavior of the filters in the 
filters section.

At last, there is a small section of javascript functions that hide questions difficult to use with filters.

#### common.js

This file contains javascript functions that are used both in the intake form and the admin page. These functions 
control the behavior for some questions:
1. Disable the facebook email text box if the user indicates that it is the same as the primary email using a 
checkbox  
2. Show a list of U.S. states if the user indicates that her country of origin is the U.S.  
3. Show a list of options for children age only if the user indicates that she is a parent or is expecting  
4. Hide children age options if the current user indicates that she is not a parent or is expecting (this function is 
necessary because it is needed to correctly hide the age options in case a negative answer is selected after different 
attempts to answer the question related to parenthood)

#### form.js

It contains javascript functions that regulate the behavior of the intake form. The following is a list of the 
behaviors that are managed inside this file:
1. Validate that the required fields have been filled and have the correct format: This first function verifies that 
the fields marked as "required" are filled out by the user and that the field for the primary email has been filled 
with a valid email address.  
2. Show a text box for the user to fill out if the option "Other" is selected among the options for address: The user 
is prompted to choose one of the [Bay Area regions](https://en.wikipedia.org/wiki/San_Francisco_Bay_Area#Sub-regions) 
as her address. If the user's region is not on the list of options, the user can choose "Other" and specify in the text 
box shown below what is the name of the region in which she is residing.  
3. Show a text box for the user to fill out if the option "Other" is selected among the language options: This is the 
same functionality as in 2. If the user's native language is not in the provided list, then the user chooses "Other" 
and fills out manually the name of her native language in the text box that appear below the question. 

#### jquery.validate.js

This file contains the jQuery Validation Plugin to validate the required fields when the form is submitted.  

#### jquery-1.11.3.js

This is the jQuery JavaScript Library.   

### spooglers-db.wiki Folder

This folder contains the wiki files. The wiki of this project explains the structure, choices, and logic behind it.  

#### Home.md

The main page of the wiki is called Home. It contains all the descriptions and explanations that make up the wiki of 
the project. 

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
