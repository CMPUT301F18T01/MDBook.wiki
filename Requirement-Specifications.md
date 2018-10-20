| Use Case |1. AddProblem |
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

| Use Case |2. ViewProblems |
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Show a list of problems for the selected patient|
|Trigger |“View Problems” button on patient page is selected|
|Precondition |Patient is current user or current user is a Caregiver|
|PostCondition |List of problems for selected patient is shown|

| Use Case |3. ViewProblem|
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

| Use Case |4. EditProblem|
|-|-|
|Participating Actors |Patient|
|Goal |Provide an interface for user to edit problem attributes|
|Trigger |“Edit” button is selected on Problem view|
|Precondition |Current user is a patient, user is in ViewProblem task|
|PostCondition |Problem is edited, changes are saved locally, trigger for changes to be synced when possible is set and user is returned to ViewProblem task|

| Use Case |5. DeleteProblem|
|-|-|
|Participating Actors |Patient|
|Goal |Delete problem and all associated records|
|Trigger |“Delete” button is selected|
|Precondition |Current user is a patient and is in ViewProblem task|
|PostCondition |Problem and associated data (records, photos, etc) are deleted. Trigger for changes to be synced when possible is set and user is returned to ViewProblems task|

| Use Case |6. AddProblemComment|
|-|-|
|Participating Actors |Caregiver|
|Goal |Allow the caregiver to add a comment to the selected patients problem|
|Trigger |“Add Comment” button is selected|
|Precondition |Current user is a Caregiver, user is in ViewProblem task for the problem and patient they want to comment on|
|PostCondition |Comment is added, changes are saved locally, trigger for changes to be synced when possible is set and user is returned to the ViewProblem task|

| Use Case |7. ViewSlideShow|
|-|-|
|Participating Actors |Patient|
|Goal |Show a scrollable slideshow of all the images associated to a certain problem (images will be nested in records that are attached to the problem and must be pulled from there). Allowing the patient view (and show) the progression of the problem|
|Trigger |“Slideshow” button is selected|
|Precondition |Current user is a patient and in the ViewProblem task|
||Problem has at least one associated record with at least one photo|
|PostCondition |Slideshow is shown, upon exiting slideshow user is returned to ViewProblem task|

| Use Case |8. CreateRecord|
|-|-|
|Participating Actors |Patient|
|Goal |Create a new record for the selected problem. Optional attributes include|
||Location (launching PickLocation task)|
||photo(s) (launching TakePhoto task)|
||At least up to 10 photos|
||Comment|
||Body location|
||Required attributes include|
||Title|
||Date |
|Trigger |Pressing the “Create new Record” button|
|Precondition |User is a patient, inside the ViewProblem task|
|PostCondition |Record is saved and linked to the particular problem. Changes are saved locally and trigger to sync when possible is set. User is returned/sent to the viewRecords task for selected problem|

| Use Case |9. ViewRecords|
|-|-|
|Participating Actors |Patient or Care Provider |
|Goal |Show a list of records for the selected problem|
|Trigger |“View Records” button is selected|
|Precondition |User is a logged in patient or care provider and is in the ViewProblem task|
|PostCondition |List of records is shown, from there user can choose to view a record or return to ViewProblem task|

| Use Case |10. ViewRecord|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Allow patient or caregiver to view the details of a given record|
|Trigger |Select record|
|Precondition |Record exists, user is in ViewRecords task or has just finished in an CreateRecord task|
|PostCondition |Details of record are shown|
||Location, photos, comment, body location, title, date|

| Use Case |11. EditRecord|
|-|-|
|Participating Actors|Patient|
|Goal|Allow a patient to edit the details of selected record|
||Includes launching TakePhoto task to add a photo (at least up to 10)|
|Trigger|“Edit” button is selected|
|Precondition|User is a patient and is in the ViewRecord task|
|PostCondition |After editing, any changes made to the record are saved locally and the trigger to sync the changes when possible is set. User is returned to the ViewRecord task which has been updated with their changes|

| Use Case |12. SearchProblems|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Search for all problems or records that contains the keywords for the selected patient|
|Trigger |Search button|
|Precondition |The user is either a patient viewing their own profile or a caregiver view the profile of a patient|
|PostCondition |Display the search result in a ViewProblems task|

