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

## UserDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of User objects in the app|
|Stores User object in the Firebase database||
|Deletes User object in the Firebase database||
|Updates User object in the Firebase database||
|Reads User object details in the Firebase database||

## Entrant
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the active reservation list||
|Keeps the past reservation list| |
|Keeps boolean for notification opt out setting||

## Owner
|**Responsibilities**|**Collaborators**|
|---|---|
|Is a subclass of User|User|
|Keeps the campsite list||
|Keeps the lottery list||
|Keeps the active reservation list||
|Keeps the past reservation list||
|Keeps the notifications sent list||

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
|Keeps the optional campsite promotional image||
|Keeps the campsite rules and cancellation policy||
|Keeps the campsite available dates||
|Keeps the campsite owner||
|Keeps the campsite entrant reservation list||

## CampsiteDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Campsite objects in the app|
|Stores Campsite object in the Firebase database||
|Deletes Campsite object in the Firebase database||
|Updates Campsite object in the Firebase database||
|Reads Campsite object in the Firebase database||
|Stores Entrant object in the list of Entrants in the Firebase database||
|Deletes Entrant object from the list of Entrants in the Firebase database||

## Lottery
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the list of campsites in this lottery|Campsites|
|Keeps the waitlist of entrants||
|Keeps the lottery active time period||
|Keeps the lottery registration period||
|Keeps the lottery booking period||
|Keeps the number of winners|Owner|
|Keeps the list of lottery winners|
|Tracks the calendar date to select lottery winners upon registration period expiry|
|Keeps the optional waitlist capacity assigned by Owner|Owner|

## LotteryDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Lottery objects in the app||
|Stores Lottery object in the Firebase database||
|Deletes Lottery object in the Firebase database||
|Updates Lottery object in the Firebase database||
|Reads Lottery object details in the Firebase database||

## LotteryWinner
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the entrant which won the lottery|Lottery|
|Keeps the lottery that this entrant won|Lottery|
|Keeps the status of whether this winner has accepted, declined, or is deciding||

## Reservation
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the entrant which reserved the campsite|Entrant|
|Keeps the owner of the reserved campsite|Owner|
|Keeps the reserved campsite|Campsite|

## ReservationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Reservation objects in the app|
|Stores Reservation object in the Firebase database||
|Deletes Reservation object in the Firebase database||
|Updates Reservation object in the Firebase database||
|Reads Reservation object details in the Firebase database||

## Notification
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the notification message||
|Keeps the entrant notification was sent to||
|Keeps the owner which sent the notification||

## NotificationDB
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the local list of Notification objects in the app||
|Stores Notification object in the Firebase database||
|Reads Reservation object details in the Firebase database||

## NotificationHandler
|**Responsibilities**|**Collaborators**|
|---|---|
|Sends Notification on lottery win||
|Sends Notification on lottery loss||
|Sends Notification on reservation confirmation||
|Sends Notification of reservation information upon confirmation||
|Sends Notification on reservation cancellation||
|Sends Notification on entrant joining waitlist||

