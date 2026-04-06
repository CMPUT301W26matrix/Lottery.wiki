# User Interface Mockups and Storyboard Sequences

<p>
This section documents the current implemented user interface of the Lottery Event Application and the main storyboard sequences supported by the completed system. The mockups below focus on the major screens and important temporary states for entrants, organizers, and administrators. The storyboard sequences illustrate how users move between screens through input and actions, and they demonstrate how the implemented interface supports the project requirements.
</p>

---

## 2.1 Main User Interface Mockups

### Entrant Screens

#### 1. Role Entry / Main Entry Screen

<p align="center">
  <img src="images/role_entry.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows the user to enter the application and choose or access the correct role-based flow.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Role selection / role entry options<br>
      2. Entry point for entrant, organizer, and admin flows<br>
      3. Initial navigation into the system
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.02.01, US 01.07.01</td>
  </tr>
</table>

---

#### 2. Entrant Dashboard

<p align="center">
  <img src="images/entrant_dashboard.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Acts as the main entrant landing page for browsing available events and accessing key entrant features.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Event list for browsing available events<br>
      2. Search / filter controls for narrowing event choices<br>
      3. Navigation entry points to notifications, QR scan, history, and profile
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.01.04, US 01.01.05, US 01.01.06</td>
  </tr>
</table>

---

#### 3. Entrant Event Details (Before Joining)

<p align="center">
  <img src="images/entrant_event_details_before.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Displays event information before registration and allows the entrant to view constraints and join the waitlist.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Event title, poster, organizer, and description<br>
      2. Registration conditions such as deadlines or restrictions<br>
      3. Join Waitlist action before the entrant is registered
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.01.01, US 01.05.04, US 01.05.05, US 01.06.02, US 01.08.01, US 01.08.02</td>
  </tr>
</table>

---

#### 4. Entrant Event Details (After State Update)

<p align="center">
  <img src="images/entrant_event_details_after.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Shows how the same screen changes after the entrant joins the waitlist, receives an invitation, or changes participation state.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Updated state label such as Waitlisted, Invited, or Accepted<br>
      2. State-based actions such as Leave, Accept, or Decline<br>
      3. Dynamic warning or message area when rejoining is blocked or conditions change
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.01.02</td>
  </tr>
</table>

---

#### 5. Entrant Notifications Inbox

<p align="center">
  <img src="images/entrant_my_events_waitlisted.png" width="38%">
  <img src="images/entrant_notifications.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Provides a central place for entrants to receive event invitations, updates, and status notifications.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Notification list with event-related messages<br>
      2. Read / unread state for notification awareness<br>
      3. Navigation path into event-specific action screens
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.04.01, US 01.04.02, US 01.04.03, US 01.05.01, US 01.02.03, US 01.01.03, US 01.05.01, US 01.05.06, US 01.05.07, 01.09.01, US 01.05.03, US 01.05.02</td>
  </tr>
</table>

---

#### 6. Entrant QR Scanner

<p align="center">
  <img src="images/entrant_qr_scan.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows entrants to scan an event QR code and navigate directly to the related event flow.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Camera-based QR scanning interface<br>
      2. QR input as an alternative access path to event details<br>
      3. Transition from scanned code to the digital event screen
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>01.06.01</td>
  </tr>
</table>

---

#### 7. Entrant Profile Management

<p align="center">
  <img src="images/entrant_profile.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Lets entrants manage personal information, profile image, interests, and system preferences.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Profile fields such as name and contact information<br>
      2. Avatar editing controls<br>
      3. Preference toggles such as geolocation and notifications
      4. Lottery guidelines
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 01.02.02, US 01.02.04, US 01.04.03</td>
  </tr>
</table>

---

### Organizer Screens

#### 8. Organizer Dashboard

<p align="center">
  <img src="images/organizer_dashboard.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Provides the organizer’s main overview of created events and serves as the entry point for event management.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Organizer-owned event list<br>
      2. Quick access to create, view, and manage events<br>
      3. Navigation into event details and organizer functions
    </td>
  </tr>
</table>

---

#### 9. Organizer Create Event

<p align="center">
  <img src="images/organizer_create_event.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows the organizer to configure a new lottery event and define its rules and constraints.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Form inputs for title, capacity, and event deadlines<br>
      2. Poster upload / image configuration<br>
      3. QR-related and registration-related setup fields
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 02.01.01, US 02.01.02, US 02.01.04, US 02.02.03, US 02.03.01, US 02.04.01</td>
  </tr>
