
| Use Case |US 01.01.01-02-03 AddProblem |
|-|-|
|Participating Actors |Patient|
|Goal |Create a new problem for patient with attributes|
||Title <= 30 characters|
||Date started|
||Description <=300 characters|
||Caregiver comment|
|Trigger |“New problem” button is selected|
|Precondition |Current user is (logged in) patient|
|PostCondition |Problem is created and trigger for changes to be synced when possible is set. User is prompted to create a new record for the problem. On confirm, they are launched into the CreateRecord task, otherwise they are sent to the landing page (viewproblems task)|
|Basic flow |1. User selects the new problem Button<br>2.The application displays a box and prompts the users to input a problem<br>3. User inputs the problem<br>4.The application displays a box and prompts the users to input create a new record <br>5.The user creates a record|
|Exceptions | **Invalid Problem Input** <br> 1. The user doesn’t input a problem <br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The systems informs the user a problem can’t be left blank<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The user inputs a fill out the problem and goes back to 3|


| Use Case |US 01.02.01, US 07.01.02 ViewProblemsList |
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Show a list of problems for the selected patient|
|Trigger |“View Problems” button on patient page is selected|
|Precondition |Patient is current user or current user is a Caregiver|
|PostCondition |List of problems for selected patient is shown|
|Basic flow | 1. The user clicks the view problems button <br>2.The application will display a list of the problems |
|Exceptions| **No Existing Problem Exception** <br>1. The user has no existing problems<br> &nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that they have no exist problem|




| Use Case |US 01.03.01 ViewProblem|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Show information about selected problem|
||Title|
||Date started|
||Description|
||Caregiver comment|
||Reminder status|
||Associated records|
|Trigger |“Problem” is selected from ViewProblems task|
|Precondition |Patient is current user or current user is a Caregiver, user is in “View Problems” task|
|PostCondition |Information for problem and ability to view associated records or if user is the patient, option to edit problem is shown|
|Basic flow | 1) The User clicks on a problem which is displayed on a scrollable list<br> 2) The application displays all the information on the selected problems.|
|Exceptions| N/A |

| Use Case |US 01.03.01 EditProblem|
|-|-|
|Participating Actors |Patient|
|Goal |Provide an interface for user to edit problem attributes|
|Trigger |“Edit” button is selected on Problem view|
|Precondition |Current user is a patient, user is in ViewProblem task|
|PostCondition |Problem is edited, changes are saved locally, trigger for changes to be synced when possible is set and user is returned to ViewProblem task|
|Basic flow| 1) The user selects the “editProblem” button in the problem view <br> 2) The application displays all the boxes for problem details <br> 3) The user edits the details that require changes<br> 4) The user clicks save and the systems saves the changes<br> 5) User is taken back to the scrollable problem list view|
|Exceptions| **Input Error Exception** <br>1 The user leaves one of the details being edit and clicks save <br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that a field cannot be left blank<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The user completes all the required fields and goes back to 4|


| Use Case |US 01.04.01 DeleteProblem|
|-|-|
|Participating Actors |Patient|
|Goal |Delete problem and all associated records|
|Trigger |“Delete” button is selected|
|Precondition |Current user is a patient and is in ViewProblem task|
|PostCondition |Problem and associated data (records, photos, etc) are deleted. Trigger for changes to be synced when possible is set and user is returned to ViewProblems task|
|Basic flow|1) The user clicks on the delete button<br> 2) The system removes all the information about that record and the record itself <br> 3) The system saves the changes made<br> 4)The system updates the scrollable view problems list|
|Exceptions| **No Existing Problem Exception** <br>1. The user has no existing problems<br> &nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that they have no exist problem|

| Use Case |US 02.07.01 AddProblemComment|
|-|-|
|Participating Actors |Caregiver|
|Goal |Allow the caregiver to add a comment to the selected patients problem|
|Trigger |“Add Comment” button is selected|
|Precondition |Current user is a Caregiver, user is in ViewProblem task for the problem and patient they want to comment on|
|PostCondition |Comment is added, changes are saved locally, trigger for changes to be synced when possible is set and user is returned to the ViewProblem task|
|Basic flow| 1) The user click on the add problem button <br>2) A field is displayed for user (caregiver) to add a comment <br>3) The caregiver fill the comment field <br>4) The caregiver clicks save <br>5) The system saves the changes|
|Exceptions| **Input Error Exception** <br>1 The user leaves one of the details being edit and clicks save <br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that a field cannot be left blank<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The user completes all the required fields and goes back to 4|



