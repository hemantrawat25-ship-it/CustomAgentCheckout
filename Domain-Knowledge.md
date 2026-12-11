---
name: eventhub-domain
description: Eventhub domain knowledge- bussinees rules, api endpoints, data flows, user journey, locators, anderror scenarios, use this when writing codes, test cases writing, test plan and test strategy and answer the question how eventhub domain working

user-invocable: false;
---

# Eventhub-domain knowledge

## Overview
event hub is a full stack event ticket booking where anyone create the event ,booking the tickets manage there events and see the self created bookings and browse it.

## Architecture Diagram

Frontend-
Login-username,password,login button
Home page-
Home-Browse events, My bookings
Events-
search events by category city, add new event,book event
My Bookings-
Browse events, clear events, my bookings

API DOCS-
all api
Admin-
Manage events, Manage bookings

## Data Models-
### User
| Field | Type | Notes |
|---|---|---|
| id | Int (PK) | Auto-increment |
| email | String | Unique |
| password | String | bcrypt hashed |
| events | Event[] | User's created events |
| bookings | Booking[] | User's bookings |

### Event
| Field | Type | Notes |
|---|---|---|
| id | Int (PK) | Auto-increment |
| title | String | Required |
| description | Text | Optional |
| category | String | Conference/Concert/Sports/Workshop/Festival |
| venue | String | Required |
| city | String | Bangalore/Mumbai/Hyderabad/Delhi/Chennai |
| eventDate | DateTime | Must be future date |
| price | Decimal | Per ticket, >= 0 |
| totalSeats | Int | >= 1 |
| availableSeats | Int | Dynamic for user events |
| isStatic | Boolean | true = seeded event, immutable |
| userId | Int? | null for static events |

### Booking
| Field | Type | Notes |
|---|---|---|
| id | Int (PK) | Auto-increment |
| eventId | Int (FK) | Cascade delete with Event |
| userId | Int (FK) | Cascade delete with User |
| customerName | String | Min 2 chars |
| customerEmail | String | Valid email format |
| customerPhone | String | Min 10 digits |
| quantity | Int | 1-10 tickets |
| totalPrice | Decimal | price x quantity |
| status | String | Always "confirmed" |
| bookingRef | String | Unique, format: `[FIRST_LETTER]-[6_RANDOM]` |

