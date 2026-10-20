# Users

## User
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the user ID||
|Keeps the name of user||
|Keeps the email of user||
|Keeps the phone number of user||
|Keeps the user settings of user||
|Keeps the device identification of user||
|Keeps the account type of user (Entrant, Owner, Admin)||

## Entrant
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the active reservation list|Reservation|
|Keeps the past reservation list|Reservation|
|Keeps the boolean for notification opt out setting||
|Keeps the profile|Profile|

## Profile
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the Entrant which the profile belongs to|Entrant|
|Keeps the profile Image|Image|

## Owner
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the campsite list|Campsite|
|Keeps the lottery list|Lottery|
|Keeps the active reservation list|Reservation|
|Keeps the past reservation list|Reservation|
|Keeps the cancelled reservation list|Reservation|
|Keeps the notifications sent list|Notification|

## Admin
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps a fake owner profile|Owner|
|Keeps a fake entrant profile|Entrant|

# Campsites

## Campsite
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the campsite ID||
|Keeps the campsite name||
|Keeps the campsite location||
|Keeps the campsite maximum occupancy||
|Keeps the campsite price||
|Keeps the campsite rating|CampsiteDB|
|Keeps the optional campsite promotional image|Image|
|Keeps the campsite rules and cancellation policy||
|Keeps the campsite available dates||
|Keeps the campsite currently booked dates||
|Keeps the campsite owner|Owner|
|Keeps the QR code|QRCode|
|Keeps the campsite description||
|Keeps the campsite amenities||
|Keeps the campsite map location||
|Keeps the campsite tags||

## Lottery
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the list of campsites in this lottery|Campsite|
|Keeps the waitlist of entrants|Entrant|
|Keeps the lottery active time period||
|Keeps the lottery registration period||
|Keeps the lottery booking period||
|Keeps the number of winners|Owner|
|Keeps the list of lottery winners|LotteryWinner|
|Tracks the calendar date to choose lottery winners upon registration period expiry|LotteryWinner|
|Keeps the optional waitlist capacity assigned by Owner|Owner|

## LotteryWinner
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the entrant which won the lottery|Entrant|
|Keeps the lottery that this entrant won|Lottery|
|Keeps the status of whether this winner has accepted, declined, or is deciding||
|Keeps the Campsite object of the chosen campsite|Campsite|

## Reservation
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the entrant which reserved the campsite|Entrant|
|Keeps the owner of the reserved campsite|Owner|
|Keeps the reserved campsite|Campsite|
|Keeps the reservation start and end date||
|Keeps the number of guests||
|Keeps the accepted terms and conditions||
|Keeps the Reservation information as a CSV||
|Keeps the Reservation cancellation information as a CSV||
|Update campsite available dates|Campsite|
|Update campsite booked dates|Campsite|

## Notification
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the notification message||
|Keeps the entrant notification was sent to|Entrant|
|Keeps the owner which sent the notification|Owner|

## QRCode
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps QR Code image||
|Keeps link to a Campsite|Campsite|
|Generates QR Code||

## Message
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the message ID||
|Keeps the message content||
|Keeps the owner which sent the message|Owner|
|Keeps the entrant which received the message|Entrant|
|Keeps the reservation associated with the message|Reservation|
|Keeps the date and time the message was sent||

## MessageLog
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the list of sent Message objects|Message|
|Displays the message log to the admin|MessageDB|

## Image
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the image to be displayed||

# Handlers

## EntrantHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Join a Lottery waitlist|Lottery|
|Leave a Lottery waitlist|Lottery|
|View policy and guidelines||
|Give campsite rating|Campsite|
|Update Profile|UserDB|
|Delete Profile|UserDB|
|Cancel a Reservation|Reservation|
|Search Campsites|CampsiteDB|
|Filter Campsites|CampsiteDB|
|Upload Profile Image|Profile|
||Image|
|Scan QR code|QRCode|

## OwnerHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Register Campsite|Campsite|
||CampsiteDB|
|Update Campsite details|Campsite|
|Create a Lottery|Lottery|
||LotteryDB|
|Update a Lottery|Lottery|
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
|Browse Campsites|CampsiteDB|
|Browse Profiles|UserDB|
|Browse uploaded Images|ImageDB|
|Remove Owner|UserDB|
|View all Notifications|NotificationDB|
|Switch to Owner view|Admin|
|Switch to Entrant view|Entrant|
|View all Messages|MessageLog|

## DisplayCampsite
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the Campsite object to display|Campsite|
|Display Campsite details|Campsite|
|Display Campsite summary|Campsite|
|Display Campsite currently booked dates|Campsite|
|Display Campsite available dates|Campsite|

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
|Deletes User object in the Firebase database||
|Updates User object in the Firebase database||
|Reads User object details in the Firebase database||

## CampsiteDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Campsite objects in the app|Campsite|
|Stores Campsite object in the Firebase database||
|Deletes Campsite object in the Firebase database||
|Updates Campsite object in the Firebase database||
|Reads Campsite object in the Firebase database||

## LotteryDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Lottery objects in the app|Lottery|
|Stores Lottery object in the Firebase database|Lottery|
|Deletes Lottery object in the Firebase database||
|Updates Lottery object in the Firebase database||
|Reads Lottery object details in the Firebase database||
|Stores Entrant object in the list of waitlist Entrants in the Firebase database|Entrant|
|Deletes Entrant object from the list of waitlist Entrants in the Firebase database||

## ReservationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Reservation objects in the app|Reservation|
|Stores Reservation object in the Firebase database|Reservation|
|Deletes Reservation object in the Firebase database||
|Updates Reservation object in the Firebase database||
|Reads Reservation object details in the Firebase database||

## NotificationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Notification objects in the app|Notification|
|Stores Notification object in the Firebase database|Notification|
|Reads Notification object details in the Firebase database||
|Display all Notification objects for Admin||

## MessageDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Message objects in the app|Message|
|Stores Message object in the Firebase database|Message|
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