| Use Case |US 02.02.01 CreateRecord|
|-|-|
|Participating Actors |Patient|
|Goal |Create a new record for the selected problem. Optional attributes include: Location (launching PickLocation task), photo(s) (launching TakePhoto task), Comment and Body location. Required attributes include Title and Date|
||Required attributes include <br>Title <br>Date<br>Timestamp |
|Trigger |Pressing the “Create new Record” button|
|Precondition |User is a patient, inside the ViewProblem task|
|PostCondition |Record is saved and linked to the particular problem. Changes are saved locally and trigger to sync when possible is set. User is returned/sent to the viewRecords task for selected problem|
|Basic flow| 1)The user click on the create record button <br>2)The system displays all the fields specify the required ones. <br>3)The User completes all the required field for a problem <br>4) The user clicks save <br>5)The system saves the changes|
|Exceptions| **Required Field Not Completed** <br>The user leaves a required filled blank and tries to save it <br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The system prompts the user to complete the required field<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The user completed the required field and goes back to 4|


| Use Case |US 02.03.01 AddGeoLocationToRecord|
|-|-|
|Participating Actors |Patient|
|Goal |Patient can add a Geo-Location to their record|
|Trigger |Pressing the “Add Geo-Location” button|
|Precondition |User is a patient, inside the ViewProblem task|
|PostCondition |Geo-Location is successfully added to the record|
|Basic flow| 1) The user clicks the addGeoLocation button<br> 2)User can tag a location from map that shows up|
|Exception| N/A|

| Use Case |US 02.04.01 AddBodyLocationToRecord|
|-|-|
|Participating Actors |Patient|
|Goal |Patient can add a Body-Location to their record|
|Trigger |Pressing the “Add Body-Location” button|
|Precondition |User is a patient, inside the ViewProblem task|
|PostCondition |Body-Location is successfully added to the record|
|Basic flow| 1) The user clicks the addBodyLocation button<br> 2)User can tag a location from body image that shows up|
|Exception| N/A|

| Use Case |US 02.06.01 AddPhotoToRecord|
|-|-|
|Participating Actors |Patient|
|Goal |Patient can add a photo to their record|
|Trigger |Pressing the “Add Photo” button|
|Precondition |User is a patient, inside the ViewProblem task|
|PostCondition |photo is successfully added to his record|
|Basic flow| 1) The user clicks the addPhoto button<br> 2)User has the option to select from gallery or open camera<br>&nbsp;&nbsp;&nbsp;&nbsp;2.1)If user selects from gallery, add photo from gallery to record<br>&nbsp;&nbsp;&nbsp;&nbsp;2.2)If user opens camera, take picture and add to record if approved by the user. If the photo is not approved, allow option to take another.|
|Exception| N/A|

| Use Case |US 02.01.01 ViewRecordList|
|-|-|
|Participating Actors |Patient or Care Provider |
|Goal |Show a list of records for the selected problem|
|Trigger |“View Records” button is selected|
|Precondition |User is a logged in patient or care provider and is in the ViewProblem task|
|PostCondition |List of records is shown, from there user can choose to view a record or return to ViewProblem task|
|Basic flow| 1)The user click the view record button for a specific problem<br>2) The system displays the details for that specific problem|
|Exceptions|**No Record Exist**<br>1.The user has no record attached to that problem<br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that they have no record attached to that problem|

| Use Case |US 07.01.02 ViewRecord|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Allow patient or caregiver to view the details of a given record|
|Trigger |Select record|
|Precondition |Record exists, user is in ViewRecords task or has just finished in an CreateRecord task|
|PostCondition |Details of record are shown <br>Location, photos, comment, body location, title, date|
|Basic flow| <br>1)The user selects a record from the scrollable record view <br>2)The system display the details attached to the record |
|Exceptions|N/A|

| Use Case |US 02.10.01 ViewSlideShow|
|-|-|
|Participating Actors |Patient|
|Goal |Show a scrollable slideshow of all the images associated to a certain problem (images will be nested in records that are attached to the problem and must be pulled from there). Allowing the patient view (and show) the progression of the problem|
|Trigger |“Slideshow” button is selected|
|Precondition |Current user is a patient and in the ViewProblem task. Problem has at least one associated record with at least one photo|
|PostCondition |Slideshow is shown, upon exiting slideshow user is returned to ViewProblem task|
|Basic flow| 1)The slideshow button is clicked for a particular problem<br>2) The system displays a slideshow of all the photos associated with that problem|
|Exceptions|**No Photo associated with Problem Record** <br> 1) The user has no photo in record<br>&nbsp;&nbsp;&nbsp;&nbsp;1.1The system informs the user that they have no photos to be shown<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The system goes back to the view problems view|

