# Users

## User
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the user ID||
|Keeps the name of user||
|Keeps the email of user||
|Keeps the phone number of user||
|Keeps the account type of user (Entrant, Owner, Admin)||
|Tracks if user accepted app rules||
|Keeps the image data of user||

## Entrant
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the active reservation list|Reservation|
|Keeps the past reservation list||
|Keeps the boolean for notification opt out setting||

## Owner
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the campsite list|Campsite|
|Keeps the lottery list|Lottery|
|Keeps the active reservation list|Reservation|
|Keeps the cancelled reservation list|Notification|
|Keeps the past reservation list||
|Keeps the notifications sent list||

## Admin
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|

# Campsites

## Campsite
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the campsite ID|CampsiteDB|
|Keeps the campsite name|Image|
|Keeps the campsite location|Owner|
|Keeps the campsite maximum occupancy||
|Keeps the campsite price||
|Keeps the campsite rating||
|Keeps the optional campsite promotional images||
|Keeps the campsite rules and cancellation policy||
|Keeps the campsite available dates||
|Keeps the campsite currently booked dates||
|Keeps the campsite owner id||
|Keeps the campsite description||
|Keeps the campsite map location||
|Keeps the campsite tags||
|Keeps the campsite sum of rating scores||
|Keeps the campsite count of ratings||
|Adds an interval of days past the present as available days||

## Lottery
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the lottery ID|Campsite|
|Keeps the ID of the owner|LotteryWinner|
|Keeps the list of campsites in the lottery|Entrant|
|Keeps the lottery active time period|Owner|
|Keeps the lottery registration period||
|Keeps the lottery booking period||
|Keeps the number of winners||
|Keeps the waitlist of entrants||
|Keeps the list of lottery winners||
|Tracks the calendar date to choose lottery winners upon registration period expiry||
|Keeps the optional waitlist capacity assigned by Owner||

## LotteryWinner
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the lottery winner id|Entrant|
|Keeps the entrant which won the lottery|Lottery|
|Keeps the lottery that the entrant won|Campsite|
|Keeps the list of campsites included in the lottery||
|Keeps the status of whether this winner has accepted, declined, or is deciding||

## Reservation
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the reservation ID|Entrant|
|Keeps the ID of the entrant which reserved the campsite|Owner|
|Keeps the ID of the owner of the reserved campsite|Campsite|
|Keeps the reserved campsite id||
|Keeps the reservation start and end date||
|Keeps the number of guests||
|Keeps the accepted terms and conditions||
|Returns the Reservation information in the form of CSV-formatted list||
|Returns the Reservation cancellation information in the form of CSV-formatted list||

## Notification
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the shared ID of all notifications that came from one send action|Entrant|
|Keeps the ID of the sender (Owner)|Owner|
|Keeps the ID of the lottery|Lottery|
|Keeps the ID of the recipient (Entrant)||
|Keeps the notification title||
|Keeps the notification message||
|Keeps the date/time of notification||

## Message
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the message ID|Reservation|
|Keeps the reservation ID|User|
|Keeps the campsite ID||
|Keeps the ID of the message sender||
|Keeps the name of the message sender||
|Keeps the ID of the message recipient||
|Keeps the message content||
|Keeps the date and time the message was sent||

## MessageLog
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the list of sent Message objects|Message|
|Gets the list of messages kept in the database|MessageDB|

## ImageData
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the URL of the image||
|Keeps the aspect ratio of the image||

## ImageViewModel
|**Responsibilities**|**Collaborators**|
|Is a subclass of ViewModel|ViewModel|
|Keeps the list of ImageData objects (images)|ImageData|
|Adds a image to the list of images||
|Delete the image from the database and the local list of images||
|Uploads the list of images to the database||

# Handlers

## EntrantHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Join a Lottery waitlist|Lottery|
|Leave a Lottery waitlist|Campsite|
|View policy and guidelines|Reservation|
|Post a campsite review|CampsiteDB|
|Update Profile|UserDB|
|Delete Profile|QRCode|
|Submit a Reservation|Image|
|Cancel a Reservation||
|Search Campsites||
|Upload profile image||
|Scan QR code||

## OwnerHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Register Campsite|Campsite|
|Update Campsite details|LotteryDB|
|Create a Lottery|Lottery|
|Update a Lottery|CampsiteDB|
|Reject a Reservation|Reservation|
|Send a notification|NotificationHandler|
|Send a message|MessageDB|
||Message|
||Notification|

## AdminHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Remove registered Campsites|CampsiteDB|
|Remove Profiles|UserDB|
|Remove Images|ImageDB|
|Browse Campsites|NotificationDB|
|Browse Profiles|MessageLog|
|Browse uploaded Images||
|Remove Owner||
|View all Notifications||
|View all Messages||

## LotteryWinnerHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Choose to accept or decline a Lottery|LotteryWinner|
|Choose Campsite to reserve|Lottery|
|Choose Campsite reserve date|Campsite|
||Reservation|

## NotificationHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Checks Entrant opt out before sending Notification|Entrant|
|Sends Notification on lottery win|Notification|
|Sends Notification on lottery loss|Notification|
|Sends Notification on reservation confirmation|Notification|
|Sends Notification of reservation information upon confirmation|Notification|
|Sends Notification on reservation cancellation|Notification|
|Sends Notification on entrant joining waitlist|Notification|
|Sends Notification made by Owner|Notification|

# Database

## UserDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of User objects in the app|User|
|Stores User object in the Firebase database|User|
|Adds User object in the Firebase database||
|Deletes User object in the Firebase database||
|Updates User object in the Firebase database||
|Set User rules accepted in the database||
|Set User notification opt-out setting in the database||
|Check if User toggled notification opt-out setting in the database||
|Reads User object details in the Firebase database||
|Reads Entrant object details in the Firebase database||
|Reads several User objects in the Firebase database||

## CampsiteDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Campsite objects in the app|Campsite|
|Stores Campsite object in the Firebase database||
|Deletes Campsite object in the Firebase database||
|Updates Campsite object in the Firebase database||
|Updates booked dates of the Campsite upon reservation||
|Reads Campsite object(s) in the Firebase database, with optional filters||

## LotteryDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Lottery objects in the app|Lottery|
|Stores Lottery object in the Firebase database|LotteryWinner|
|Deletes Lottery object in the Firebase database||
|Draw LotteryWinner(s) for lotteries with ended registration periods||
|Remove LotteryWinner from lotteries with ended registration periods||
|Updates Lottery object in the Firebase database||
|Reads Lottery object(s) data from the Firebase database, with optional filters (i.e. waitlist count, owner, etc.)||
|Stores Entrant object in the list of waitlist Entrants in the Firebase database|Entrant|
|Add Entrant object to the waitlist of Entrants in the lottery locally and in Firebase database||
|Deletes Entrant object from the waitlist of Entrants in the Firebase database||

## ReservationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Reservation objects in the app|Reservation|
|Stores Reservation object in the Firebase database|Owner|
|Deletes Reservation object in the Firebase database|Entrant|
|Updates Reservation object in the Firebase database|Campsite|
|Reads Reservation object(s) in the Firebase database, with optional filters(i.e. by Owner, Entrant, Campsite, etc.)||

## NotificationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Notification objects in the app|Notification|
|Stores Notification object in the Firebase database|Owner|
|Reads Notification object details in the Firebase database|Entrant|
|Display all Notification objects for Admin||

## MessageDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Message objects in the app|Message|
|Stores Message object in the Firebase database||
|Deletes Message object in the Firebase database||
|Updates Message object in the Firebase database||
|Reads Message object details in the Firebase database||

## ImageDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Stores Image object in the Firebase database|Image|
|Deletes Image object in the Firebase database||
|Updates Image object in the Firebase database||
|Reads Image object details in the Firebase database||