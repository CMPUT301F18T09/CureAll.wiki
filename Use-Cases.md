**Task Basics**
* [Use Case 1: US 01.01.01](#01.01.01) Problems Recording (Patients;Title/Date Started/Brief Description)
* [Use Case 1: US 01.01.02](#01.01.02) Maximum Length of Title (Patients;Len>=30)
* [Use Case 1: US 01.01.03](#01.01.03) Maximum Length of Description (Patients;Len>=300)
* [Use Case 2: US 01.02.01](#01.02.01) Listview of Problems (Patients;Each with Titles/Dates/NumRecords)
* [Use Case 3: US 01.03.01](#01.03.01) Problems Editing (Patients;Any Problem)
* [Use Case 4: US 01.04.01](#01.04.01) Problems Deleting (Patients)
* [Use Case 5: US 01.05.01](#01.05.01) Adding records to Problem (Patients;Photos/Locations/Comments)

**Record Details**
* [Use Case 6: US 02.01.01](#02.01.01) Records Viewing (Both;Title/Description/Photo)
* [Use Case 7: US 02.02.01](#02.02.01) Records Adding (Patient)
* [Use Case 8: US 02.03.01](#02.03.01) Geo-location for Records (Patients)
* [Use Case 9: US 02.04.01](#02.04.01) Body Location for Records (Patients)
* [Use Case 10: US 02.05.01](#02.05.01) Title & Comment for Records (Patients)
* [Use Case 11: US 02.06.01](#02.06.01) Photos for Records (Patients)
* [Use Case 12: US 02.07.01](#02.07.01) New Comment Records for Problems (Care Provider)
* [Use Case 13: US 02.08.01](#02.08.01) Timestamp for Records (Patients)
* [Use Case 14: US 02.09.01](#02.09.01) Photos Taking (Patients)
* [Use Case 15: US 02.10.01](#02.10.01) Photo Slideshow Mode (Patients;Animation)

**User Profile**
* [Use Case 16: US 03.01.01](#03.01.01) Unique UserID & Contact Info. (Patients)
* [Use Case 16: US 03.01.02](#03.01.02) Minimum Length of UserID (Patients;>=8)
* [Use Case 16: US 03.01.03](#03.01.03) Contact Info. (Patients;Email Address/Phone No.)
* [Use Case 17: US 03.02.01](#03.02.01) Contact Info. Editing (Patients)
* [Use Case 18: US 03.03.01](#03.03.01) Check Contact Info. via Username (Both)

**Searching**
* [Use Case 19: US 04.01.01](#04.01.01) Keywords Searching (Both;From All)
* [Use Case 20: US 04.02.01](#04.02.01) Geo-location Searching (Both;From All)
* [Use Case 20: US 04.02.01](#04.02.01) Body-location Searching (Both;From All)

**Patient Assigned**
* [Use Case 21: US 06.01.01](#06.01.01) Listview of Patients (Care Provider;Assigned Patients Only)

**Care Provider**
* [Use Case 22: US 07.01.01](#07.01.01) Patients Adding (Care Provider;Assigned Patients Only)
* [Use Case 22: US 07.01.01](#07.01.01) Problem Browsing (Care Provider;Added Patients Only)
* [Use Case 22: US 07.01.01](#07.01.01) Comment Records Adding (Care Provider;To Added Patients' Problems)

**Offline behavior**
* [Use Case 23: US 08.01.01](#08.01.01) Offline Adding/Editing (Patient;Auto Synchronize When Reconnect)

**Photographs**
* [Use Case 24: US 09.01.01](#09.01.01) Photographs Attaching (Patient;Under Records)
* [Use Case 24: US 09.01.02](#09.01.02) Maximum Number of Photographs (Patient;>=10)
* [Use Case 25: US 09.02.01](#09.02.01) Photograph Viewing (Both;Under Records)
* [Use Case 26: US 09.03.01](#09.03.01) Photograph Size (Admin;<=65536 bytes)

**Geolocation and Maps**
* [Use Case 27: US 10.01.01](#10.01.01) Geo-location Specifying (Patient;On Map)
* [Use Case 28: US 10.02.01](#10.02.01) Geo-location Viewing (Patient;On Map)
* [Use Case 29: US 10.03.01](#10.03.01) Records with Geo-location Viewing (Both;On Map)

**Body-locations**
* [Use Case 30: US 11.01.01](#11.01.01) Photos Uploading (Patient;Front/Back)
* [Use Case 31: US 11.02.01](#11.02.01) Body-location Relative to Photos with a Point (Patient)
* [Use Case 32: US 11.03.01](#11.03.01) Body-location Pictures (Patient;>=2)
* [Use Case 33: US 11.04.01](#11.04.01) Body-location Viewing (Patient;Clear Indicator)

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.01.01">Use Case 1</h4> |
| Name |  Problems Recording   |
| Participating Actors | Patient  |
| Goal | Add a problem that denoted with a title, date started, and a brief description |
| Trigger| User chooses to create a problem |
| Precondition| The user has an account and has completed the title and description |
| Postcondition| The problem has been added to the list of problems |
| Basic flow| 1. System prompts for title, date started, and description|
|           | 2. User enters title [REQUEST]      |
|           | 3. User enters date [OPTIONAL]|
|           | 4. User enters description [REQUEST]|
|           | 5. User click submit button |
| Exceptions| 1. Missing title |
|               | 1.1. Ask for title again|
|               | 2. Title length exceeds maximum |
|               | 2.1. Ask for title again|
|               | 3. Missing description |
|               | 3.1. Ask for description again|
|               | 4. Description length exceeds maximum |
|               | 4.1. Ask for description again|
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.02.01">Use Case 2</h4> |
| Name |    Listview of Problems   |
| Participating Actors | Patients |
| Goal | User is able to view the problems with their titles, dates, and number of records  |
| Trigger| User chooses to view the records |
| Precondition| User has an account |
| Postcondition| System shows the list of problems |
| Basic flow| 1. User click the show button|
|           | 2. System shows the list of problems|
| Exception Flow| 1. User hasn't created any problems yet |
|               | 1.1 Give a toast to remind that there doesn't exist any problem|
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.03.01">Use Case 3</h4> |
| Name |    Problems Editing   |
| Participating Actors | Patients |
| Goal | User is able to edit the details for any one of his/her problems|
| Trigger| User chooses to edit one of the problems |
| Precondition| User has existing problem to be edited |
| Postcondition| The chosen problem has been updated |
| Basic flow| 1. User selects the problem that to be edited |
|           | 2. User clicks the edit button |
|           | 3. System jumps to the problems creating page with all old details filled in |
|           | 4. User edits details |
|           | 5. User clicks the submit button |
|           | 6. System jump back to the problem viewing page |
| Exception Flow| 1. Missing/Incorrect title/description |
|               | 1.1 Same as use case 1|
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.04.01">Use Case 4</h4> |
| Name |    Problems Deleting   |
| Participating Actors | Patients|
| Goal | User is able to delete a problem which belongs to him/her|
| Trigger| User select a problem and confirm deleting |
| Precondition| The problem exists and belongs to this user|
| Postcondition| The target problem has been deleted from list and all records of this problem have been deleted as well|
| Basic flow| 1. User clicks a problem |
|           | 2. User clicks delete option |
|           | 3. User confirms deleting |
|           | 4. System removes this problem and its records |
| Exception Flow| 1. The problem is not belong to the user |
|               | 1.1 The delete option is disabled|
|               | 2. User canceled deleting |
|               | 2.1 Go back to the list of problems and nothing has been changed |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.05.01">Use Case 5</h4> |
| Name |    Adding records to Problem   |
| Participating Actors | Patients|
| Goal | User is able to add records to a problem|
| Trigger| User clicks adding record while selecting a problem which belongs to him/her |
| Precondition| The problem exists and belongs to this user |
| Postcondition| Record(s) has been added to the selecting problem |
| Basic flow| 1. User selects a problem which belongs to him/her |
|           | 2. User chooses the record adding option |
|           | 3. System jumps to the record adding page |
|           | 4. User fills in the adding form and submit |
|           | 5. System adds new record to this problem |
| Exception Flow| 1. The problem is not belong to the user |
|               | 1.1 The record adding option is disabled|
|               | 2. User cancels adding |
|               | 2.1 Go back to the list of problems and nothing has been changed |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.04.01">01.04.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.05.01">01.05.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.01.01">02.01.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.02.01">02.02.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.03.01">02.03.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.04.01">02.04.01</h4> |
| Name |    Body Location for Record   |
| Participating Actors | Patient |
| Goal | To add a body location to records |
| Trigger| User choose to add a body location |
| Precondition| The user has a problem record |
| Postcondition| The body location has been added to problem record  |
| Basic flow| 1. System shows a body graph |
|           | 2. User click any part of body in the body graph |
|           | 3. System check user clicked a valid location |
|           | 4. System shows what did the user click |
|           | 5. User click the submit button |
| Exception Flow| User click outside of the body graph |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.05.01">02.05.01</h4> |
| Name |    Title & Comment for Records  |
| Participating Actors | Patient |
| Goal | To add a title and comment to records |
| Trigger| User choose to add a title & comment |
| Precondition| The user has a problem record |
| Postcondition| The title & comment has been added to problem record |
| Basic flow| 1. System prompts for title and comment |
|           | 2. User enter a title |
|           | 3. user enter a comment |
|           | 4. User click the submit button |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.06.01">02.06.01</h4> |
| Name |    Photos for Records   |
| Participating Actors | Patient |
| Goal | To add a photo to records |
| Trigger| User choose to add a photo |
| Precondition| The user has a problem record |
| Postcondition| The photo has been added to problem record |
| Basic flow| 1. System prompts user to take a photo or upload a photo |
|           | 2. User choose take a photo |
|           | 3. System camera is turned on |
|           | 4. User take a photo |
|           | 5. User click the submit button |
| Alternative flow| 1. System prompts user to take a photo or upload a photo  |
|           | 2. User choose upload a photo |
|           | 3. System album is opened |
|           | 4. User choose a photo |
|           | 5. User click the submit button |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.07.01">02.07.01</h4> |
| Name |    New Comment Records for Problems   |
| Participating Actors | Care provider |
| Goal | To add a comment to records of their patients |
| Trigger| User choose to add a comment for patients |
| Precondition| 1. The user's patient list is not empty |
|             | 2. The user selected patient has a problem record |
| Postcondition| The comment has been added to the selected patient's record |
| Basic flow| 1. System shows a list of patient to choose |
|           | 2. User choose one of the showing patient  |
|           | 3. System shows a list of problem records of this patient  |
|           | 4. User choose one of the showing records  |
|           | 5. System shows the view of this records|
|           | 6. System prompts for a comment  |
|           | 7. User enter a comment  |
|           | 8. User click the submit button  |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.08.01">02.08.01</h4> |
| Name |    Timestamp for Records   |
| Participating Actors | Patient |
| Goal | To add a timestamp |
| Trigger| User choose to add a timestamp |
| Precondition| The user has a problem record |
| Postcondition| The timestamp has been added to record |
| Basic flow| 1. System shows a clock |
|           | 2. User choose a time on the clock |
|           | 3. User click the submit button |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.09.01">02.09.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="02.10.01">02.10.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.01.01">03.01.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.01.02">03.01.02</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.01.03">03.01.03</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.02.01">03.02.01</h4> |
| Name |  Profile   |
| Participating Actors | Patient |
| Goal | Edit an existing patient's personal contact information, including phone number and email address |
| Trigger| User clicks profile button on the top-left corner, then choose "Edit Contact Information" option  |
| Precondition| The user has an completed profile (including user name, user id, phone number and email address |
| Postcondition| profile has been updated |
| Basic flow| 1. User clicks profile button   |
|           | 2. Switching to Edit User Contact Information page      |
|           | 3. User can click the text of "Phone number" or "Email Address" to change their content      |
|           | 4. After editing contact information, user can click "Save and Confirm" button on the bottom of the page to update the contact information|
| Exceptions| 1. Wrong form of Phone Number (not exactly 10 characters long)  |
|               | 2. Wrong form of Email address (Does not contain "@*.*") |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="03.03.01">03.03.01</h4> |
| Name |  Profile   |
| Participating Actors | Patient and Provider |
| Goal | Display the contact information of an shown username  |
| Trigger| User click an shown username  |
| Precondition| The contact information related to the username is completed (including valid phone number and email address |
| Postcondition| System shows the contact information of the shown username |
| Basic flow| 1. User clicks an shown username   |
|           | 2. Pop-up a dialog which shows the information of the shown username      |
| Exceptions| 1. The information of the shown username is incompleted |
|		| 1.1 Give a toast reminding if the corresponding contact information of the shown username is incompleted (missing phone number or email address)  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="04.01.01">04.01.01</h4> |
| Name |    Keyword Searching   |
| Participating Actors | Patient and Provider |
| Goal | Return all records which contains all keywords|
| Trigger| User Clicks “Menu” button on the top-left corner. Then choose “Search” option, which has 3 sub-options: keywords search, location search and body search|
| Precondition| The user has an account |
| Postcondition| Display searched results  |
| Basic flow| 1. User clicks Menu on the top-left corner  |
|           | 2.  User choose “Search” option     |
|           | 3.  User choose “Keyword Search” sub-option     |
|           | 4. Switch to “Keyword Search” page|
|           | 5. User inputs a set of keyword|
|           | 6. Display all records which contains the specified keywords|
| Exceptions| 3. The set of keywords inputted by user is invalid (not English letter, keywords not separated by comma)  |
|               | 3.1 System prompts user that  the current keyword inputted is invalid |
| Related|  |


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="04.02.01">04.02.01</h4> |
| Name |    Geo-Searching   |
| Participating Actors | Patient and Provider|
| Goal | Display all records which near the chosen body location/ geo-location |
| Trigger|  User Clicks “Menu” button on the top-left corner, and choose “Search” option, then choose Geo-Location Search or Body Location search sub-option.|
| Precondition|  1.the user has an account |
|               | 2.The GPS is enabled |
| Postcondition| Display searched results |
| Basic flow| 1. User clicks Menu on the top-left corner  |
|           | 2.  User choose “Search” option     |
|           | 3.  User choose “Location Search” / “Body Location Search” sub-option     |
|           | 4.  User choose a location from map / from a part of paper-doll     |
|           | 5.  Switch to “Display Search” page and display results searched by chosen location/ body part |
| Exception Flow| 4. GPS services is not enabled  |
|		   | 4.1 System prompts user that  the GPS service is not enabled |
| Related|  |
|<img width=250/>|<img width=750/>|


| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="06.01.01">06.01.01</h4> |
| Name |    View Patients   |
| Participating Actors | Provider |
| Goal | View a list of patients which are assigned to the provider |
| Trigger| Click top-left corner of app bar, then choose “Patients” option on the drop-down menu  |
| Precondition| 1. The identify of user is Provider |
| Postcondition| 1. Display all assigned patients |
| Basic flow	| 1. Provider clicks top-left corner  |
|		| 2. Pop-up a drop-down menu, then choose “Patient” option|
|		| 3. Switch to “Patients” page |
|		| 4. All existing patients are listed on the page.    |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="07.01.01">07.01.01</h4> |
| Name |   Edit Patients  |
| Participating Actors | Provider |
| Goal | Edit  |
| Trigger|    User Clicks “Menu” button on the top-left corner, then choose “Patient” option|
| Precondition| The identify of current user is “Provider” |
| Postcondition| A new patients added to assigned patient list |
| Basic flow	| 1. Provider clicks top-left corner  |
|		| 2. Pop-up a drop-down menu, then choose “Patient” option|
|		| 3. Switch to “Patients” page |
|		| 4. Patients page lists all existing assigned patients with an “Add” button and “Back” button on the bottom of the page |
|		| 5. If provider click “Add” button on the bottom of “Patient” page |
|		| 6. Provider inputs the information of new assigned patient |
|		| 7. A new patient added to the existing patient list |
|		| 8. If Provider click any patient on the patient list, switch to main page which displays the problem of the patient |
|		| 9. Provider can click any problem listed of the patient  |
|		| 10. Switch to Problem page which lists all records of the problem |
|		| 11. Provider can edit (including add new comment, or edit existing comment) of any record by clicking “Edit feedback” option on the left of each record |
| Exception Flow| 6. The input information of assigned patient is not valid (  | 
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="08.01.01">08.01.01</h4> |
| Name |    centered   |
| Participating Actors | right-aligned |
| Goal | right-aligned |
| Trigger|  |
| Precondition|  |
| Postcondition|  |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.01.01">09.01.01</h4> |
| Name |  attach photographs to records(optional)|
| Participating Actors | Patient |
| Goal | photographs successfully attached to records |
| Trigger| The user can click the button “Add photographs” when he is editing the records|
| Precondition| At least record is exist in history; patient is in edit activity; patient is able to gain access of camera|
| Postcondition| at least one photograph successfully attached to a record|
| Basic flow| 1. Patient click the “add photograph” buttons |
|           | 2. ...|
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.01.02">09.01.02</h4> |
| Name |    maximum number of attached photographs |
| Participating Actors | patient|
| Goal | The max number of photographs attached to a record is 10 |
| Trigger| Once patient click “Add photograph” button |
| Precondition| there are already 10 photographs attached to this selected record |
| Postcondition| the number of photographs attached to this record is less or equal than 10|
| Basic flow| 1. ... |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.02.01">09.02.01</h4> |
| Name |  view attached photographs |
| Participating Actors | Patient or Care provider |
| Goal | Patient and Care provider are able to view attached photographs for a record |
| Trigger| Patient and Care provider can click the button “view photograph” inside the record information page|
| Precondition| Patient and Care provider have access to add photographs to records  |
| Postcondition| attached photographs are showed |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="09.03.01">09.03.01</h4> |
| Name |    Max attached photograph size   |
| Participating Actors |sys admin |
| Goal | All uploaded photographs should have size that under 65536 bytes |
| Trigger| when patient is adding the photograph by click “add photograph” button |
| Precondition| patient has access to add photographs to a record |
| Postcondition| The photograph that under a size, 65536 bytes can be successfully added |
| Basic flow| 1. ... |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.01.01">10.01.01</h4> |
| Name |    specify geo-location|
| Participating Actors | patient |
| Goal | patient can successfully specify a geo location on a map of a record |
| Trigger| patient click the button like “choose a location” when he is editing or adding a record |
| Precondition| patient could add or edit a record |
| Postcondition| a geo-location is successfully specified on this record as a part of addition details |
| Basic flow| 1. ... |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.02.01">10.02.01</h4> |
| Name |    view geo-location   |
| Participating Actors |patient or care provider |
| Goal | patient or care provider can view any geo-location for a record, on a map |
| Trigger|  Both patient or care provider click the button such as “view location”|
| Precondition| patient can edit the existing records, care provider can view patient’s record |
| Postcondition| the geo-location can be successfully presented |
| Basic flow| 1.. |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="10.03.01">10.03.01</h4> |
| Name |   view map of records   |
| Participating Actors | patient or care provider |
| Goal |patient or care provider can see a map of all records for a patient (that have locations) |
| Trigger| Both patient and care provider click the buttons such as “view map” |
| Precondition| at least one records exist; at least one record is specified with a location; both patient and care provider are able to access the information of records |
| Postcondition| the map of all records with locations for a patient can be shown|
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.01.01">11.01.01</h4> |
| Name |   upload front and back body-location photos  |
| Participating Actors | patient |
| Goal | patient upload front and back body-location photos |
| Trigger| patient clicks the “select body location button” when patient is adding or editing his records|
| Precondition| patient can add or edit his record |
| Postcondition| front and back body-location photos can successfully added to patient’s records |
| Basic flow| 1 ... |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.02.01">11.02.01</h4> |
| Name |    body locations representation|
| Participating Actors | patient |
| Goal | a body-location photo and a point location on the photo can effectively identify the body locations required by patient   |
| Trigger| when patient upload a body location photo |
| Precondition| the patient can upload the body location photo under the requirement |
| Postcondition| the photos can clearly identify the “problem” part of that patient|
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.03.01">11.03.01</h4> |
| Name |    number of body location pictures   |
| Participating Actors |patient|
| Goal |the patient has at least 2 body location pictures.|
| Trigger| patient clicks the “select body location button” when patient is adding or editing his records |
| Precondition| the patient can add or edit his records|
| Postcondition| patient has the records that have at least 2 body location pictures |
| Basic flow|  |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|<img width=250/>|<img width=750/>|

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="11.04.01">11.04.01</h4> |
| Name |    body locations representation|
| Participating Actors | patient |
| Goal | a body-location photo and a point location on the photo can effectively identify the body locations required by patient   |
| Trigger| when patient upload a body location photo |
| Precondition| the patient can upload the body location photo under the requirement |
| Postcondition| the photos can clearly identify the “problem” part of that patient|
| Basic flow| 1 ... |
| Alternative flow| |
| Exception Flow|  |
| Related|  |
|< img width=250/>|< img width=750/>|