</table>

---

#### 10. Organizer Event Details

<p align="center">
  <img src="images/organizer_event_details.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Displays an organizer-owned event and provides management actions for that event.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Event overview and configuration summary<br>
      2. Entry points to manage entrants and notifications<br>
      3. Organizer-specific management controls
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 02.01.03, US 02.08.01, US 02.08.02, US 02.09.01, US 02.04.02</td>
  </tr>
</table>

---

#### 11. Entrants Management

<p align="center">
  <img src="images/entrants_management.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows organizers to review participant groups and perform waitlist and selection-related actions.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Grouped entrant states such as waitlisted, invited, accepted, or cancelled<br>
      2. Selection / draw / notify actions for participant management<br>
      3. Operational view of the lottery workflow from the organizer side
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 02.02.01, US 02.02.02 02.05.02, US 02.05.03,US 02.06.01, US 02.06.02, US 02.06.03, US 02.06.04, US 02.06.05 </td>
  </tr>
</table>

---

#### 12. Organizer Notifications

<p align="center">
  <img src="images/organizer_notifications.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows organizers to compose and send notifications to selected groups of entrants.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Notification message composition interface<br>
      2. Recipient group selection or targeting options<br>
      3. Send action for event-related communication
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 02.05.01, US 02.07.01, US 02.07.02, US 02.07.03</td>
  </tr>
</table>

---

#### 13. Organizer QR Code Detail

<p align="center">
  <img src="images/organizer_qr_detail.png" width="38%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Displays the event QR code and supports the organizer-side QR workflow.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Generated QR code for the selected event<br>
      2. Event identification context for the QR code<br>
      3. Sharing or usage support for QR-based access
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 02.02.01</td>
  </tr>
</table>

---

### Admin Screens

---

#### 14. Admin Browse Events

<p align="center">
  <img src="images/admin_browse_events.png" width="40%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows administrators to review event records and moderate event-related content across the system.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Event list for administrator review<br>
      2. Access to event-specific moderation actions<br>
      3. Oversight of event content in the system
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 03.01.01, US 03.04.01, US 03.10.01</td>
  </tr>
</table>

---

#### 15. Admin Browse Profiles

<p align="center">
  <img src="images/admin_browse_profiles.png" width="40%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows administrators to review user profiles and perform moderation-related actions when needed.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Profile list for moderation review<br>
      2. Administrative access to user records<br>
      3. Entry point to profile-level moderation actions
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 03.02.01, US 03.05.01, US 03.07.01</td>
  </tr>
</table>

---

#### 16. Admin Images

<p align="center">
  <img src="images/admin_images.png" width="40%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Allows administrators to review uploaded images in the system, such as posters or profile-related visual content.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Image list or gallery for administrator review<br>
      2. Centralized access to uploaded visual content<br>
      3. Administrative oversight of image-related records
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 03.03.01, US 03.06.01</td>
  </tr>
</table>

---

#### 17. Admin Logs

<p align="center">
  <img src="images/admin_logs.png" width="40%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Displays system log information for administrative review and supports overall monitoring of application activity.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Log list or log record display<br>
      2. Administrative visibility into recorded system activity<br>
      3. Centralized review of event- or notification-related log information
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 03.08.01</td>
  </tr>
</table>

---

#### 18. Admin Settings

<p align="center">
  <img src="images/admin_settings.png" width="40%">
</p>

<table>
  <tr>
    <td width="22%"><strong>Purpose</strong></td>
    <td width="78%">Displays administrator account information and provides account-related actions such as editing the profile, switching roles, and logging out.</td>
  </tr>
  <tr>
    <td><strong>Important Elements</strong></td>
    <td>
      1. Administrator identity and account information<br>
      2. Role-switching actions such as <strong>Switch to Entrant</strong> and <strong>Switch to Organizer</strong><br>
      3. Account management controls such as profile editing and logout
    </td>
  </tr>
  <tr>
    <td><strong>Requirement References</strong></td>
    <td>US 03.09.01</td>
  </tr>
</table>

---

## 2.2 Important Dialogs and Temporary UI States

