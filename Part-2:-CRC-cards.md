# Events

## eventActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to join/unjoin the waiting List| signUpAcitvity |
| Send a notification to entrant if chosen/not chosen from waiting list | notificationActivity | 
| Allow entrants to be chosen from waiting list if a selected entrant declined the invitation | invitationListActivity |
| Allow entrants to accept/decline invitation to register if entrant is in invitation list | QRCodeActivity |
| Allow entrants to sign up for event through QR Code | eventActivityView |
| Allow organizers to create a new event | waitingListAdapter  |
| Allow admin to remove events | |
| Allow admin to browse events |  |

## eventActivityView

| Responisbilities | Collaborators
| --- | --- |
| Allow entrants to view event details | eventActivity |
| Allow entrant to view event poster | QRCodeActivity |
| Allow entrants to view event details in app through QR Code | waitingListAdapter  |
| Allow organizers to view list of entrants who joined |  |

## waitingListAdapter

| Responsibilities | Collaborators |
| --- | --- |
|  | eventActivity |
| Parse location of entrants from profileActivity | profileActivity |
| Allow organizers to view a map of entrants locations | notificationActivity |
| Allow organizer to optionally limit number of entrants |  |

## signUpActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to enter personal information | entrantProfileDB |
| Store entrant’s personal information | profileInformationView |
| Allow entrant to edit profile picture | profilePictureActivity |

## notificationActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to opt out of notifications from organizers and admin | eventActivity |
| Allow organizers to send notifications to chosen entrants | waitingList |
| Allow organizers to send notifications to all entrants in waiting list |  |
| Allow organizers to send notification to all cancelled entrants |  |

## QRCodeActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to scan QR Code | QRCodeView |
| Direct entrant to event page | eventActivity |
| Allow organizers to generate a unique QR code that links to event |  |
| Allow admin to remove QR code data |  |

## posterActivityView
| Responsibilities | Collaborators |
| --- | --- |
| Allow organizers to upload an event poster | eventActivity |
| Allow organizers to update an event poster |  |
| Allow admin to remove posters |  |
| Allow admin to browse posters |  |

## invitationListActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allow organizers to sample a specified number of attendees | eventActivity |
| Allow organizers to draw a replacement applicate from waitingLIst if a selected applicant cancels | waitingListView |
| Allow organizers to view all chosen entrants | invitationlistView |
| Allow organizers to see final list of entrants who enrolled for event |  |
| Allow organizers to cancel entrants that declined |  |

# User Profile

## profileView
| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to view their profile | |

## profileInformationActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allow the entrant to update their personal information |  |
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

# Update Ideas
- Add facilities (allow admin to remove facilities that violate app policy
- Allow entrants to be identified by their devices (quick log in)
- Split up event activity to controller, view, model
- Organize cards into defining sections

