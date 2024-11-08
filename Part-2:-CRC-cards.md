
## eventActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to join/unjoin the waiting List| signUpAcitvity |
| Allow entrant to enter personal information | entrantInfoDB |
| Send a notification to entrant if chosen/not chosen from waiting list | notificationActivity | 
| Allow entrants to accept/decline invitation to register if entrant is in invitation list | QRCodeActivity |
| Warned entrants before joining a waiting list that requires geolocation | eventActivityView |
| Allow organizers to generate a unique QR code that links to event | QRCodeDB |
| Allow organizers to enable/disable to geolocation requirement |  |
| Allow organizer to optionally limit number of entrants |  |


## facilityActivity

| Responsibilities | Collaborators |
| --- | --- |
| create a list of events | eventList |
| Allow organizers to create a new event | waitingListAdapter |
| Allow organizers to create and manage facility profile |  |
| Allow admin to remove events |  |
| Allow admin to browse events |  |
| Allow admin to remove facility that violate app policy |  |

## eventActivityView

| Responsibilities | Collaborators
| --- | --- |
| Allow entrants to view event details | eventActivity |
| Allow organizers to upload event poster | QRCodeActivity |
| Allow organizers to update event poster | waitingListAdapter  |
| Allow organizers to view list of entrants who joined |  |
| Allow organizers to view a map of entrants locations |  |
| Allow organizers to see a list of all cancelled entrants |  |
| Allow organizers to see the final list of entrants to enrolled for the event |  |

## waitingListAdapter

| Responsibilities | Collaborators |
| --- | --- |
| Add/remove entrants from waiting list and update database | eventActivity |
| Parse location of entrants from their profile information | profileActivity |
|  | waitingListDB |

## invitationListActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to be chosen from waiting list if a selected entrant declined the invitation | waitingListAdapter |
| Allow organizers to sample a specified number of attendees | eventActivity |
| Allow organizers to draw a replacement applicant from waitingLIst if a selected applicant cancels | |
| Allow organizers to view all chosen entrants | invitationlistView |
| Allow organizers to see final list of entrants who enrolled for event |  |
| Allow organizers to cancel entrants that declined |  |


## notificationActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to opt out of notifications from organizers and admin | eventActivity |
| Allow organizers to send notifications to chosen entrants | waitingList |
| Allow organizers to send notifications to all entrants in waiting list | notificationView |
| Allow organizers to send notification to all cancelled entrants |  |

## notificationView
| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to view notification when chosen | notificationActivity |
| Allow entrants to view notification when not chosen |  |

## QRCodeActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to scan QR Code | QRCodeView |
| Direct entrant to event page | eventActivity |
| Allow entrants to sign up for event through QR Code |  |
| Allow admin to remove QR code data |  |

## posterActivityView
| Responsibilities | Collaborators |
| --- | --- |
| Allow organizers to upload/update an event poster | eventActivity |
| Allow admin to browse/remove posters |  |

## signUpActivity

| Responsibilities | Collaborators |
| --- | --- |
| Store entrant’s personal information | profileInformationView |
| Allow entrant to add profile picture | profilePictureActivity |

## profileView

| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to view their personal information| profileInfoActivity |
| Allow the entrant to view their profile picture | profilePictureActivity |
| Allow the entrant to be identified by device |  |

## profileInfoActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to update their personal information | userProfileDB |
| Allow admin to remove profiles |  |
| Allow admin to browse profiles |  |

## profilePictureActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow entrant to upload profile picture | profilePictureView |
| Allow entrant to remove profilePicture |  |
| Deterministically generate a profile picture if there is no profilePicture uploaded |  |
| Allow admin to remove profile pictures |  |
| Allow admin to browse profile pitcures |  |