<p>
In addition to the main screens above, the application also includes several temporary interface states and dialogs that are important to the user experience and system logic.
</p>

<table>
  <tr>
    <td width="30%"><strong>Dialog / Temporary State</strong></td>
    <td width="70%"><strong>Description</strong></td>
  </tr>
  <tr>
    <td><strong>Geolocation Requirement Warning</strong></td>
    <td>Shown before joining a waitlist when location-related requirements or permissions are relevant.</td>
  </tr>
  <tr>
    <td><strong>Avatar Options Bottom Sheet</strong></td>
    <td>Lets the user choose how to set or remove a profile image.</td>
  </tr>
  <tr>
    <td><strong>Lottery Draw Confirmation</strong></td>
    <td>Confirms organizer actions before participant selection or draw-related operations are executed.</td>
  </tr>
  <tr>
    <td><strong>Updated Event Participation State</strong></td>
    <td>Changes visible buttons and messages in the event details screen according to statuses such as waitlisted, invited, accepted, declined, or blocked.</td>
  </tr>
  <tr>
    <td><strong>Notification Badge / Unread State</strong></td>
    <td>Highlights unread notifications and indicates that new action-related information is available.</td>
  </tr>
</table>

---

## 2.3 Storyboard Sequences

<p>
The following storyboard sequences show how the implemented interface supports major user flows. Each sequence highlights screen transitions caused by user input or system state changes.
</p>

### Sequence A: Entrant Browses and Joins an Event

<table>
  <tr>
    <td width="18%"><strong>Step</strong></td>
    <td width="32%"><strong>Screen</strong></td>
    <td width="50%"><strong>Transition / User Action</strong></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Entrant Dashboard</td>
    <td>User browses available events and selects one event card.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Entrant Event Details</td>
    <td>User reviews event information and taps <strong>Join Waitlist</strong>.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Geolocation Warning / Temporary State</td>
    <td>If applicable, the system requests confirmation or location-related permission handling.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Entrant Event Details (Updated State)</td>
    <td>The screen updates and shows the entrant as <strong>Waitlisted</strong>.</td>
  </tr>
</table>

<p><strong>Requirement References:</strong> US 01.08.01, US 01.08.02, US 01.01.01, US 01.01.02</p>

<p align="center">
  <img src="images/entrant_dashboard.png" width="23%">
  <img src="images/entrant_event_details_before.png" width="23%">
  <img src="images/geolocation_warning.png" width="23%">
  <img src="images/entrant_event_details_after.png" width="23%">
</p>

---

### Sequence B: Entrant Scans a QR Code to Access an Event

<table>
  <tr>
    <td width="18%"><strong>Step</strong></td>
    <td width="32%"><strong>Screen</strong></td>
    <td width="50%"><strong>Transition / User Action</strong></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Entrant Dashboard</td>
    <td>User taps <strong>Scan QR</strong>.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Entrant QR Scanner</td>
    <td>User scans a valid event QR code.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Entrant Event Details</td>
    <td>The system opens the event linked to the scanned QR code.</td>
  </tr>
</table>

<p><strong>Requirement References:</strong> US 01.06.01</p>

<p align="center">
  <img src="images/entrant_dashboard.png" width="30%">
  <img src="images/entrant_qr_scan.png" width="30%">
  <img src="images/entrant_event_details_before.png" width="30%">
</p>

---

### Sequence C: Entrant Receives and Responds to an Invitation

<table>
  <tr>
    <td width="18%"><strong>Step</strong></td>
    <td width="32%"><strong>Screen</strong></td>
    <td width="50%"><strong>Transition / User Action</strong></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Entrant Notifications Inbox</td>
    <td>User opens an invitation-related notification.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Entrant Event Details</td>
    <td>The system navigates to the related event details page.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Entrant Event Details (Updated Invitation State)</td>
    <td>User taps <strong>Accept</strong> or <strong>Decline</strong>, and the screen updates accordingly.</td>
  </tr>
</table>

<p><strong>Requirement References:</strong> 01.05.01, 01.05.02, 01.05.03, 01.05.04, 01.05.06</p>

<p align="center">
  <img src="images/entrant_notifications.png" width="30%">
  <img src="images/entrant_event_details_after.png" width="30%">
  <img src="images/entrant_event_details_after.png" width="30%">
</p>

---

### Sequence D: Organizer Creates and Publishes an Event

