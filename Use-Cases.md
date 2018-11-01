**Task Basics**
* [Use Case 1: US 01.01.01](#01.01.01) Record Problems (Patients;Title/Date Started/Brief Description)
* [Use Case 1: US 01.01.02](#01.01.02) Record Problems with Maximum Length of Title (Patients;Len>=30)
* [Use Case 1: US 01.01.03](#01.01.03) Record Problems with Maximum Length of Description (Patients;Len>=300)
* [Use Case 2: US 01.02.01](#01.02.01) List Problems (Patients;Each with Titles/Dates/NumRecords)
* [Use Case 3: US 01.03.01](#01.03.01) Edit Problem (Patients;Any Problem)
* [Use Case 4: US 01.04.01](#01.04.01) Delete Problem (Patients)
* [Use Case 5: US 01.05.01](#01.05.01) Add Records to Problem (Patients;Photos/Locations/Comments)

**Record Details**
* [Use Case 6: US 02.01.01](#02.01.01) View Records (Both;Title/Description/Photo)
* [Use Case 7: US 02.02.01](#02.02.01) Add Records (Patient)
* [Use Case 8: US 02.03.01](#02.03.01) Add Geo-location to Records (Patients)
* [Use Case 9: US 02.04.01](#02.04.01) Add Body Location to Records (Patients)
* [Use Case 10: US 02.05.01](#02.05.01) Add Title & Comment to Records (Patients)
* [Use Case 11: US 02.06.01](#02.06.01) Add Photos to Records (Patients)
* [Use Case 12: US 02.07.01](#02.07.01) Add New Comment to Records (Care Provider)
* [Use Case 13: US 02.08.01](#02.08.01) Add Timestamp to Records (Patients)
* [Use Case 14: US 02.09.01](#02.09.01) Show Photos in flow (Patients)
* [Use Case 15: US 02.10.01](#02.10.01) Slide show Photos(Patients;Animation)

**User Profile**
* [Use Case 16: US 03.01.01](#03.01.01) Show Patient Profile (Patients)
* [Use Case 16: US 03.01.02](#03.01.02) Show Patient Profile with Minimum Length of UserID (Patients;>=8)
* [Use Case 16: US 03.01.03](#03.01.03) Show Patient Profile with Contact Info. (Patients;Email Address/Phone No.)
* [Use Case 17: US 03.02.01](#03.02.01) Edit Contact Info (Patients)
* [Use Case 18: US 03.03.01](#03.03.01) Check Contact Info. via Username (Both)

**Searching**
* [Use Case 19: US 04.01.01](#04.01.01) Search keywords (Both;From All)
* [Use Case 20: US 04.02.01](#04.02.01) Search Geo-location (Both;From All)
* [Use Case 20: US 04.02.01](#04.02.01) Search Body-location (Both;From All)

**Patient Assigned**
* [Use Case 21: US 06.01.01](#06.01.01) List Patients (Care Provider;Assigned Patients Only)

**Care Provider**
* [Use Case 22: US 07.01.01](#07.01.01) Add Patients (Care Provider;Assigned Patients Only)
* [Use Case 22: US 07.01.02](#07.01.01) Browse Problems (Care Provider;Added Patients Only)
* [Use Case 22: US 07.01.03](#07.01.01) Add Records’ Comment (Care Provider;To Added Patients' Problems)

**Offline behavior**
* [Use Case 23: US 08.01.01](#08.01.01) Add/Edit in Offline (Patient;Auto Synchronize When Reconnect)

**Photographs**
* [Use Case 24: US 09.01.01](#09.01.01) Attach Photographs (Patient;Under Records)
* [Use Case 24: US 09.01.02](#09.01.02) Attach Photographs with Maximum Number of Photographs restriction (Patient;>=10)
* [Use Case 25: US 09.02.01](#09.02.01) View Photograph (Both;Under Records)
* [Use Case 26: US 09.03.01](#09.03.01) Restrict Photograph Size (Admin;<=65536 bytes)

**Geolocation and Maps**
* [Use Case 27: US 10.01.01](#10.01.01) Specify Geo-location (Patient;On Map)
* [Use Case 28: US 10.02.01](#10.02.01) View Geo-location (Patient;On Map)
* [Use Case 29: US 10.03.01](#10.03.01) View a map of records (Both;On Map)

**Body-locations**
合并重写US30,31,32
* [Use Case 30: US 11.01.01](#11.01.01) Upload front and back Body-location Photos (Patient;Front/Back)
* [Use Case 31: US 11.02.01](#11.02.01) Body-location Relative to Photos with a Point (Patient)
* [Use Case 32: US 11.03.01](#11.03.01) Upload body location Pictures with least limit (Patient;>=2)
* [Use Case 33: US 11.04.01](#11.04.01) View Body-location (Patient;Clear Indicator)

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.01.01">01.01.01/01.01.02/01.01.03</h4> |
| Name |  Problems Recording   |
| Participating Actors | Patient  |
| Goal | Add a problem that denoted with a title, date started, and a brief description |
| Trigger| User chooses to create a problem by click the image button "adding symbol" after the patient logins in  |
| Precondition| The user has an account and has completed the title and description |
| Postcondition| The problem has been added to the list of problems |
| Basic Flow| 1. System prompts for title, date started, and description|
|           | 2. User enters title [REQUEST]      |
|           | 3. User enters date [OPTIONAL]|
|           | 4. User enters description [REQUEST]|
|           | 5. User click submit button |
| Exceptions| 5. Missing title or description, or title/description length exceeds maximum |
|               | 5.1 Go back to 1|
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.02.01">01.02.01</h4> |
| Name |    Listview of Problems   |
| Participating Actors | Patients |
| Goal | User is able to view the problems with their titles, dates, and number of records  |
| Trigger| User logins in and can view a set of problems |
| Precondition| User has an account |
| Postcondition| System shows the list of problems |
| Basic Flow| 1. User logins in |
|           | 2. System shows the list of problems|
| Exception Flow| 1. User hasn't created any problems yet |
|               | 1.1 Give a toast to remind that there doesn't exist any problem|
| Related| 01.01.01/01.01.02/01.01.03 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.03.01">01.03.01</h4> |
| Name |    Problems Editing   |
| Participating Actors | Patients |
| Goal | User is able to edit the details for any one of his/her problems|
| Trigger| User chooses to edit one of the problems by click the image buttons “document symbol” in the middle of each listview |
| Precondition| User has existing problem to be edited |
| Postcondition| The chosen problem has been updated |
| Basic Flow| 1. User selects the problem that to be edited |
|           | 2. User clicks the edit button |
|           | 3. System jumps to the problems editing page with all old details filled in |
|           | 4. User edits details |
|           | 5. User clicks the submit button |
|           | 6. System jump back to the problem viewing page |
| Exception Flow| 5. Missing/Incorrect title/description |
|               | 5.1 Same as use case 1|
| Related| 01.01.01/01.01.02/01.01.03 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.04.01">01.04.01</h4> |
| Name |    Problems Deleting   |
| Participating Actors | Patients|
| Goal | User is able to delete a problem which belongs to him/her|
| Trigger| User click the image button "a recycle symbol" beside a problem |
| Precondition| The problem exists and belongs to this user|
| Postcondition| The target problem has been deleted from list and all records of this problem have been deleted as well|
| Basic Flow| 1. User clicks delete button beside a problem on a listview|
|           | 2. User confirms deleting |
|           | 3. System removes this problem and its records |
| Exception Flow| 1. The problem does not belong to the user |
|               | 1.1 The delete option is disabled|
|               | 3. User canceled deleting |
|               | 3.1 Go back to the list of problems and nothing has been changed |
| Related| 01.01.01/01.01.02/01.01.03 01.02.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.05.01">01.05.01</h4> |
| Name |    Adding records to Problem   |
| Participating Actors | Patients|
| Goal | User is able to add records to a problem|
| Trigger| User clicks the image button "adding symbol" in an editing problem page|
| Precondition| The problem exists and belongs to this user |
| Postcondition| Record(s) has been added to the selecting problem |
| Basic Flow| 1. User select and edit a problem from problem listview |
|           | 2. User chooses the record adding buttton |
|           | 3. System jumps to the record adding page |
|           | 4. User fills in the adding form and submit |
|           | 5. System adds new record to this problem |
| Exception Flow| 4. User cancels adding |
|               | 4.1 Go back to the list of problems and nothing has been changed |
| Related| 01.02.01 02.01.01 02.03.01 02.04.01 02.05.01 02.06.01 |
|<img width=250/>|<img width=750/>|




| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.01.01">02.01.01</h4> |
| Name |    Records Viewing   |
| Participating Actors | Patient; Care provider |
| Goal | To view all records for a specific problem|
| Trigger| User select a problem from problem listview|
| Precondition| The user has a account and some valid problem |
| Postcondition| A list of records has been displayed |
| Basic Flow | 1.User select a problem from problem listview page|
| | 2. System shows all a list of problems  |
|           | 3. User chooses a problems |
|           | 4. System shows its title, description, and all relative records in order |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related|  01.05.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.02.01">02.02.01</h4> |
| Name |    Records Adding   |
| Participating Actors | Patient |
| Goal | To add problem record to user profile |
| Trigger| User chooses to add a record by click image button "adding symbol" |
| Precondition| The user has a account |
| Postcondition| The problem record has been added to user profile |
| Basic Flow| 1. User click the image button "adding symbol" at right downward corner of problem editing page |
|           | 2. System brings the user to a new page about record information|
|           | 3. User enters some informations for record |
|           | 4. User clicks the submit button |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related|  01.05.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.03.01">02.03.01</h4> |
| Name |    Geo-location for Records   |
| Participating Actors | Patient |
| Goal | To add a geography location to records |
| Trigger| User chooses to add a geography location by click image button "locate symbol" at below of adding record page |
| Precondition| The user has a problem record |
| Postcondition| The geography location has been added to problem record  |
| Basic Flow| 1. User click the image button "locate symbol"|
|           | 2. System shows a map |
|           | 3. User clicks any location on the map |
|           | 4. System shows where did the user click |
|           | 5. User clicks the submit button |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related|  01.05.01|
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.04.01">02.04.01</h4> |
| Name |    Body Location for Record   |
| Participating Actors | Patient |
| Goal | To add a body location to records |
| Trigger| User chooses to add a body location by click image button with the words "select body-location" in adding record page |
| Precondition| The user has a problem record |
| Postcondition| The body location has been added to problem record  |
| Basic Flow| 1. User click select body location button|
|           | 2. System shows a body graph |
|           | 3. User clicks any part of body in the body graph and choose a gender |
|           | 4. System checks if user clicked a valid location |
|           | 5. System shows which part did the user click |
|           | 6. User clicks the submit button |
| Exception Flow| 4. User clicks outside of the body graph |
|                         |  4.1 go to 2 |
|                         |  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related|  01.05.01|
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.05.01">02.05.01</h4> |
| Name |    Title & Comment for Records  |
| Participating Actors | Patient |
| Goal | To add a title and comment to records |
| Trigger| User chooses to add a title & comment by input text in the center of adding record page |
| Precondition| The user has a problem record |
| Postcondition| The title & comment has been added to problem record |
| Basic Flow| 1. System prompts for title and comment |
|           | 2. User enters a title |
|           | 3. user enters a comment |
|           | 4. User clicks the submit button |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related| 01.05.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.06.01">02.06.01</h4> |
| Name |    Photos for Records   |
| Participating Actors | Patient |
| Goal | To add a photo to records |
| Trigger| User chooses to add a photo by click the image button "camera symbol" or "album symbol" in the below of adding record page|
| Precondition| The user has a problem record |
| Postcondition| The photo has been added to problem record |
| Basic Flow| 1. User click the image button "camera symbol" | 
|           | 2. System bring user to camera page|
|           | 3. User chooses take a photo |
|           | 4. System camera is turned on |
|           | 5. User takes a photo |
|           | 6. User clicks the submit button |
| Alternative Flow| 1. User click the image button "album symbol" |
|           | 1. System bring user to album page |
|           | 2. User chooses upload a photo |
|           | 3. System album is opened |
|           | 4. User chooses a photo |
|           | 5. User clicks the submit button |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related| 01.05.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.07.01">02.07.01</h4> |
| Name |    New Comment Records for Problems   |
| Participating Actors | Care provider |
| Goal | To add a comment to records of their patients |
| Trigger| User chooses to add a comment for patients by click the image button "add symbol"|
| Precondition| 1. The user's patient list is not empty |
|             | 2. The user selected patient has a problem record |
| Postcondition| The comment has been added to the selected patient's record |
| Basic Flow| 1. System shows a list of patient to choose |
|           | 2. User chooses one of the showing patient  |
|           | 3. System shows a list of problem records of this patient  |
|           | 4. User chooses one of the showing records  |
|           | 5. System shows the view of this records|
|           | 6. System prompts for a comment  |
|           | 7. User enters a comment  |
|           | 8. User clicks the submit button  |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related| 01.02.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.08.01">02.08.01</h4> |
| Name |    Timestamp for Records   |
| Participating Actors | Patient |
| Goal | To add a timestamp |
| Trigger| User chooses to add a timestamp by click the image button "clock symbol" |
| Precondition| The user has a problem record |
| Postcondition| The timestamp has been added to record |
| Basic Flow| 1. User click image button with symbol "clock" |
|           | 2. System shows a clock |
|           | 3. User chooses a time on the clock |
|           | 4. User clicks the submit button |
| Exception Flow|  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related| 02.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.09.01">02.09.01</h4> |
| Name |    Photo Flow   |
| Participating Actors | Patient  |
| Goal | To show a flow of all photo in time order |
| Trigger| User chooses to show photo flow by click the image button with word "R" for each record in the problem editing page |
| Precondition| The user has a problem record |
| Postcondition| All photos of selected problem record are displayed in time order |
| Basic Flow| 1. User click the image button with a word "R" |
| | 2. System bring the user to a record information page |
| | 3. System shows all photos in time ascending order in the below of that page|
| Exception Flow| - there is no photo for this problem records |
|                         |       System prompts there is no photo to display |
|                         |  - User clicks the cancel button |
|                         |       System returns the previous activity without saving |
| Related|  02.06.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.10.01">02.10.01</h4> |
| Name |    Photo Slideshow Mode   |
| Participating Actors | Patient  |
| Goal | To show a slideshow |
| Trigger| User chooses to show photo flow by click the image button "play symbol" |
| Precondition| The user has a problem record and the record has at least one photo|
| Postcondition| A slideshow are displayed |
| Basic Flow| 1. User click the image button with a symbol "play"|
|                 | 1. System shows the first photo |
|                 | 2. System pauses for one second |
|                 | 3. System shows the next photo if possible |
|                 | 4. System pauses for one second |
| Exception Flow|  - User clicks the cancel button |
|               |       System returns the previous activity without saving |
| Related| 02.06.01 02.09.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.01.01">03.01.01/03.01.02/03.01.03</h4> |
| Name |    Profile for Patients   |
| Participating Actors | Patient|
| Goal | User can have a profile with a unique userid and contact infomation|
| Trigger| User clicks patient profile button after they logins |
| Precondition| User has an account |
| Postcondition| User's profile has been shown|
| Basic Flow| 1. User clicks profile button |
|           | 2. System promotes for userid, phone number, and email address |
|           | 3. User edits information (OPTIONAL)|
|           | 4. User confirms changes |
|           | 5. System shows user's profile |
| Exception Flow| 3. Invalid information, such as a userid longer than 8 characters, invalid contact information |
|               | 3.1 System promotes invalid input and go back to 2 |
| Related| 03.02.01 03.03.01 |
|<img width=250/>|<img width=750/>|




| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.02.01">03.02.01</h4> |
| Name |  Contact Info. Editing |
| Participating Actors | Patient |
| Goal | Edit an existing patient's personal contact information, including phone number and email address |
| Trigger| Click the Profile button  |
| Precondition| Patient has an completed profile with completed profile |
| Postcondition| Contact information has been updated |
| Basic Flow | 1. Patient click “Edit my contact information”   |
|	| 2. System switches to “Edit Contact Information” page	|
|	| 3. System listes phone number textEditor and email address textEditor	|
|	| 4. Patient enters new phone number or email address	|
|	| 5. Patient submits new phone number or email address 	|
|   | 6. System update contact information	|
| Exceptions	| 5. Wrong form of Phone Number (not exactly 10 characters long) or wrong form of Email address (Does not contain "@*.*")   |
|               	| 5.1 System promotes patient that the entered contact information is invalid  |
|		| 4.2 Goto 3
| Related|  03.01.01/03.01.02/03.01.03|
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.03.01">03.03.01</h4> |
| Name |  Check Contact Info. via Username |
| Participating Actors | Patient or Provider |
| Goal | Display the contact information of an shown username  |
| Trigger|  Patient or Provider clicks an shown username  |
| Precondition| The contact information related to the username is completed (including valid phone number and email address) |
| Postcondition| Contact information of the shown username displayed  |
| Basic Flow	  | 1. Patient or Provider clicks an shown username   |
|         		  | 2. System promotes a dialog to display the contact information of the shown username	  |
| Exceptions	| 1. The information of the shown username is incompleted |
|		| 1.1 System promotes Patient or Provider that the chosen username missing phone number or email address  |
| Related| 03.01.01/03.01.02/03.01.03 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="04.01.01">04.01.01</h4> |
| Name |    Keyword Searching   |
| Participating Actors | Patient or Provider |
| Goal |Patient or Provider finds all records which contains all the keywords|
| Trigger| Patient or Provider clicks Search button	|
| Precondition|  Patient or Provider would like to search records by keywords	|
| Postcondition| On success, searched results displayed  |
| Basic Flow| 1.  Patient or Provider selects  “Keyword Search” sub-option     	|
|           | 2.  System switches “Keyword Search” page				|
|           | 3.  Patient or Provider  enters a set of keywords in textEditor 		|
|	| 4.  Patient or Provider submits keywords for searching			|
|           | 5.  System displays all records which contains the specified keywords	|
| Exceptions	| 3. The set of keywords specified by Patient or Provider is invalid (not English letter, keywords not separated by semicolon, empty keyword set )  |
|		| 3.1 System prompts user that  the current keyword entered is invalid 	 |
|		| 3.2 Goto 5															|
|		| 5. System cannot find records contain the keywords					|
|		| 5.1 System displays an empty page									| 
| Related| 01.02.01 02.01.01 |


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="04.02.01">04.02.01</h4> |
| Name |    Location Searching   |
| Participating Actors | Patient and Provider|
| Goal | Patient or Provider finds all records which  near the chosen body location / geo-location |
| Trigger|  Patient or Provider Clicks Search button |
| Precondition	|  1.Patient or Provider would like to search records by geo-location / body  geo-location |
|             	| 2.The GPS service is enabled					|
| Postcondition| On success,  searched results displayed 				|
| Basic Flow  	| 1.  Patient or Provider selects “Geo-Location Search”     		|
|           	| 2.  Patient or Provider picks up a location on map			|
|				| 3.  Patient or Provider submits the location					|
|          		| 4.  System displays all records which near the location 		|
| Alternative Flow 	| 1.1 Patient or Provider selects “Body Location Search”		|
|			| 1.2 Patient or Provider picks a body location on paper-doll	|
|			| 1.3 System displays all records which near the body location	|
| Exception Flow	| 2. GPS services is disable		  					|
|		   	| 2.1 System prompts user that  the GPS service is not enabled	|
|			| 2.2 Goto 2													| 	
|			| 3. Patient or Provider submits wihtout picking any location	|
|			| 3.1 System promote Patient or Provider to select a location	|
|			| 3.2 Goto 2													|
| Related| 01.02.01 02.01.01 |
|<img width=250/>|<img width=750/>|


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="06.01.01">06.01.01</h4> |
| Name |    Listview of Patients   |
| Participating Actors | Provider |
| Goal | View assigned patients |
| Trigger| Log in as Provider |
| Precondition	| 1. The identify of user is Provider 			|
|		| 2. Provider would like to check assigned patients	|
| Postcondition| 1. Display all assigned patients 			|	
| Basic Flow	| 1. System displays all assigned patients on the MainPage	|
| Related| 01.02.01 02.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="07.01.01">07.01.01</h4> |
| Name |   Patients Adding  |
| Participating Actors | Provider |
| Goal | Add patient  |
| Trigger| Click Add button |
| Precondition	| 1. The identify of current user is “Provider” 	|
|		| 2. There is a patient request to be added	| 
| Postcondition| On success, a patient is added to patient list |
| Basic Flow		| 1. System promotes to enter patient’s username  	|
|			| 2. Provider submits username of patient 		|
|			| 3. System adds the patient to patient list	|
| Exception Flow
|			| Username Exsiting Exception								|	
|			| 2 The entered username already in the assigned patients list  	|
|			| 2.1 System promotes that the username already exists		|
| 			| 2.2 Goto 2												|  
|			| Username Not Find	Exception								|
|			| 2. The entered username is not registered in database		|
|			| 2.1 System promotes that the username is not registered	|
|			| 2.2 Goto 2
| Related| 03.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="07.01.02">07.01.02</h4> |
| Name |   Problem Browsing |
| Participating Actors | Provider |
| Goal | System shows a list of problems for nay selected patient |
| Trigger|  Click a patient   |
| Precondition		| 1.The identify of current user is “Provider” 	|
|					| 2. The patient list is not empty				|
| Postcondition| Display the problems of a selected patient |
| Basic Flow	| 1. System displays the problems of the selected patient	 |
| Exception Flow 	| 1. The selected patient does not have any problem  |
|					| 2. System only display the patient's name and promote there is no problem | 
| Related| 01.02.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="07.01.03">07.01.03</h4> |
| Name |   Comment Records Adding  |
| Participating Actors | Provider |
| Goal | Add comment records  | 
| Trigger|  Click assigned patient's problem   |
| Precondition	| 1. The identify of current user is “Provider” |
|				| 2. The patient has at least one problem		|
| Postcondition| A new comment record has been successfully added to the problem  |
| Basic Flow	| 1. Provider clicks a problem  |
|		| 2. System displays details of the problem and its records 	|
|		| 3. Provider clicks “Add Comment Record” button  		|
|		| 4. System promotes Provider to enter comment record 	|
|		| 5. Provider enters comment record						|
|		| 6. Provider submits comment record  					|
|		| 7. System adds the comment record to records list with label “Provider” 	| 
| Exception Flow 
|			| Empty Comment Record Exception							|
|			| 6. Provider submits empty comment record   				|
|			| 6.1 System promote the comment record is empty			|
|			| 6.2 Goto 5												|
|			| Cancel Exception											|
|			| 1. Provider clicks Cancel button							|	|
|			| 2. Back to the problem information page					|
| Related| 02.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="08.01.01">08.01.01</h4> |
| Name |    Offline Adding/Editing |
| Participating Actors | Patient |
| Goal | Add or Edit problems and records while offline, and update the changes once reconnecting |
| Trigger	|
|			| Offline Edition	|
|			| Patient selects to add or edit problems and records|
|		 	| Synchronization	|
|			| Reconnecting network	|
| Precondition| User is offline |
| Postcondition| Changed problems or records has been synchronized once reconnect to the internet  |
| Basic Flow	| 1. Patient choose to add or edit problems and records when offline 	|	 
|		| 2. Sysrtem saves the changed problems or records into local file			|
|		| 3. Once reconnect to network, synchronizing local files to server
| Exception Flow	| 2. Internal Storage is full  |
|			| 2.1 System promote message “ The Storage is full. Please remove some data from your phone”  |
| Related| 01.01.01 01.03.01 02.01.01 02.02.01 02.07.01 |
|<img width=250/>|<img width=750/>|



| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID | <h4 id="09.01.01">09.01.01</h4> & <h4 id="09.01.02">09.01.02</h4> |
| Name |  attach photographs to records(optional)|
| Participating Actors | Patient |
| Goal | no more than 12 photographs successfully attached to records |
| Trigger| User clicks the image buttons with symbols “camera” or “album” while adding records|
| Precondition| At least one record exists in history; patient is in edit activity; patient is allowed to gain access of camera; no more than 12 photos has been attached to this record|
| Postcondition| at least one photograph successfully attached to a record; the total attached photographs are no more than 10|
| Basic Flow| 1. User clicks the image buttons with symbols “album”|
| |2. System album is opened|
| |3. User chooses a photo or more from albums|
| |4. User then clicks the submit button|
| |5. The system saved this photographs to records |
| Alternative Flow| 1. User clicks the image buttons with symbols “camera”|
| |2. System camera is turned on|
| |3. User takes a photo|
| |4. User clicks the submit button|
| |5. The system saves the photographs for records|
| Exception Flow| 1.1 User tries to add more than 12 photos|
| |1.2 System sets the submit button disabled|
| |4 User cancels adding|
| |4.1 System returns to the former pages. The photos are not saved|
| Related|  02.06.01 09.02.01 09.03.01 |
|<img width=250/>|<img width=750/>|


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.02.01">09.02.01</h4> |
| Name |  view attached photographs |
| Participating Actors | Patient or Care provider |
| Goal | Users are able to view attached photographs for a record |
| Trigger| User can click the button with symbol “R” of each record from a listview of records|
| Precondition| Patient and Care provider have access to add photographs to records  |
| Postcondition| attached photographs are showed |
| Basic Flow| 1. User clicks the button with symbol “R”|
| |2. System shows the attached photographs of the records in below of record detail page |
| |3. User can scroll up or down to see more photographs |
| Exception Flow| 1. There is no photo under this record |
| |1.1 Give a toast to remind the user there's no photo to be shown|
| Related| 09.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.03.01">09.03.01</h4> |
| Name |    Max attached photograph size   |
| Participating Actors |sys admin |
| Goal | All uploaded photographs should have size that under 65536 bytes |
| Trigger| when user is adding the photograph by click image button “camera” or “album” |
| Precondition| patient has access to add photographs to a record |
| Postcondition| The photograph that under a size, 65536 bytes can be successfully added |
| Basic Flow| 1. User click the button “camera” or “album”|
| |2. System opens album or turns on camera|
| |3. User choose take a photo from either camera or albums|
| |4. User click the submit button|
| |5. System will give a toast says that the photo is too large|
| |6. System will bring the user back to the page with button “add photograph” or “take photo”|
| Exception Flow|  |
| Related| 09.01.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.01.01">10.01.01</h4> |
| Name |    specify geo-location|
| Participating Actors | patient |
| Goal | User successfully specify a geo-location on a map for a record |
| Trigger| User clicks the image button with a symbol “location” while adding a record |
| Precondition| patient could add a record |
| Postcondition| a geo-location is successfully specified on this record as a part of addition details |
| Basic Flow| 1. User clicks the image button “location”|
| |2. System turns a map on|
| |3. User chooses a location from the map|
| |4. User clicks the submit button|
| |5. System saves the location to that record |
| Exception Flow| 3.1 User gives up adding geo-location|
|               | 3.1.1 System goes back to the previous page|
| |3.2 Invalid address |
| |3.2 System promotes that the address doesn't exist |
| |3.3 Go back to 3 |
| Related| 02.03.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.02.01">10.02.01</h4> |
| Name |    view geo-location   |
| Participating Actors |patient or care provider |
| Goal | User can view any geo-locations for a record, on a map |
| Trigger| When user clicks the image button with a word “R” to view the details of each record |
| Precondition| patient can view the existing records, care provider can view patient’s record |
| Postcondition| the geo-locations can be successfully presented |
| Basic Flow| 1. User clicks the image button with a word“R” for detail of a record|
| |2. System presents a series of geo-locations on the top of record detail page |
| Exception Flow| 1.1 No records was saved for this problem|
| |1.2 System gives a alert toast|
| Related| 02.03.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.03.01">10.03.01</h4> |
| Name |   view map of records   |
| Participating Actors | patient or care provider |
| Goal |User can see a map with all records are labeled for a patient |
| Trigger| patient clicks the button with a word “a map of all records” on his personal profile; Care provider clicks the image button with a symbol “location” of each patient from a listview of all patients after he login in|
| Precondition| at least one record exists; at least one record is specified with a location; User is able to access the information of records |
| Postcondition| System shows a map with all records are labeled|
| Basic Flow| 1. Users click the corresponding buttons|
| |2. System presents a map with all records with locations that have been saved by the user|
| Exception Flow| 1.1 No record for this problem|
||1.1.1 System gives an alert toast|
| |1.2 All records under this problem do not have geo-location |
||1.2.1 System gives an alert toast |
| Related| 02.03.01 |
|<img width=250/>|<img width=750/>|


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.01.01">11.01.01</h4> |
| Name |   upload front and back body-location photos  |
| Participating Actors | patient |
| Goal | User can upload front and back body-location photos |
| Trigger| User clicks the "select body location" button while adding his records|
| Precondition| patient can add his record |
| Postcondition| front and back body-location photos have been successfully added to patient’s records |
| Basic Flow| 1. User clicks the button “select body location”|
| |2. System prompts a paper-doll for user to choose a location |
| |3. User can chooses at least two body location photo from himself by click the two image button with implication symbol “add”|
| |4. User can also choose to add more photos to identify his body by click the button “more photo”| 
| |5. User clicks the save button|
| Exception Flow|  |
| Related| 02.04.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.02.01">11.02.01</h4> |
| Name |    body locations representation|
| Participating Actors | patient |
| Goal | a body location need to be presented by a body-location photo and a point location on the photo |
| Trigger|  User uploads a body location photo |
| Precondition| the patient can upload the body location photo under the requirement |
| Postcondition| the photos can clearly identify the “problem” part of that patient|
| Basic Flow| 1. User clicks the "select body location" button|
| |2. User saves the body location photo|
| |3. User uploads more photos about his own body|
| |4. User click the save button on top right corner|
| |5. System checks whether user has uploaded both sides' photo|
| Exception Flow|  |
| Related|  02.04.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.03.01">11.03.01</h4> |
| Name |    number of body location pictures   |
| Participating Actors |patient|
| Goal |the patient has at least 2 body location pictures.|
| Trigger| User clicks the two image buttons with implication symbol “add” after he select the body location from paper-doll|
| Precondition| the patient can add or edit his records|
| Postcondition| patient has the records that have at least 2 body location pictures |
| Basic Flow| 1. User clicks the buttons with implication symbol “add”|
| |2. System asks user to use either a camera or album|
| |3. User chooses to upload photo from album|
| |4. User selects a photo from album|
| |5. User clicks the confirm button|
| |6. System saves that photo as reference of body location for the record|
| |7. User can choose to add one more photo by redo the whole process|
| Alternative Flow| 1. User chooses to take a photo|
| |2. User takes a photo from camera|
| |3. User clicks the confirm button|
| |4. System saves that photo as reference of body location for the record |
| Exception Flow|  |
| Related| 02.04.01 |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.04.01">11.04.01</h4> |
| Name |    body locations representation|
| Participating Actors | patient |
| Goal | a body-location photo and a point location on the photo can effectively identify the body locations required by patient   |
| Trigger| User clicks image button with a symbol"document" in record detail page |
| Precondition| User can upload the body location photo under the requirement |
| Postcondition| the photos can clearly identify the “problem” part of that patient|
| Basic Flow| 1. User clicks image button with a symbol"document" |
| |2. System checks whether user has both two kinds of photos(body location photo and more specific photo to that body location photo )|
| |3. If yes, System toasts that you have both photos for this records |
| Alternative Flow|3.1 If no, System reminds the user to upload the photos they need|
| |3.2 System does not allow the user to view photos till he have both photos submitted|
| Exception Flow|  |
| Related| 02.04.01 |
|<img width=250/>|<img width=750/>|

| WOW FACTOR |
|----------|
| 1. Gorgeous UI with dazzling colours and visualized button design|
| 2. Users are allowed to upload multiple photos with a simple tap|
| 3. System double checks for deleting confirmation in case the users accidentally delete their data|
| 4. All records which under different problems are labeled by various colours so that users can easily distinguish|
| 5. Precise body model for user to mark their problems conveniently|
|<img width=250/>|<img width=750/>| 