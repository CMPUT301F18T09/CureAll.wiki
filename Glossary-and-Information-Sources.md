Our app is used to provide a platform for both patients who require health advice and care providers who provide professional health service. The user cases and UI are originally designed by CMPUT301F18T09 after we studied several successful applications such as Google search and Airbnb. 

**Glossary and Information Sources**

**_Account_** 	  
Create by either a patient or a care provider who intend to use this app, user could use their account to log in this app

| Name |    Glossary |
|----------|-------------|
| Account|    Create by either a patient or a care provider who intend to use this app, user could use their account to log in this app   |
|<img width=250/>|<img width=750/>|

**_profile_**		  
A storage of a username and other information that can be connected to a User.

**_User_**     	  
A user can be either a patient or care provider who has a registered account.

**_Patient_** 	  
A user who is seeking help for their health problem.

**_Care provider_** 

A user who is able to provide diagnosis feedback based on patient’s problem records.

**_Problem_**	  
A health issue that a patient can create.

**_Description_**     
A statement that describes the brief information about problem. 

**_Record_** 

The information can be used to provide more details to a problem.

**_comments_**      
A detailed interpretation of each record.

**_Photo_** 	  
A photo can be upload from album or taken from camera, saved with each record.

**_GeoLocation_** 

A geographical location display by map and/or detailed address, saved with each record.

**_Body Location_** 

A human body model display by paper-cut-doll model, saved with each record.

**_Assigned_** 	  
A care provider adds patient information to become patient’s assigned care provider.

**_Feedback_** 

A care provider can adds feedback to help patients with their health problem.

`
`
`
`
`

------**The generalized rules and key terms are listed below:**------


****Task****:

This is an app for patients to provide their health issues and evidence to seek help online; and for care providers to gather and manage patients’ issues so that they can provide professional advice for those patients. The attributes and UI for patients and care providers are different.


****Problem****:

A problem is created by a signed patient only, and care provider can add feedback only for their assigned patient. 


****Feedback****:

A feedback is written by care provider to his/her assigned patient’s problem. Any feedback can be viewed by both patients and care providers. A feedback specified by following:

**_Patient_**: Patient can view feedback after his/her care provider written down feedback for his/her problem. Patient can not edit feedback.

**_Care provider_**: care provider can write feedback for his/her patients’ problem after he/she made diagnosis. Care provider can edit feedback for his/her assigned patient’s problem any times.

****User:****

A user is any user who is logged into our system. They can be in either of the two states:

Patient - A state in which the user can create and manage their problem, looking for care provider who will give feedback to their problem.

Care provider - A state in which the user can add(assigned) patient, and give feedback depends on the patient’s problem description. 

A user must be in either the patient or care provider view. Views are clearly distinguished by different theme, and a user can switch view by login to different role. Below are the key interactions and UI components of the Task patient and care provider.
 
Login View:
 UI options and actions available to a user to sign in/ sign up either a patient or a care provider.

UI VIEWS:
1. Login options view: The detailed UI and fields that show to the new users and existing users.

2. Sign up as patient view:  The detailed UI and fields that show to the new patient.

3. Sign up as care provider view: The detailed UI and fields that show to the new care provider.

4. Sign in as patient view: The detailed UI and fields that show to the existing patient.

5. Sign in as care provider view: The detailed UI and fields that show to the existing care provider.


Patient View:
 The UI options and actions available to a user in the patient state


UI VIEWS

* Patient Main View: The detailed UI that show to the patient

* Patient profile View: The detailed  UI that show to the patient

* Patient Search View:A dialogue of tasks view determined by a search

* Patient Add View:The detailed UI and fields that show to the patient about adding comment

* Patient History View:The detailed UI and fields that show to the patient about looking his/her problem history

* Patient Feedback View:The detailed UI that show to the patient about his/her problem feedback

ACTIONS

* Open profile: Click top left menu button to open a profile view, available for patient only.

* Search: Click bottom left search sign to open a dialogue and chose searching type

* Add: Click button bottom right plus sign to open a view and type in details, available for patient only.

* Look history: Click button on the middle list to view record history. 

* Delete: Click recycle button at the end of each problems to delete current problem,, available for patient only.

* Look feedback: Click top right folder button  to open a view to read feedback, available for patient only.



Care provider View: 
The UI options and actions available to a user in the care provider state

UI VIEWS

* Care provider Main View: The detailed UI that show to the care provider

* Care provider chose patient View: The detailed UI that show to the care provider that patients list

* Care provider browse problem View:The detailed UI that show to the care provider that patient’s problem history

* Care provider browse record View:The detailed UI that show to the care provider that all titles about patient’s problem

* Care provider browse detail View: The detailed information and UI that show to the care provider

* Care provider add common View:The detailed field that shows to the care provider to provide feedback to patient’s problem

* Care provider Search View:A dialogue of tasks view determined by a search

* Care provider Add patient View:The detailed UI and fields that show to the care provider to add patient

* Care provider looks geolocation View:A map that shows to the care provider to browse geolocation where patients recorded their problems. 
 
ACTIONS

* Browse patient: In “Care provider chose patient View”,click patient name to browse his/her problems, available for care provider only.

* Browse problem: In “Care provider browse problem View”, click problem name to view all titles about selected problem, available for care provider only.

* Browse record: In “Care provider browse record View”, click “R” button for each title to view all recorded details about selected title, available for care provider only.

* Add common: In “Care provider browse record View”, click “plus sign” to open a view that allows care provider to edit feedback to specific record, available for care provider only.

* Search: In “Care provider chose patient View”, Click search sign button to open a dialogue and chose searching type	

* Add patient: In “Care provider chose patient View”, Click plus sign button to open a dialogue which allows care provider to add patient by name, available for care provider only.

* Look geolocation: In “Care provider chose patient View”, Click location pin button to open a map that recorded all records location about selected patient.
	
 
_** license**_

CMPUT301F18T09/CureAll is licensed under the
Apache License 2.0
A permissive license whose main conditions require preservation of copyright and license notices. Contributors provide an express grant of patent rights. Licensed works, modifications, and larger works may be distributed under different terms and without source code.





### Copyright (C) 2018 Fangpei Chen, Jialin Xie, Lanfang Zhang, Leo Hong, Ruiqin Pi, Xianhang Li

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.> 