<table>
  <tr>
    <td width="18%"><strong>Step</strong></td>
    <td width="32%"><strong>Screen</strong></td>
    <td width="50%"><strong>Transition / User Action</strong></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Organizer Dashboard</td>
    <td>Organizer taps <strong>Create Event</strong>.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Organizer Create Event</td>
    <td>Organizer enters event details, poster, rules, and deadlines.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Organizer Event Details / Organizer Dashboard</td>
    <td>After saving, the newly created event appears in the organizer flow.</td>
  </tr>
</table>

<p><strong>Requirement References:</strong> US 02.01.01, US 02.01.02, US 02.01.04, US 02.02.03, US 02.03.01, US 02.04.01</p>

<p align="center">
  <img src="images/organizer_dashboard.png" width="30%">
  <img src="images/organizer_create_event.png" width="30%">
  <img src="images/organizer_event_details.png" width="30%">
</p>

---

### Sequence E: Organizer Manages Entrants and Runs Selection

<table>
  <tr>
    <td width="18%"><strong>Step</strong></td>
    <td width="32%"><strong>Screen</strong></td>
    <td width="50%"><strong>Transition / User Action</strong></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Organizer Event Details</td>
    <td>Organizer opens the selected event and taps <strong>Manage Entrants</strong>.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Entrants Management</td>
    <td>Organizer reviews waitlisted entrants and performs selection or draw actions.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Entrants Management (Updated Groups)</td>
    <td>Participant groups update to show invited, accepted, cancelled, or not selected states.</td>
  </tr>
</table>

<p><strong>Requirement References:</strong> US 02.05.02</p>

<p align="center">
  <img src="images/organizer_event_details.png" width="30%">
  <img src="images/entrants_management.png" width="30%">
  <img src="images/entrants_management_updated_sample.png" width="30%">
  <img src="images/entrants_management_updated_invited.png" width="30%">
</p>

---

## 2.4 Role-Based Flow Overviews

<p>
The following overview diagrams summarize the main implemented flows for entrants, organizers, and administrators. They provide a high-level view of role-based navigation before the more detailed storyboard sequences shown below.
</p>

### Entrant Flow Overview
<p align="center">
  <img width="922" height="768" alt="image" src="https://github.com/user-attachments/assets/047e8ed8-6293-4fe7-8460-10336883cdf5" />
</p>

### Organizer Flow Overview
<p align="center">
  <img width="808" height="748" alt="image" src="https://github.com/user-attachments/assets/d13a2b33-d708-4185-b1dc-b3845364c702" />
</p>

### Administrator Flow Overview
<p align="center">
  <img width="821" height="403" alt="image" src="https://github.com/user-attachments/assets/9b3a77f8-432d-4c2a-b521-5f51bb690b80" />
</p>

---

## 2.5 Coverage Summary

<p>
Together, the mockups and storyboard sequences above cover the main implemented user interface of the completed application. They demonstrate entrant-side browsing and participation, QR-based access, invitation handling, organizer-side event creation and entrant management, and administrator-side moderation support.
</p>

<table>
  <tr>
    <td width="35%"><strong>Functional Area</strong></td>
    <td width="65%"><strong>Covered By</strong></td>
  </tr>
  <tr>
    <td>Role-based access</td>
    <td>Role Entry / Main Entry Screen</td>
  </tr>
  <tr>
    <td>Event browsing and viewing</td>
    <td>Entrant Dashboard, Entrant Event Details</td>
  </tr>
  <tr>
    <td>Waitlist joining and state updates</td>
    <td>Sequence A, Entrant Event Details</td>
  </tr>
  <tr>
    <td>QR-based event access</td>
    <td>Sequence B, Entrant QR Scanner</td>
  </tr>
  <tr>
    <td>Invitation and notification handling</td>
    <td>Entrant Notifications Inbox, Sequence C</td>
  </tr>
  <tr>
    <td>Organizer event creation</td>
    <td>Organizer Create Event, Sequence D</td>
  </tr>
  <tr>
    <td>Entrant selection and management</td>
    <td>Entrants Management, Sequence E</td>
  </tr>
  <tr>
    <td>Administrative moderation</td>
    <td>Admin Browse Events, Admin Browse Profiles, Admin Images, Admin Logs, Admin Settings</td>
  </tr>
</table>