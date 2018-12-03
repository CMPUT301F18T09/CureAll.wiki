## October 17 - October 22
- Outlines the problem
	- Requirements Specification
	- User Interface Mockup and Storyboard
	- Release Planning
	- Glossary and Information Sources

## October 22 - November 2
- Object-Oriented Analysis and Design
- Unit Testing
	
## November 2- November 11 
- Tackles riskier tasks
	- Picking specific body location is considered hard to be implmented, so it it necessary to discuss it during meeting
- Implementing Basic Classes
	- Patient
	- Provider
	- Problem
	- Record
	- Perofile
- UI Design
	- Login 
	- Sign up
	- User Profile
	- Patient main 
	- AddProblem 
	- Problem 
	- BodyLocation Picking
	- FrontBackPhoto taking
	- Geo-location Picking
- Functionality Implementation
	- Add new problem
		- US 01.01.01
		- US 01.01.02
		- US 01.01.03
	- View problems
		- US 01.02.01
	- Edit problems
		- US 01.03.01
	- Delete problem
		- US 01.04.01
        - Add new Record
		- US 01.05.01
	- View existing records
		- US 2.01.01
        - View list of problems of a patient
		- US 07.01.01
	- View list of records of a given problem
		- US 07.01.02
		- US 09.02.01
	- Add comment records to problem
		- US 07.01.03
        - Picking specific body location from a paper-cut doll
		- US 11.02.01
		- US 11.04.01
	- Taking photo for a specific body location
		- US 11.03.01
	
	
## November 11- November 20
- Tackles riskier tasks
	- Discuss data transposition between activities
- UI Design
	- Provider main page
	- PatientProblem page
	- WriteComment page
	- Record 
	- RecordDetail 
	- AddRecord 
	- PhotoTaking
	- ChoosingPicture
	- PhotoAnimation
- Functionality Implementation
	- Edit record
		- US 08.01.01
	- Taking photo
		- US 02.06.01
	- Taking consistent photos
		- US 02.09.01
	- Slideshow mode 
		- US 02.10.01

## November 21- November 28
- Tackles riskier tasks
	- Discuss wow factor implementation and design pattern
- UI Design
	- Geo-location search
	- Body-location search

- Functionality Implementation
	- Search records by specifying a geographical location
		- US 04.02.01
	- Search records by specifying a body location
		- US 04.02.01

## November 29 - December 3rd

- Tackles Riskier Tasks
	- Discuss video recording and software presentation
	- Double check if all use cases have been indeed implemented

- Addressing Feedback
	- “WOW” Factor
		- Photo files are encrypted into long string while text files are encrypted by moving bits.
	- Test Cases
		- Tested server data communication (elastic search).
		- Care provider test scenarios have been implemented and passed.
		- TDD now followed.

- Functionality Implementation
	- Encrypt user information, including both of text and images
		- “WOW” Factor
	- Offline mode available; Data synchronization
		- US 08.01.01
	- QR code scanner and generator (can add patient and login)
		- US 03.06.01, 03.07.01 
	- Remove body location
		- US 11.07.01
	- Save body location locally while offline
		- US 11.09.01
        
- Implement new US:
	- when making a record patient can choose from available body locations to associate with a photo or a record.
		- US 11.05.01 *new*
	- patient can add body location photos.
		- US 11.06.01 *new*
	- patient can remove body location photos.
		- US 11.07.01 *new*
	- patient can label body location photos.
		- US 11.08.01 *new*
	- body-location photos stored locally on device.
		- US 11.09.01 *new*
	- Sysadmin can use a Free/Libre Open Source Software service-side tool to host this application.
		- US 12.01.01 *new*





------------------
assessment form
	
Use Case specifications	Leo Hong | Jialin Xie | Fangpei Chen | Ruiqin Pi |Xiangang Li

User Interface Mockup and Storyboard	Lanfang Zhang | Fangpei Chen 

Release Planning	Fangpei Chen

Glossary and Information Sources	Xianhang Li | JiaLin Xie
	
Lanfang Zhang:	Made contribution to most of UI design

JiaLin Xie:	Use Case 2.1-2.10; Reviewed Glossary

Fangpei Chen	Use Case 3.4-8.1; Helped with UI design; Made Release Planning

Xianhang Li	Participated use case; Made glossary

Ruiqin Pi	Use Case 9.1-11.3, reviewed all use cases

Leo Hong	Use Case direction, 1.1-1.5, 3.1-3.3, reviewed all use cases