| Use Case |US 01.03.01 EditRecord|
|-|-|
|Participating Actors|Patient|
|Goal|Allow a patient to edit the details of selected record|
||Includes launching TakePhoto task to add a photo (at least up to 10)|
|Trigger|“Edit” button is selected|
|Precondition|User is a patient and is in the ViewRecord task|
|PostCondition |After editing, any changes made to the record are saved locally and the trigger to sync the changes when possible is set. User is returned to the ViewRecord task which has been updated with their changes|
|Basic flow|1) The user clicks the edit button of a particular record<br>2) The system displays an editable fields of the details<br>3) The user edits the details that require changes<br>4) The user clicks save <br>5) The system saves the changes and updates the scrollable record view|
|Exceptions| **Input Error Exception**<br>1) The user leaves one of the details being edit and clicks save <br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The system informs the user that a field cannot be left blank<br>&nbsp;&nbsp;&nbsp;&nbsp;1.2 The user completes all the required fields and goes back to 4|

| Use Case | US 03.01.01-02 CreateProfile |
|-|-|
|Participating Actors |user|
|Goal |Allow user to create a new login/profile with a unique userid of atleast 8 characters and a phone number and email|
|Trigger |“New user” button|
|Precondition |User is not already logged in, user id is not already taken|
|PostCondition |New account is created and user is sent back to login task|
|Basic flow|1)The user selects the new user button<br>2) The Application displays a prompt to fill in their information(UserID, Name, Type of User (Caregiver or Patient)<br>3) User selects the submit button<br>4) The application notifies the user that a new profile has been created<br>5) New account is created and user is sent back to login task|
|Exceptions|**User inputs an invalid input** (i.e Not Unique UserID, no UserID input) <br> 1 Systems prompt thuser put in a valid input|

| Use Case | US 03.02.01 EditContactInfo |
|-|-|
|Participating Actors |user|
|Goal |Allow user to edit the contact information they had initially saved|
|Precondition |User is  logged in and in their profile|
|PostCondition |New account is created and user is sent back to login task|
|Basic flow|1)The user selects the EditContact button<br>2) The Application displays a prompt to edit their contact information(email address and phone number)<br> 3)User selects the save button<br>4) The application notifies the user that the profile has been edited <br>5) New contact information is synced and displayed|
|Exceptions| **Invalid Email exception**<br>email address is not of the right type (i.e, abc@xyz.com)



| Use Case |US 07.01.02 ViewPatient|
|-|-|
|Participating Actors |Caregiver or Patient|
|Goal |Show the profile of a selected patient|
||Shows option to search/view problems if user is caregiver or patient is viewing own profile|
||Otherwise just shows basic contact information|
|Trigger |Patient is selected from caregivers list of patients (ViewPatients task)|
||Also launched whenever a user clicks on the username of another user|
|Precondition |User is authorized to see profile (see Goal)|
|PostCondition |Profile is shown with corresponding information/launchable tasks (see Goal)|
|Basic flow|1) The caregiver clicks the on a patient from the list view of all patients<br>2) The system displays all the problems associated with that patient |
|Exceptions| N/A|

| Use Case | US 08.01.01(1) SaveWhenOffline |
|-|-|
|Participating Actors |None|
|Goal |Save any changes to local storage upon losing connectivity to the network|
|Trigger |Device reconnecting to the network|
|Precondition |Local changes (or creations of problems, records or accounts) are made to patient records/problems while not connected to the internet|
|PostCondition |Changes are synced (once network connectivity is regained)|
|Basic flow| User does not need to do anything; saves every once a while if the internet is not available|
|Exceptions| **Low Storage**<br>If the local disk does not have enough storage to save|


| Use Case | US 08.01.01(2) SyncOnceOnline |
|-|-|
|Participating Actors |None|
|Goal |Syncing any changes to cloud upon regaining connectivity|
|Trigger |Device reconnecting to the network|
|Precondition |Local changes (or creations of problems, records or accounts) are made to patient records/problems while not connected to the internet|
|PostCondition |Changes are synced (once network connectivity is regained)|
|Basic flow| User does not need to do anything; saves once there is internet connection|
|Exceptions| N/A|


| Use Case | US 06.01.01 AssignedPatientsList |
|-|-|
|Participating Actors |Care Giver|
|Goal |Serve as the landing page when a caregiver logs in, shows them a list of patients they are assigned to|
|Trigger |User logs in as a caregiver|
|Precondition |App is opened|
|PostCondition |List of patients is shown|
|Basic flow|1) The user logs into the application as a caregiver<br>2) The system display a scrollable list view of the patients he/she has added|
|Exceptions|**List empty exception**<br>The system display and empty list view with no patients|

| Use Case | US 10.01.01 PickLocation |
|-|-|
|Participating Actors |user|
|Goal |Provide an interface for user to select a location (i.e. from a map, by entering an address or selecting “current location”)|
|Trigger |“Choose Location” button in a particular interface is selected|
|Precondition |Launching activity has location parameter|
|PostCondition |Return to previous activity and pass selected location|
|Basic flow|1) When adding a new record<br>2) Click add location<br> 3)Drop pin on map|
|Exception|**No connection exception**<br> not connected to internet|


