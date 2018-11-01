|Participating Actors |Caregiver or Patient|
|Goal |Show the profile of a selected patient|
||Shows option to search/view problems if user is caregiver or patient is viewing own profile|
||Otherwise just shows basic contact information|
|Trigger |Patient is selected from caregivers list of patients (ViewPatients task)|
||Also launched whenever a user clicks on the username of another user|
|Precondition |User is authorized to see profile (see Goal)|
|PostCondition |Profile is shown with corresponding information/launchable tasks (see Goal)|

| Use Case | 14. LogIn |
|-|-|
|Participating Actors |Patient or Caregiver|
|Goal |Allow user to log in and show the appropriate dashboard/landing page for user type|
||Also allows user to create a new profile|
|Trigger |Open app without having logged in previously|
|Precondition |User is not already logged in (or has logged out)|
|PostCondition |Appropriate dashboard/landing/home page is shown for user type if login, launches createProfile task if they choose to do that|

| Use Case | US 03.01.01-02 CreateProfile |
|-|-|
|Participating Actors |user|
|Goal |Allow user to create a new login/profile with a unique userid of atleast 8 characters and a phone number and email|
|Trigger |“New user” button|
|Precondition |User is not already logged in, user id is not already taken|
|PostCondition |New account is created and user is sent back to login task|

| Use Case | US 03.02.01 EditContactInfo |
|-|-|
|Participating Actors |user|
|Goal |Allow user to edit the contact information they had initially saved|
|Precondition |User is  logged in and in their profile|
|PostCondition |New account is created and user is sent back to login task|

| Use Case | 16. RemindPatient |
|-|-|
|Participating Actors |Patient|
|Goal |Notify the patient if its been a while since they last added a record for a given problem|
|Trigger |An amount of time has passed since a problem was last updated|
|Precondition |User is a patient, with a problem and records that satisfy the trigger|
|PostCondition |A notfication pops up on the users phone, and a delay is set until the next notification (assuming the user doesn’t add a record, resetting the timer)|

| Use Case | US 08.01.01(1) SaveWhenOffline |
|-|-|
|Participating Actors |None|
|Goal |Save any changes to local storage upon losing connectivity to the network|
|Trigger |Device reconnecting to the network|
|Precondition |Local changes (or creations of problems, records or accounts) are made to patient records/problems while not connected to the internet|
|PostCondition |Changes are synced (once network connectivity is regained)|

| Use Case | US 08.01.01(2) SyncOnceOnline |
|-|-|
|Participating Actors |None|
|Goal |Syncing any changes to cloud upon regaining connectivity|
|Trigger |Device reconnecting to the network|
|Precondition |Local changes (or creations of problems, records or accounts) are made to patient records/problems while not connected to the internet|
|PostCondition |Changes are synced (once network connectivity is regained)|

| Use Case | US 06.01.01 AssignedPatients |
|-|-|
|Participating Actors |Care Giver|
|Goal |Serve as the landing page when a caregiver logs in, shows them a list of patients they are assigned to|
|Trigger |User logs in as a caregiver|
|Precondition |App is opened|
|PostCondition |List of patients is shown|

| Use Case | 19. TakePhoto |
|-|-|
|Participating Actors |user|
|Goal |Launch camera, take photo, send photo back to launching task|
||Photo must be under 65536 bytes in size|
|Trigger |Pressing the “Take Photo” Button|
|Precondition |The previous task requires a photo|
|PostCondition |The user is returned to the previous task|

| Use Case | US 10.01.01 PickLocation |
|-|-|
|Participating Actors |user|
|Goal |Provide an interface for user to select a location (i.e. from a map, by entering an address or selecting “current location”)|
|Trigger |“Choose Location” button in a particular interface is selected|
|Precondition |Launching activity has location parameter|
|PostCondition |Return to previous activity and pass selected location|

| Use Case | US 10.02.01 showRecordLocation |
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show Geo-Location of a record of the selected patient on a map|
|Trigger |“Show map” button in a particular interface is selected|
|Precondition |A patient's record is selected|
|PostCondition |Return to previous activity |

| Use Case | US 10.03.01 showAllRecordLocations |
|-|-|
|Participating Actors |Patient or care provider|
|Goal |Show all records for selected patient on a map|
|Trigger |“Show map” button in a particular interface is selected|
|Precondition |A patient is selected|
|PostCondition |Return to previous activity |

| Use Case | US 07.01.01 AddPatient |
|-|-|
|Participating Actors |Care provider|
|Goal |Care provider can add patients that they are assigned to. |
|Trigger |Pressing the “Add Patient” Button |
|Precondition |Caregiver is viewing patient via a userID search|
|PostCondition |Selected patient is added to the list of patients that the Care Provider is assigned to. |

| Use Case | 22. BodyLocations |
|-|-|
|Participating Actors |Patient |
|Goal |Add front and back body location photos to indicate where photo record were taken on the patient’s body |
|Trigger |front body and back body will be displayed at the same time, and the user is going to choose the location.|
|Precondition |User should enter where he is experiencing the symptoms on his/her body. |
|PostCondition |The system will save the picture of the body location (or maybe the name of the body part).|


