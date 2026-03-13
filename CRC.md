UPDATE MVC
CRC 1: User MVC Pattern
Model:
| 1      |  User |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Store a unique id number| Entrant |
| 2. Record profile info(like name, email and phone number)| Organizer        |
| 3. password_hash        | Admin        |
| 4. store device info( to identified by user's device)| Notification |
***
View:
***
| 1      |  GeneralSignInActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. authenticates users with Firebase Auth using email/password| User |
| 2. navigate users to the start page according to their roleche| FirebaseAuth  |
| 3. Stores session information in SharedPreferences  |    FirebaseUser    |
| 4. initialize sign in page view| FirebaseFirestore |
***
controller:
***
| 1      |  GeneralSignInActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. authenticates users with Firebase Auth using email/password| User |
| 2. navigate users to the start page according to their roleche| FirebaseAuth       |
| 3. Stores session information in SharedPreferences  |     FirebaseUser  |
| 4. initialize sign in page view |FirebaseFirestore|
***
| 2      | Entrant |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. store waiting list that the entrant registered for   | User        |
| 2. join/leave waiting list| Event |
| 3. accept/decline the invitation||
| 4. manage notification preferrence(via email, message or app)||

***
| 3      | Organizer |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. create event and generate QR code, upload/update poster  | Text        |
| 2. set a registration period for created event||
| 3. view entrants in the list(text and visual)||
| 4. manage notification preferrence(via email, message or app)||
| 5. enable/disable the geolocation requirement||
| 6. notify entrants on specific point(e.g. won the lottery/selected/cancelled/final registered)||
| 7. view a list of all chosen entrants who are invited to apply/cancelled/finally registered||
| 8. export final list in CSV format||
| 9. cancel entrants that did not sign up for the event||
| 10. set number of attendees for sampling||
| 11. draw a replacement applicant when a elected applicant cancels/rejects.||
***
| 4.      |  Admin|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. remove events/profiles/images/organizers   | Text        |
| 2. view events/profiles/images/logs of all notifications sent to entrants by organizers||
***
|  5.     |  Event|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. store info(name, description, a time and place, registration start time and end time, optional promotional poster(url), organizer, entrants, attendees (accepted), price per person, topic(faciliate filter by interests), event capacity)   | Text        |
| 2. store waiting list  and status(non-invited/invited/cancelled/accepted)||
***
|   6.    |  SamplingService|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. provide an algorithm to fairly sample an invitation list given the waiting list and capacity  | Event(call it to get invitation list when registration end)       |
***
|    7.   | WaitingList |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. add/delete entrant   | Text        |
| 2. provide capacity check when adding a new entrant||


|    8.   | Notification |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Send notifications to user (win /lose /cancelled /updates   | User        |
| 2. Notification Preference (email/app/message) |Entrant    |
| 3. Receive request from Organizer to notify entrants  | Organizer   |
| 4. Trigger notifications after sampling results    | Sampling Service |
| 5. Keep record of sent notifications (for admin logs) | Event   |