| Use Case |13. ViewPatient|
|-|-|
|Participating Actors |Caregiver or Patient|
|Goal |Show the profile of a selected patient|
||Shows option to search/view problems if user is caregiver or patient is viewing own profile|
||Otherwise just shows basic contact information|
|Trigger |Patient is selected from caregivers list of patients (ViewPatients task)|
||Also launched whenever a user clicks on the username of another user|
|Precondition |User is authorized to see profile (see Goal)|
|PostCondition |Profile is shown with corresponding information/launchable tasks (see Goal)|

| Use Case |14. LogIn|
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Allow user to log in and show the appropriate dashboard/landing page for user type|
||Also allows user to create a new profile|
|Trigger |Open app without having logged in previously|
|Precondition |User is not already logged in (or has logged out)|
|PostCondition |Appropriate dashboard/landing/home page is shown for user type if login, launches createProfile task if they choose to do that|

| Use Case |15. CreateProfile|
|-|-|
|Participating Actors |user|
|Goal |Allow user to create a new login/profile with a unique userid and a phone number and email|
|Trigger |“New user” button|
|Precondition |User is not already logged in, user id is not already taken|
|PostCondition |New account is created and user is sent back to login task|

| Use Case |16. RemindPatient|
|-|-|
|Participating Actors |Patient |
|Goal |Notify the patient if its been a while since they last added a record for a given problem|
|Trigger |An amount of time has passed since a problem was last updated|
|Precondition |User is a patient, with a problem and records that satisfy the trigger|
|PostCondition |A notfication pops up on the users phone, and a delay is set until the next notification (assuming the user doesn’t add a record, resetting the timer)|

| Use Case |17. Sync|
|-|-|
|Participating Actors |None|
|Goal |Sync changes to cloud|
|Trigger |Device is connected to the internet and flag to push local changes has been raised|
|Precondition |Local changes (or creations of problems, records or accounts) are made to patient records/problems while not connected to the internet|
|PostCondition |Changes are synced|

| Use Case |18. ViewPatients|
|-|-|
|Participating Actors |Care Giver|
|Goal |Serve as the landing page when a caregiver logs in, shows them a list of pateints they are connected to|
|Trigger |User logs in as a caregiver|
|Precondition |App is opened|
|PostCondition |List of patients is shown|

| Use Case |19. TakePhoto|
|-|-|
|Participating Actors |user|
|Goal |Launch camera, take photo, send photo back to launching task|
||Photo must be under 65536 bytes in size|
|Trigger |Pressing the “Take Photo” Button|
|Precondition |The previous task requires a photo|
|PostCondition |The user is returned to the previous task|

| Use Case |20. PickLocation|
|-|-|
|Participating Actors |user|
|Goal |Provide an interface for user to select a location (i.e. from a map, by entering an address or selecting “current location”)|
|Trigger |“Choose Location” button in a particular interface is selected|
|Precondition |Launching activity has location parameter|
|PostCondition |Return to previous activity and pass selected location|

| Use Case |21. showLocations|
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show all records for selected patient on a map|
|Trigger |“Show map” button in a particular interface is selected|
|Precondition |A patient is selected|
|PostCondition |Return to previous activity |

| Use Case |22. BodyLocations |
|-|-|
|Participating Actors |Patient |
|Goal |Add front and back body location photos to indicate where photo record were taken on the patient’s body |
|Trigger |front body and back body will be displayed at the same time, and the user is going to choose the location.|
|Precondition |User should enter where he is experiencing the symptoms on his/her body. |
|PostCondition |The system will save the picture of the body location (or maybe the name of the body part).|

| Use Case |23. AddPatient|
|-|-|
|Participating Actors |Care provider|
|Goal |Care provider can add patients that they are assigned to. |
|Trigger |Pressing the “Add Patient” Button |
|Precondition |Caregiver is viewing patient via a userID search|
|PostCondition |Adds the selected patient to the list of patients that the Care Provider can view. |

| Use Case |24. showLocation|
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show location of given record on map|
|Trigger |“Show on map” button in ViewRecord task is selected|
|Precondition |A record is selected|
|PostCondition |Return to record view|

