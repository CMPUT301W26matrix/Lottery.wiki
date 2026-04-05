# CRC Cards

---

## CRC 1: User

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>User (Entity)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Store profile, contact, and preference data.<br>
      2. Maintain role information for entrant, organizer, and admin.<br>
      3. Represent user identity throughout event participation flows.
    </td>
    <td>
      1. Event<br>
      2. EntrantEvent<br>
      3. NotificationItem
    </td>
  </tr>
</table>

---

## CRC 2: Event

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>Event (Entity)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Store event details such as title, capacity, and deadlines.<br>
      2. Define event rules, registration conditions, and QR-related data.<br>
      3. Act as the central object for creation, browsing, and selection.
    </td>
    <td>
      1. User<br>
      2. EntrantEvent<br>
      3. OrganizerCreateEventActivity
    </td>
  </tr>
</table>

---

## CRC 3: EntrantEvent

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>EntrantEvent (Entity / Relationship)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Represent the relationship between an entrant and an event.<br>
      2. Track statuses such as waitlisted, invited, accepted, and cancelled.<br>
      3. Store participation data such as timestamps and optional location.
    </td>
    <td>
      1. User<br>
      2. Event<br>
      3. InvitationFlowUtil
    </td>
  </tr>
</table>

---

## CRC 4: NotificationItem

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>NotificationItem (Entity)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Represent a message or alert sent to a user.<br>
      2. Store read status, timestamps, and related event information.<br>
      3. Support communication between the system and participants.
    </td>
    <td>
      1. User<br>
      2. Event<br>
      3. InvitationFlowUtil
    </td>
  </tr>
</table>

---

## CRC 5: InvitationFlowUtil

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>InvitationFlowUtil (Control)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Control valid status transitions in the invitation workflow.<br>
      2. Keep entrant participation states consistent across the system.<br>
      3. Separate lottery state logic from interface-level code.
    </td>
    <td>
      1. EntrantEvent<br>
      2. Event<br>
      3. WaitlistPromotionUtil
    </td>
  </tr>
</table>

---

## CRC 6: WaitlistPromotionUtil

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>WaitlistPromotionUtil (Control)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Promote the next eligible entrant when a spot becomes available.<br>
      2. Preserve capacity limits and waitlist consistency during updates.<br>
      3. Trigger follow-up actions after a successful promotion.
    </td>
    <td>
      1. EntrantEvent<br>
      2. Event<br>
      3. NotificationItem
    </td>
  </tr>
</table>

---

## CRC 7: OrganizerCreateEventActivity

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>OrganizerCreateEventActivity (Boundary)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Provide the organizer interface for creating and editing events.<br>
      2. Collect event details and submit them to the system.<br>
      3. Support setup features such as poster and QR-related data.
    </td>
    <td>
      1. User<br>
      2. Event<br>
      3. OrganizerEventDetailsActivity
    </td>
  </tr>
</table>

---

## CRC 8: EntrantQrScanActivity

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>EntrantQrScanActivity (Boundary)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Let entrants scan and decode event QR codes.<br>
      2. Identify the event linked to the scanned code.<br>
      3. Route the user into the correct event participation flow.
    </td>
    <td>
      1. Event<br>
      2. EntrantEventDetailsActivity<br>
      3. User
    </td>
  </tr>
</table>

---

## CRC 9: EntrantEventDetailsActivity

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>EntrantEventDetailsActivity (Boundary)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Display detailed event information to entrants.<br>
      2. Let entrants join, leave, accept, or decline when allowed.<br>
      3. Update visible actions based on current participation status.
    </td>
    <td>
      1. User<br>
      2. Event<br>
      3. EntrantEvent
    </td>
  </tr>
</table>

---

## CRC 10: EntrantsListActivity

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>EntrantsListActivity (Boundary / Control)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Show organizer-side entrant groups such as waitlisted and invited.<br>
      2. Support selection, notification, and participant management actions.<br>
      3. Present the operational side of the lottery workflow.
    </td>
    <td>
      1. Event<br>
      2. EntrantEvent<br>
      3. WaitlistPromotionUtil
    </td>
  </tr>
</table>

---

## CRC 11: AdminBrowseProfilesActivity

<table>
  <tr>
    <td width="58%">&nbsp;</td>
    <td width="42%"><strong>AdminBrowseProfilesActivity (Boundary / Control)</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      1. Allow administrators to browse and review user profiles.<br>
      2. Support moderation-related actions for system oversight.<br>
      3. Provide administrative access across the user management flow.
    </td>
    <td>
      1. User<br>
      2. AdminProfileActivity<br>
      3. AdminBrowseEventsActivity
    </td>
  </tr>
</table>

---

## MVC Mapping

<p>
Although the CRC cards above are organized mainly using an Entity–Control–Boundary perspective, the project can also be understood using an MVC-style structure. In this system, the <strong>Model</strong> layer stores the core application data and state, the <strong>View</strong> layer is mainly represented by Android XML layouts and UI components, and the <strong>Controller</strong> layer is implemented by activities and control classes that handle user input, coordinate workflow logic, and update the model when needed.
</p>

<table>
  <tr>
    <td width="20%"><strong>MVC Part</strong></td>
    <td width="80%"><strong>Project Classes / Elements</strong></td>
  </tr>
  <tr>
    <td><strong>Model</strong></td>
    <td>
      User, Event, EntrantEvent, NotificationItem
    </td>
  </tr>
  <tr>
    <td><strong>View</strong></td>
    <td>
      activity_main.xml, activity_entrant_event_details.xml, activity_organizer_create_event.xml,
      activity_admin_browse_profiles.xml, RecyclerView item layouts, dialog layouts, and bottom navigation layouts
    </td>
  </tr>
  <tr>
    <td><strong>Controller</strong></td>
    <td>
      OrganizerCreateEventActivity, EntrantQrScanActivity, EntrantEventDetailsActivity,
      EntrantsListActivity, AdminBrowseProfilesActivity, InvitationFlowUtil, WaitlistPromotionUtil
    </td>
  </tr>
</table>

<p>
In practice, some Android activities combine both controller and boundary responsibilities, since they not only respond to user actions but also coordinate communication between the interface and the underlying model objects. Therefore, the project does not follow a strict textbook MVC pattern, but it still demonstrates a clear separation between application data, interface elements, and workflow logic.
</p>
