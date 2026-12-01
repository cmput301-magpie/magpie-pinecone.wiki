# Part 2

### Jeffrey Chen

* Converted 10 user stories to issues in Project Backlog 
* Contributed to around half of UI Mockups
* Contributed to most of admin and owner Storyboard sequences, as well as labelling sequences with corresponding User Stories

### Albert Zhang

* Converted 10 user stories to issues in Project Backlog 
* Added acceptance criteria to 30/60 issues to Project Backlog
* Contributed to writing CRC Cards in the wiki
* Contributed to the UI Storyboard, adding several sequences

### David Xia

* Converted 10 user stories to issues in Project Backlog
* Created around half of the UI mockup screens
* Helped plan the UI mockup
* Added a few storyboard sequences

### Rakshit Singh
* Converted 10 user stories to issues in Project Backlog 
* Added acceptance criteria in 15/60 issues to Project Backlog 
* Helped with UI mockup (adding summary, correcting, adding user stories) 
* Checked CRC Cards before submission
* Checked admin story board sequence

### Jotsaroop Singh
* Converted 10 user stories to issues in Project Backlog
* Added acceptance criteria in 15/60 issues to project backlog
* Refined format (bullet points, labels ie. halfway milestone, risk, etc.) for all issues in the Project Backlog
* Contributed to writing CRC Cards in the wiki

### Raphael Ho
* Converted 10 user stories to issues in Project Backlog
* Contributed to UI mockup screens
* Created most of the CRC Cards
* Created Wiki

# Part 3

### Jeffrey Chen

* Helped with making the initial UML Draft
* Created KDocs and skeleton code for some of the classes described in the UML/CRC
* Created all the Owner Screens and the majority of the Entrant Screens
* Implemented listing active reservations functionality for Owner ViewReservationsScreen and EntrantViewReservationScreen
* Implemented Reservation Class and ReservationDB Class

### Albert Zhang

* Helped create the initial UML draft, creating classes (with methods and parameters), linking them, adding multiplicities, etc.
* Created kdocs and skeleton code for many of the classes described in the UML/CRC
* Implemented the app's ability to discern types of users (currently owner or entrant) using the Android device ID.
* Connected owner screens (OwnerApp, OwnerHomeScreen, EditCampsiteScreen, EditLotteryScreen, ViewCampsiteScreen) to backend classes (LotteryDB, CampsiteDB, OwnerHandler)

### David Xia

* Helped create the initial UML draft
* Created kdocs and skeleton code for many of the classes described in the UML/CRC
* Created welcome screen and sign up screen
* Polished entrant home screen and implemented functionality for it (i.e. navigating to reservations screen, reserving a campsite after winning the lottery)
* Created User class
* Refactored and connected UserDB to EntrantHomeScreen, EditProfileScreen, and ProfileScreen

### Rakshit Singh

* Helped create the initial UML draft,kdocs, creating classes, linking them, adding multiplicities, etc.
* Created the User database (UserDB) functions for adding, reading, updating and deleting users, reading several users at once, and saving rule
* Implemented 8 user stories and wrote the backlog issues for the admin user stories
* Built the entrant screens for the reserve flow: rules and available dates, reservation result screen, and the cancel dialog
* Added the automatic lottery draw, which picks winners once the registration period ends

### Jotsaroop Singh

* Helped create the initial UML draft, creating classes (with methods and parameters), linking them, adding multiplicities, etc.
* Implemented Campsite functions, including searching, filtering, and additional functionality
* Expanded UserDB functions, for entrants and owners
* Created the testing file structure

### Raphael Ho

* Helped create the initial UML draft, creating classes (with methods and parameters), linking them, adding multiplicities, etc.
* Helped with kdocs and skeleton code for the classes described in the UML/CRC
* Implemented the backend lottery functions
* Connected campsite details join lottery to backend to actually work

# Part 4

### Jeffrey Chen

* Created browseProfile, removeProfile, browseCampsites and removeCampsites in AdminHandler
* Created Message Class, Notification Class, and MessageLog Class
* Implemented functionality to convert Reservation Class details into CSV format
* Implemented functionality to download CSV for a reserved/cancelled Reservation
* Created ProfileBrowseScreen for Admin
* Implemented functionality for Admin to delete campsites in CampsiteBrowseScreen
* Implemented functionality for Admin to browse and delete profiles in ProfileBrowseScreen
* Refined and expanded KDocs and introductory comments for all classes and Admin/Owner/Entrant/Pinecone App composables following Part 3 Feedback

### David Xia

* Implemented profile pictures
* Implemented campsite images
* Implemented image upload/deletion to firebase in FirebaseImageHandling.kt
* Implemented QR code scanning and generation
* Fixed a race condition with lottery winners using firebase transactions
* Implemented browsing images from profile pictures and campsites for admins
* Implemented image deletion for admins
* Updated Figma to reflect the new UI
* Worked on updating UML to align with changes to our classes

### Raphael Ho

* Fixed lotteries not properly displaying on home screen
* Updated setting dates for lottery
* Fixed reservations having no available dates
* Fixed owners being able to edit another owner's campsite
* Added list of all campsites
* Implemented having multiple owners in one lottery
* Implemented notifications being sent when another owner is involved in lottery
* Updated part of the Figma to reflect the new UI
* Worked on updating UML to align with changes to our classes