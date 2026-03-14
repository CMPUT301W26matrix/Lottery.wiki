UPDATE MVC \
**CRC 1: User MVC Pattern** \
Model:
|     |  User |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Store a unique id number| Entrant |
| 2. Record profile info(like name, email and phone number)|  FirebaseFirestore    |
| 3. password_hash        | Admin        |
| 4. store device info( to identified by user's device)| |
***
View:
|      |  activity_general_sign_in |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display textInput for user to enter their info for authenticate| GeneralSignInActivity |
| 2. display a button for user to authenticate and navigate to start page if authenticated|   |
***
|      |  activity_entrant_registration/ activity_organizer_registration |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display textInput for user to enter their info for registration| Entrant/OrganizerRegistrationActivity |
***
Controller:
|     |  GeneralSignInActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. authenticates users with Firebase Auth using email/password| User |
| 2. navigate users to the start page according to their roleche| FirebaseAuth       |
| 3. Stores session information in SharedPreferences  |     FirebaseUser  |
| 4. initialize sign in page view |FirebaseFirestore|
***
|      |  Entrant/OrganizerRegistrationActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. check and store the registration data| activity_entrant_registration/ activity_organizer_registration |
||firebaseFirestore|
***
**CRC 2: Entrant MVC Pattern**\
Model:
|       | Entrant |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. sotre location when they registered   | User        |
| 2. store registration time/ (invited time/cancelled time/signed up time if possible) ||
| 3. store userid, username(faciliate rendering)||
***
View:
|       | entrants_list |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. rendering entrants to a list   | Entrant       |
| 2. display a button for organizer to display details| entrant_details_fragment |
***
|       | entrant_details_fragment |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. rendering entrants to a list   | Entrant       |
| 2. display a button for organizer to display details| details_fragment |
***
Controller: 
|       | entrantsListActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. fetch data from firebase   | Entrant       |
| 2. sent different data collections to adapter to redering the list| details_fragment |
|3. commit the sampling result to the db|sample_fragment|
|4. display entrants location on the map | view_location|
***
||sampleFragment|
| ----------- | ----------- |
|1. prompt organizer to decide total number of entrants withdraw from waited list|entrantsListActivity|
|2. send the number back to entrantsListActivity for it to handle with db||
***
Controller:
|       | invitedListAdapter etc. 4 list adapter |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. rendering entrants of a specific type to a list   | Entrant       |
| | details_fragment |
***
CRC 3: Event Controller MVC Pattern \
Model
|     |  Event|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. store info(name, description, a time and place, registration start time and end time, optional promotional poster(url), organizer, entrants, attendees (accepted), price per person, topic(faciliate filter by interests), event capacity etc.)   | OrganizerCreateEventActivity        |
| 2. store waiting list  and status(non-invited/invited/cancelled/accepted)|OrganizerEventDetailsActivity|
||FirebaseFirestore|
***
View:
|   |  activity_organizer_create_event|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display create event form  | OrganizerCreateEventActivity        |
| 2. button for QR code generation||
***
|   |  dialog_organizer_upload_poster|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. preview selected poster  | OrganizerCreateEventActivity        |
| 2. browse photos||
***
|   |  activity_organizer_browse_events|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display events list owned by organizer | OrganizerBrowseEventsActivity        |
***
|   |  activity_organizer_event_details|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display events details | OrganizerEventDetailsActivity        |
***
|   |  item_event|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display a event card | EventAdapter|
***
Controller:
|   |  EventAdapter|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. bind event data to view | item_event     |
***
|   |  OrganizerEventDetailsActivity|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. set details of event| entrantsListView       |
| 2. implement switch to view waiting list of the event ||
***
|   |  OrganizerBrowseEventsActivity|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. set events list owned by organizer | OrganizerEventDetailsActivity        |
| 2. set summary of events owned by organizer ||
| 3. set the navigation bar |FirebaseFirestore|
***
|   |  OrganizerCreateEventActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1.  Provides UI for entering event details (Title, Date, Capacity, etc.)| FirebaseFirestore        |
| 2.  Handles both creation of new events and editing of existing ones | QRCodeUtils |
| 3.  Enforces business rules such as registration deadline validation and waiting list limit enforcement |   Event  |
| 4.  Manages promotional QR code generation and poster selection ||
***
|   |  EventValidationUtils |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. validating event-related data.| OrganizerCreateEventActivity|
***
| | EventValidationUtils|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. Provides methods to generate unique QR content strings and render them as Bitmaps|OrganizerCreateEventActivity|

**CRC 4: Notification MVC Pattern** 
Model: 
|     | Notification |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. notification content   | NotificaitonActivity      |
| 2. status of a notification(read/unread) | FirebaseFireStore|
| 3. recipient decision  |   |
***
View:\
|     | activity_notifications |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display notification list   | NotificaitonsActivity      |
| | |NotificaitonAdapter|
***
|     | activity_notifications |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display notification list   | NotificaitonsActivity      |
| | |NotificaitonAdapter|
***
|     | notification_item |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display notification details  | notificationAdapter      |
***
|     | notification_fragment |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display a textinput for organizer to enter the message   | notificaitonFragment      |
***
Controller: \
|      | NotificationsActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. notification content   | NotificaitonActivity      |
| 2. status of a notification(read/unread) | FirebaseFireStore|
| 3. recipient decision  |   |
***
|      | NotificationFragment |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. pass notification content  to  |    entrantsListActivity  |
| 2. ask organizer input the content they want to send ||
***
|      | NotificationAdapter |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. bind notifications data to a view   | item_notification      |
***
**CRC 5:Admin MVC Pattern** 
Model: None(using User, Event)
***
View:
|      |  activity_admin_browse_events|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display all  events | AdminBrowseEventsActivity        |
***
|      |  activity_browse_profiles|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display all  users | AdminBrowseProfilesActivity       |
***
|      |  activity_admin_event_details |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display event details|  AdminEventDetailsActivity|
***
|      |  activity_admin_sign_in |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. display textInput for admins to enter their info for authenticate| AdminSignInActivity |
***
Controller:
|      |  AdminBrowseEventsActivity|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. fetch all events | FirebaseFirestore        |
***
|      |  AdminBrowseProfilesActivity|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. fetch all users | FirebaseFirestore        |
***
|      |  AdminSignInActivity |
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. authentication | FirebaseFirestore        |
***
|      | AdminEventDetailsActivity|
| ----------- | ----------- |
| Responsibilities      | Collaborators    |
| 1. fetch event deatils | FirebaseFirestore        |
| 2. delete event in the db if needed| Event|