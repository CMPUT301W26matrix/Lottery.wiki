| 1      |  User |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Store a unique id number| Entrant |
| 2. Record profile info(like name, email and phone number)| Organizer        |
| 3. password(encrypted by SHA 256)        | Admin        |
| 4. store device info( to identified by user's device)| Notification |
***
| 2      | Entrant |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. store waiting list that the entrant registered for   | User        |
| 2. join/leave waiting list| Event |
| 3. accept/decline the invitation| Sampling Service |
| 4. manage notification preferrence(via email, message or app)| Notification |

***
| 3      | Organizer |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. create event and generate QR code, upload/update poster  | Event        |
| 2. set a registration period for created event| Event |
| 3. view entrants in the list(text and visual)| WaitingList |
| 4. manage notification preferrence(via email, message or app)| Notification |
| 5. enable/disable the geolocation requirement| Event |
| 6. notify entrants on specific point(e.g. won the lottery/selected/cancelled/final registered)| Notification |
| 7. view a list of all chosen entrants who are invited to apply/cancelled/finally registered| Event |
| 8. export final list in CSV format| Event |
| 9. cancel entrants that did not sign up for the event| Entrant |
| 10. set number of attendees for sampling| SamplingService |
| 11. draw a replacement applicant when a elected applicant cancels/rejects.| SamplingService |
***
| 4.      |  Admin|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. remove events/profiles/images/organizers   | Event, User, Organizer, Notification       |
| 2. view events/profiles/images/logs of all notifications sent to entrants by organizers| User, Event, Notification |
***
|  5.     |  Event|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. store info(name, description, a time and place, registration start time and end time, optional promotional poster(url), organizer, entrants, attendees (accepted), price per person, topic(faciliate filter by interests), event capacity)   | Organizer, Entrant, WaitingList, Notification       |
| 2. store waiting list  and status(non-invited/invited/cancelled/accepted)| WaitingList |
***
|   6.    |  SamplingService|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. provide an algorithm to fairly sample an invitation list given the waiting list and capacity  | Event(call it to get invitation list when registration end)       |
***
|    7.   | WaitingList |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. add/delete entrant   | Entrant        |
| 2. provide capacity check when adding a new entrant| Event |


|    8.   | Notification |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Send notifications to user (win /lose /cancelled /updates   | User        |
| 2. Notification Preference (email/app/message) |Entrant    |
| 3. Receive request from Organizer to notify entrants  | Organizer   |
| 4. Trigger notifications after sampling results    | Sampling Service |
| 5. Keep record of sent notifications (for admin logs) | Event   |