# Users

## User
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the user ID||
|Keeps the name of user||
|Keeps the email of user||
|Keeps the phone number of user||
|Keeps the login details of user||
|Keeps the user settings of user||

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
|Keeps the campsite location||
|Keeps the campsite available dates||
|Keeps the campsite maximum occupancy||
|Keeps the campsite rating|PineconeDB|
|Keeps the campsite reservation list||

## Lottery
|**Responsibilities**|**Collaborators**|
|---|---|
|Keeps the list of campsites in this lottery|Campsites|
|Keeps the waitlist of entrants||
|Keeps the lottery active time period||
|Keeps the lottery active registration period||
|Keeps the lottery active booking period||
|Keeps the number of winners|Owner|
|Keeps the optional waitlist capacity assigned by Owner|Owner|


