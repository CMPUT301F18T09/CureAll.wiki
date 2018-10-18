Task Basics
Place one has the fun times of linking here, but I can also link back [here](#place-1).
* [Use Case 1: US 01.01.01](#01.01.01) Record Problem（改名字）
As a patient I want to record my problems, each denoted with a title, date started, and a brief description.
* [Use Case 2: US 01.01.02](#01.01.02) Max Problem Title Length(改名字)
As a patient, I want the maximum length of the task title to be at least 30 characters.
* [Use Case 3: US 01.01.03](#01.01.03) (added 2018-02-14)
As a patient, I want the maximum length of the task description to be at least 300 characters.
* [Use Case 4: US 01.02.01](#01.02.01)
As a patient, I want to view a list of my problems, with their titles, dates, and number of records.
* [Use Case 5: US 01.03.01](#01.03.01) (revised 2018-02-16)
As a patient, I want to edit the details for any one of my problems.
* [Use Case 6: US 01.04.01](#01.04.01)
As a patient, I want to delete a problem of mine.
* [Use Case 7: US 01.05.01](#01.05.01)
As a patient I want to add records (photos, locations, comments) to problems.
Record Details
* [Use Case 8: US 02.01.01](#02.01.01)
As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.
* [Use Case 9: US 02.02.01](#02.02.01)
As a patient, I want to add records to problems.
* [Use Case 10: US 02.03.01](#02.03.01)
As a patient, records can have a geo-location.
* [Use Case 11: US 02.04.01](#02.04.01)
As a patient, records can have a body location.
* [Use Case 12: US 02.05.01](#02.05.01)
As a patient, records can have a title and comment.
* [Use Case 13: US 02.06.01](#02.06.01)
As a patient, records can have a photo.
* [Use Case 14: US 02.07.01](#02.07.01)
As care provider, I want to add new comment records to a problem for my patients.
* [Use Case 15: US 02.08.01](#02.08.01)
As a patient, records have a timestamp.
* [Use Case 16: US 02.09.01](#02.09.01)
As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

* [Use Case 17: US 02.10.01](#02.10.01)
As a patient, I need to have a slideshow mode whereby photo records of a problem can be browsed by clicking. So I could "animate” changes to a doctor.

User Profile
* [Use Case 18: US 03.01.01](#03.01.01)
As a patient, I want a profile with a unique userid and my contact information.
* [Use Case 19: US 03.01.02](#03.01.02)
As a patient, I want the minimum userid to be at least 8 characters.
* [Use Case 20: US 03.01.03](#03.01.03)
As a patient, I want the contact information to include an email address and a phone number.
* [Use Case 21: US 03.02.01](#03.02.01)
As a patient, I want to edit the contact information in my profile.
* [Use Case 22: US 03.03.01](#03.03.01)
As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
Searching
* [Use Case 23: US 04.01.01](#04.01.01)
As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that contains all the keywords.
* [Use Case 24: US 04.02.01](#04.02.01)
As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location.
* [Use Case 25: US 04.02.01](#04.02.01)
As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.
Patient Assigned
* [Use Case 26: US 06.01.01](#06.01.01)
As a care provider, I want to view a list of patients I am assigned to.
Care Provider
* [Use Case 27: US 07.01.01](#07.01.01)
As a care provider, I want to add patients that I am assigned to.
* [Use Case 28: US 07.01.01](#07.01.01)
As a care provider, I want to want to browse my patients problems.
* [Use Case 29: US 07.01.01](#07.01.01)
As a care provider, I want to add comment records to my patients' problems
Offline behavior
* [Use Case 30: US 08.01.01](#08.01.01)
As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.
Photographs
* [Use Case 31: US 09.01.01](#09.01.01)
As a patient, I want to optionally attach one or more photographs as further viewable details to a record of mine.
* [Use Case 32: US 09.01.02](#09.01.02) (added 2018-04-06)
As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.
* [Use Case 33: US 09.02.01](#09.02.01)
As a patient or care provider, I want to view any attached photograph for a record.
* [Use Case 34: US 09.03.01](#09.03.01)
As a sys admin, I want each photograph to be under 65536 bytes in size.
Geolocation and Maps
* [Use Case 35: US 10.01.01](#10.01.01)
As a patient, I want to specify a geo location on a map of a record.
* [Use Case 36: US 10.02.01](#10.02.01)
As a patient or provider, I want to view any geo location for a record, on a map.
* [Use Case 37: US 10.03.01](#10.03.01)
As a patient or care provider, I want to see a map of all records for a patient (that have locations).
Body-locations
* [Use Case 38: US 11.01.01](#11.01.01)
As a patient, I want to upload at least front and back body-location photos so I may indicate where photo records were taken on my body. 
* [Use Case 39: US 11.02.01](#11.02.01)
As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo.
* [Use Case 40: US 11.03.01](#11.03.01)
As a patient, I should be able to have at least 2 body location pictures.
* [Use Case 41: US 11.04.01](#11.04.01)
As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture.

| TYPE     |    DESCRIPTION|
|----------|-------------|
| ID |  <h4 id="01.01.01">01.01.01</h4> |
| Name |  record problems   |
| Participating Actors | Patient  |
| Goal | A problem denoted with a title, date started, and a brief description |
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
| ID |  <h4 id="01.01.02">01.01.02</h4> |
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
| ID |  <h4 id="01.01.03">01.01.03</h4> |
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
| ID |  <h4 id="01.02.01">01.02.01</h4> |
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
| ID |  <h4 id="01.03.01">01.03.01</h4> |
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
| ID |  <h4 id="02.05.01">02.05.01</h4> |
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
| ID |  <h4 id="02.06.01">02.06.01</h4> |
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
| ID |  <h4 id="02.07.01">02.07.01</h4> |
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
| ID |  <h4 id="02.08.01">02.08.01</h4> |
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
| ID |  <h4 id="03.03.01">03.03.01</h4> |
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
| ID |  <h4 id="04.01.01">04.01.01</h4> |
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
| ID |  <h4 id="04.02.01">04.02.01</h4> |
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
| ID |  <h4 id="06.01.01">06.01.01</h4> |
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
| ID |  <h4 id="07.01.01">07.01.01</h4> |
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
| ID |  <h4 id="09.01.02">09.01.02</h4> |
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
| ID |  <h4 id="09.02.01">09.02.01</h4> |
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
| ID |  <h4 id="09.03.01">09.03.01</h4> |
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
| ID |  <h4 id="10.01.01">10.01.01</h4> |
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
| ID |  <h4 id="10.02.01">10.02.01</h4> |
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
| ID |  <h4 id="10.03.01">10.03.01</h4> |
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
| ID |  <h4 id="11.01.01">11.01.01</h4> |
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
| ID |  <h4 id="11.02.01">11.02.01</h4> |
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
| ID |  <h4 id="11.03.01">11.03.01</h4> |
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
| ID |  <h4 id="11.04.01">11.04.01</h4> |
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