| Use Case | US 10.02.01 showRecordLocation |
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show Geo-Location of a record of the selected patient on a map|
|Trigger |“Show map” button in a particular interface is selected|
|Precondition |A patient's record is selected|
|PostCondition |Return to previous activity |
|Basic flow| 1) When the user is showAllRecordLocations<br>2) Select a recorded location from the map to show the record|
|Exception|**No locations added exception**<br> user doesn't have any records with tagged geo-locations|


| Use Case | US 10.03.01 showAllRecordLocations |
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show all records for selected patient on a map|
|Trigger |“Show map” button in a particular interface is selected|
|Precondition |A patient is selected|
|PostCondition |Return to previous activity |
|Basic flow|By selecting the "show map" button, the user can see all geolocations tagged to specific locations which where added to record|
|Exception|**No locations added exception**<br> user doesn't have any records with tagged geo-locations|

| Use Case | US 07.01.01 AddPatient |
|-|-|
|Participating Actors |Care provider|
|Goal |Care provider can add patients that they are assigned to. |
|Trigger |Pressing the “Add Patient” Button |
|Precondition |Caregiver is viewing patient via a userID search|
|PostCondition |Selected patient is added to the list of patients that the Care Provider is assigned to. |
|Basic flow|1) The Care provider clicks the add patient button<br> 2)The system provides the user with empty fields to include the fill, specifying the required fields<br>3) Their provides all the required information<br>4) The user clicks the save button<br>5) The system stores the new patient and updates the scrollable view patients list|
|Exceptions|**The Patient Account Doesn't Exist**<br>1) The patient the Caregiver tries to add doesn’t have an existing account<br>&nbsp;&nbsp;&nbsp;&nbsp;1.1 The systems informs the caregiver that the patient they          are trying to add doesn’t exist<br>**The Patient is already attached to the Caregiver** <br>2 The Caregiver tries add a patient he/she is already attached to: <br>&nbsp;&nbsp;&nbsp;&nbsp;2.1 The system informs the user that they patient is already has already been added before <br>&nbsp;&nbsp;&nbsp;&nbsp;2.2 The system goes back to displaying a scrollable view of patient he has added|

| Use Case |US 02.04.01 BodyLocations |
|-|-|
|Participating Actors |Patient |
|Goal |Add front and back body location photos to indicate where photo record were taken on the patient’s body |
|Trigger |front body and back body will be displayed at the same time, and the user is going to choose the location.|
|Precondition |User should enter where he is experiencing the symptoms on his/her body. |
|PostCondition |The system will save the picture of the body location (or maybe the name of the body part).|
|Basic flow|1) When user is creating another record, they have the option to select body location by clicking bodyLocation button<br>2) Click save to attached body location to record.|
|Exceptions| N/A|

| Use Case | US 02.09.01 RemindPatient |
|-|-|
|Participating Actors |Patient|
|Goal |Notify the patient if its been a while since they last added a record for a given problem|
|Trigger |An amount of time has passed since a problem was last updated|
|Precondition |User is a patient, with a problem and records that satisfy the trigger|
|PostCondition |A notfication pops up on the users phone, and a delay is set until the next notification (assuming the user doesn’t add a record, resetting the timer)|
|Basic flow|1) User clicks "add reminder" button when adding a new record|
|Exceptions|N/A|

| Use Case |US 04.01.01 - US 04.03.01 SearchProblems|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Search for all problems or records that contains the keywords, Geo-Location or Body-Location for the selected patient|
|Trigger |Search button|
|Precondition |The user is either a patient viewing their own profile or a caregiver view the profile of a patient|
|PostCondition |Display the search result in a ViewProblems task|
|Basic flow|1) The user click the search button<br>2) The systems the user with a search box that lets the user input the search keyword(s)<br>3)The user inputs the keyword for the search<br>4)The system displays all the problems related to that keyword|
|Exceptions|**No matches exception**<br>The user searches for a keyword that does not match any problem title<br>The systems informs the user that no matches were found.|

| Use Case | LogIn |
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Allow user to log in and show the appropriate dashboard/landing page for user type|
||Also allows user to create a new profile|
|Trigger |Open app without having logged in previously|
|Precondition |User is not already logged in (or has logged out)|
|PostCondition |Appropriate dashboard/landing/home page is shown for user type if login, launches createProfile task if they choose to do that|
|Basic flow| 1)The application provides a box to input theLogin Info <br> 2)User inserts their login information <br>3)User selects the “Login” Button<br>4)The application directs the user into the main menu for the type of user|
|Exceptions|**The login info does not match any existing profile** <br>1) Systems prompt the user put in a valid login information <br> 2) The user enters the right login info and goes back to 3|
