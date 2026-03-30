# Product Backlog

**Quick Jump By Clicking**
- [Entrant's User Story](#entrants-user-story)
- [Organizer's User Story](#organizers-user-story)
- [Administrator's User Story](#administrators-user-story)

## Introduction

This product backlog describes the current set of user stories for the Lottery Event Application.
It is aligned with the published "Project Problem Description" dated `2025-08-26`.

Risk level represents the relative implementation effort and importance of the feature to the core functionality of the application.

Story points reflect the technical and implementation risks associated with each feature, including uncertainty, system integration complexity, and potential development challenges. Assessed on a scale from 1 to 10.

Release reflects the intended checkpoint from the existing project planning records. Newly added stories that were missing from the older backlog are marked `Final`.

## Entrant's User Story

| ID | User Story | Story Points | Risk Level | Release |
|----|------------|--------------|------------|---------|
| US 01.01.01 | As an entrant, I want to join the waiting list for a specific event | 10 | High | Completed [#2](https://github.com/CMPUT301W26matrix/lottery/issues/2) |
| US 01.01.02 | As an entrant, I want to leave the waiting list for a specific event | 9 | High | Completed [#3](https://github.com/CMPUT301W26matrix/lottery/issues/3) |
| US 01.01.03 | As an entrant, I want to be able to see a list of events that I can join the waiting list for | 7 | Medium | Completed [#4](https://github.com/CMPUT301W26matrix/lottery/issues/4) |
| US 01.01.04 | As an entrant, I want to filter events based on my availability and event capacity | 5 | Medium | Completed [#54](https://github.com/CMPUT301W26matrix/lottery/issues/54) |
| US 01.01.05 | As an entrant, I want to search for events by keyword to find events based on my interests | 7 | Medium | Completed [#88](https://github.com/CMPUT301W26matrix/Lottery/issues/88) |
| US 01.01.06 | As an entrant, I want to use keyword search with filtering to narrow my event search | 5 | Medium | Completed [#90](https://github.com/CMPUT301W26matrix/Lottery/issues/90) |
| US 01.02.01 | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app | 8 | High | Completed [#55](https://github.com/CMPUT301W26matrix/lottery/issues/55) |
| US 01.02.02 | As an entrant I want to update information such as name, email and contact information on my profile | 7 | Medium | Completed [#56](https://github.com/CMPUT301W26matrix/lottery/issues/56) |
| US 01.02.03 | As an entrant, I want to have a history of events I have registered for, whether I was selected or not | 5 | Medium | Completed [#57](https://github.com/CMPUT301W26matrix/lottery/issues/57) |
| US 01.02.04 | As an entrant, I want to delete my profile if I no longer wish to use the app | 8 | Medium | Completed [#58](https://github.com/CMPUT301W26matrix/lottery/issues/58) |
| US 01.04.01 | As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery) | 7 | Medium | Completed [#30](https://github.com/CMPUT301W26matrix/lottery/issues/30) |
| US 01.04.02 | As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery) | 7 | Medium | Completed [#31](https://github.com/CMPUT301W26matrix/lottery/issues/31) |
| US 01.04.03 | As an entrant I want to opt out of receiving notifications from organizers and admins | 4 | Medium | Completed [#59](https://github.com/CMPUT301W26matrix/lottery/issues/59) |
| US 01.05.01 | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up | 8 | High | Completed [#60](https://github.com/CMPUT301W26matrix/lottery/issues/60) |
| US 01.05.02 | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event | 6 | High | Completed [#35](https://github.com/CMPUT301W26matrix/lottery/issues/35) |
| US 01.05.03 | As an entrant I want to be able to decline an invitation when chosen to participate in an event | 6 | High | Completed [#36](https://github.com/CMPUT301W26matrix/lottery/issues/36) |
| US 01.05.04 | As an entrant, I want to know how many total entrants are on the waiting list for an event | 5 | Low | Completed [#61](https://github.com/CMPUT301W26matrix/lottery/issues/61) |
| US 01.05.05 | As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process | 7 | Medium | Completed [#62](https://github.com/CMPUT301W26matrix/lottery/issues/62) |
| US 01.05.06 | As an entrant, I want to receive a notification that I’ve been invited to join the waiting list for a private event | 7 | Medium | Completed [#92](https://github.com/CMPUT301W26matrix/Lottery/issues/92) |
| US 01.05.07 | As an entrant, I want to accept or decline an invitation to join the waiting list for a private event | 6 | High | Completed [#93](https://github.com/CMPUT301W26matrix/Lottery/issues/93) |
| US 01.06.01 | As an entrant I want to view event details within the app by scanning the promotional QR code | 9 | High | Completed [#37](https://github.com/CMPUT301W26matrix/lottery/issues/37) |
| US 01.06.02 | As an entrant I want to be able to be sign up for an event by from the event details | 6 | High | Completed [#38](https://github.com/CMPUT301W26matrix/lottery/issues/38) |
| US 01.07.01 | As an entrant, I want to be identified by my device, so that I don't have to use a username and password | 9 | Medium | Completed [#41](https://github.com/CMPUT301W26matrix/lottery/issues/41) |
| US 01.08.01 | As an entrant, I want to post a comment on an event | 8 | Low | Completed [#94](https://github.com/CMPUT301W26matrix/Lottery/issues/94) |
| US 01.08.02 | As an entrant, I want to view comments on an event | 8 | Low | Completed [#95](https://github.com/CMPUT301W26matrix/Lottery/issues/95) |
| US 01.09.01 | As an entrant, I want to receive a notification if I have been invited to be a co-organizer for an event | 8 | High | Completed [#96](https://github.com/CMPUT301W26matrix/Lottery/issues/96) |

## Organizer's User Story

| ID | User Story | Story Points | Risk Level | Release |
|----|------------|--------------|------------|---------|
| US 02.01.01 | As an organizer I want to create a new public event and generate a unique promotional QR code that links to the event description and event poster in the app | 10 | High | Completed [#15](https://github.com/CMPUT301W26matrix/lottery/issues/15) |
| US 02.01.02 | As an organizer, I want to create a private event that is not visible on the event listing and does not generate a promotional QR code | 7 | High | Completed [#97](https://github.com/CMPUT301W26matrix/Lottery/issues/97) |
| US 02.01.03 | As an organizer, I want to invite specific entrants to a private event’s waiting list by searching via name, phone number and/or email | 7 | High | Completed [#98](https://github.com/CMPUT301W26matrix/Lottery/issues/98) |
| US 02.01.04 | As an organizer, I want to set a registration period | 7 | Medium | Completed [#16](https://github.com/CMPUT301W26matrix/lottery/issues/16) |
| US 02.02.01 | As an organizer I want to view the list of entrants who joined my event waiting list | 5 | Medium | Completed [#17](https://github.com/CMPUT301W26matrix/lottery/issues/17) |
| US 02.02.02 | As an organizer I want to see on a map where entrants joined my event waiting list from | 9 | High | Completed [#18](https://github.com/CMPUT301W26matrix/lottery/issues/18) |
| US 02.02.03 | As an organizer I want to enable or disable the geolocation requirement for my event | 6 | Medium | Completed [#19](https://github.com/CMPUT301W26matrix/lottery/issues/19) |
| US 02.03.01 | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list | 7 | Medium | Completed [#20](https://github.com/CMPUT301W26matrix/lottery/issues/20) |
| US 02.04.01 | As an organizer I want to upload an event poster to the event details page to provide visual information to entrants | 7 | Medium | Completed [#21](https://github.com/CMPUT301W26matrix/lottery/issues/21) |
| US 02.04.02 | As an organizer I want to update an event poster to provide visual information to entrants | 6 | Medium | Completed [#22](https://github.com/CMPUT301W26matrix/lottery/issues/22) |
| US 02.05.01 | As an organizer I want to send a notification to chosen entrants to sign up for events | 8 | High | Completed [#6](https://github.com/CMPUT301W26matrix/lottery/issues/6) |
| US 02.05.02 | As an organizer I want to set the system to sample a specified number of attendees to register for the event | 7 | High | Completed [#23](https://github.com/CMPUT301W26matrix/lottery/issues/23) |
| US 02.05.03 | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation | 8 | High | Completed [#6](https://github.com/CMPUT301W26matrix/lottery/issues/6) |
| US 02.06.01 | As an organizer I want to view a list of all chosen entrants who are invited to apply | 3 | Medium | Completed [#24](https://github.com/CMPUT301W26matrix/lottery/issues/24) |
| US 02.06.02 | As an organizer I want to see a list of all the cancelled entrants | 3 | Low | Completed [#25](https://github.com/CMPUT301W26matrix/lottery/issues/25) |
| US 02.06.03 | As an organizer I want to see a final list of entrants who enrolled for the event | 5 | High | Completed [#26](https://github.com/CMPUT301W26matrix/Lottery/issues/26) |
| US 02.06.04 | As an organizer I want to cancel entrants that did not sign up for the event | 8 | Medium | Completed [#47](https://github.com/CMPUT301W26matrix/Lottery/issues/47) |
| US 02.06.05 | As an organizer I want to export a final list of entrants who enrolled for the event in CSV format | 8 | High | Completed [#27](https://github.com/CMPUT301W26matrix/lottery/issues/27) |
| US 02.07.01 | As an organizer I want to send notifications to all entrants on the waiting list | 7 | Medium | Completed [#48](https://github.com/CMPUT301W26matrix/Lottery/issues/48) |
| US 02.07.02 | As an organizer I want to send notifications to all selected entrants | 7 | Medium | Completed [#49](https://github.com/CMPUT301W26matrix/Lottery/issues/49) |
| US 02.07.03 | As an organizer I want to send a notification to all cancelled entrants | 7 | Medium | Completed [#50](https://github.com/CMPUT301W26matrix/Lottery/issues/50) |
| US 02.08.01 | As an organizer, I want to view and delete entrant comments on my event | TBD | TBD | Completed [#99](https://github.com/CMPUT301W26matrix/Lottery/issues/99) |
| US 02.08.02 | As an organizer, I want to comment on my events | TBD | TBD | Completed [#100](https://github.com/CMPUT301W26matrix/Lottery/issues/100) |
| US 02.09.01 | As an organizer, I want to assign an entrant as a co-organizer for my event, which prevents them from joining the entrant pool for that event | TBD | TBD | Completed [#101](https://github.com/CMPUT301W26matrix/Lottery/issues/101) |

## Administrator's User Story

| ID | User Story | Story Points | Risk Level | Release |
|----|------------|--------------|------------|---------|
| US 03.01.01 | As an administrator, I want to be able to remove events | 9 | High | Completed [#7](https://github.com/CMPUT301W26matrix/lottery/issues/7) |
| US 03.02.01 | As an administrator, I want to be able to remove profiles | 9 | High | Completed [#8](https://github.com/CMPUT301W26matrix/lottery/issues/8) |
| US 03.03.01 | As an administrator, I want to be able to remove images | 9 | High | Completed [#9](https://github.com/CMPUT301W26matrix/lottery/issues/9) |
| US 03.04.01 | As an administrator, I want to be able to browse events | 7 | High | Completed [#10](https://github.com/CMPUT301W26matrix/lottery/issues/10) |
| US 03.05.01 | As an administrator, I want to be able to browse profiles | 7 | High | Completed [#11](https://github.com/CMPUT301W26matrix/lottery/issues/11) |
| US 03.06.01 | As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary | 7 | High | Completed [#12](https://github.com/CMPUT301W26matrix/lottery/issues/12) |
| US 03.07.01 | As an administrator I want to remove organizers that violate app policy | 9 | High | Completed [#13](https://github.com/CMPUT301W26matrix/lottery/issues/13) |
| US 03.08.01 | As an administrator, I want to review logs of all notifications sent to entrants by organizers | 7 | Medium | Completed [#14](https://github.com/CMPUT301W26matrix/Lottery/issues/14) |
| US 03.09.01 | As an administrator, I should also be able to be an organizer and/or an entrant with my admin profile | 7 | Medium | Final [#102](https://github.com/CMPUT301W26matrix/Lottery/issues/102) |
| US 03.10.01 | As an administrator, I want to remove event comments that violate app policy |6 | Medium | Completed [#103](https://github.com/CMPUT301W26matrix/Lottery/issues/103) |

