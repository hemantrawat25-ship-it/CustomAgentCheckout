# EventHub Test Scenarios

## TC-001 : Browse and Book an Available Event
**category**: Happy path
**Priority**: P0
**Preconditions**: The user is logged in; at least one future event has available seats.
**Steps**:
1. Open the event browsing page.
2. Search for an event using a valid city or category.
3. Open an event and select 1 ticket.
4. Enter a valid customer name, email, and 10-digit phone number.
5. Submit the booking.
**Expected Results**: The booking is confirmed, the available seats decrease by 1, the total price equals the ticket price, and a unique confirmed booking reference is shown.
**Business Rule**: Event must be future-dated; quantity must be 1-10; status must be confirmed; booking reference must match `[FIRST_LETTER]-[6_RANDOM]`.
**Suggested Layer**: E2E

## TC-002 : Maximum Allowed Ticket Quantity
**category**: Happy path
**Priority**: P1
**Preconditions**: The selected event has at least 10 available seats.
**Steps**:
1. Open the event booking form.
2. Enter valid customer details.
3. Select quantity 10.
4. Submit the booking.
**Expected Results**: The booking is created for 10 tickets; the total price equals the event price multiplied by 10; available seats decrease by 10.
**Business Rule**: Quantity is allowed only in the inclusive range of 1-10.
**Suggested Layer**: E2E

## TC-003 : Static Event Remains Available for Booking
**category**: Happy path
**Priority**: P1
**Preconditions**: At least one static event is seeded and has available seats.
**Steps**:
1. Browse static events.
2. Open a static event.
3. Complete a valid booking.
**Expected Results**: The static event can be booked and the booking is recorded under the logged-in user.
**Business Rule**: Static events are immutable by creators but remain bookable.
**Suggested Layer**: E2E

## TC-100 : Reject Past-Dated Event Creation
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The user is logged in and has access to the event creation form.
**Steps**:
1. Enter all required event details.
2. Set the event date to today or a past date.
3. Submit the event.
**Expected Results**: The event is rejected with a clear future-date validation message and is not stored.
**Business Rule**: `eventDate` must be a future date.
**Suggested Layer**: API

## TC-101 : Enforce Positive or Zero Event Price
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The user is logged in and has access to the event creation form.
**Steps**:
1. Create an event with a valid negative price.
2. Create another event with price zero.
3. Create a third event with a positive price.
**Expected Results**: The negative-price event is rejected; zero and positive-price events are accepted.
**Business Rule**: Event price must be greater than or equal to zero.
**Suggested Layer**: API

## TC-102 : Prevent Booking More Tickets Than Available
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The selected event has 3 available seats.
**Steps**:
1. Open the event booking form.
2. Enter valid customer details.
3. Request 4 tickets.
4. Submit the booking.
**Expected Results**: Booking is rejected and no seats or total price are changed.
**Business Rule**: Quantity must not exceed the event's available seats.
**Suggested Layer**: E2E

## TC-103 : Total Price Calculation
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: An event has a positive per-ticket price and sufficient seats.
**Steps**:
1. Open the event.
2. Select multiple valid quantities.
3. Submit one booking.
**Expected Results**: `totalPrice` is always exactly the event price multiplied by the selected quantity.
**Business Rule**: Booking total price is calculated as price x quantity.
**Suggested Layer**: Unit

## TC-200 : Unauthorized Event Creation
**category**: Security
**Priority**: P0
**Preconditions**: The user is not logged in.
**Steps**:
1. Call the event creation endpoint.
2. Attempt to access the event creation UI directly.
**Expected Results**: The API rejects the request with an authentication error and the UI redirects or prevents access.
**Business Rule**: Only authenticated users can create events.
**Suggested Layer**: API

## TC-201 : Prevent Modification of Another User's Event
**category**: Security
**Priority**: P0
**Preconditions**: Two authenticated users exist; one owns an event.
**Steps**:
1. Log in as the second user.
2. Attempt to update or delete the first user's event through the UI or API.
**Expected Results**: The operation is rejected as forbidden; the event remains unchanged.
**Business Rule**: Users may manage only events they created.
**Suggested Layer**: API

## TC-202 : Prevent Access to Another User's Booking
**category**: Security
**Priority**: P0
**Preconditions**: Two authenticated users exist; one owns a booking.
**Steps**:
1. Log in as the second user.
2. Attempt to view or cancel the first user's booking.
**Expected Results**: The data is not disclosed and the operation is rejected.
**Business Rule**: Users may view only their own bookings.
**Suggested Layer**: API

## TC-203 : Protect Sensitive Input from Injection
**category**: Security
**Priority**: P1
**Preconditions**: The event creation or booking form is accessible.
**Steps**:
1. Enter script tags or SQL-style payloads in text fields.
2. Submit the form.
**Expected Results**: The payload is stored or rendered safely, not executed, and validation does not expose server details.
**Business Rule**: User-entered data must be safely handled and validated.
**Suggested Layer**: E2E

## TC-300 : Reject Missing Required Event Fields
**category**: negative-invalid
**Priority**: P0
**Preconditions**: The event creation form is open.
**Steps**:
1. Leave title, venue, or event date empty.
2. Submit the event.
**Expected Results**: Submission fails and field-level validation identifies every missing required field.
**Business Rule**: Event title, venue, and event date are required.
**Suggested Layer**: Component

## TC-301 : Reject Invalid Booking Customer Details
**category**: negative-invalid
**Priority**: P0
**Preconditions**: An available event is open.
**Steps**:
1. Enter a one-character customer name.
2. Enter an invalid email.
3. Enter fewer than 10 phone digits.
4. Submit the booking.
**Expected Results**: Booking is not created and validation identifies each invalid field.
**Business Rule**: Customer name has at least 2 characters; email must be valid; phone must have at least 10 digits.
**Suggested Layer**: E2E

## TC-302 : Reject Invalid Quantity
**category**: negative-invalid
**Priority**: P0
**Preconditions**: The booking form is open.
**Steps**:
1. Enter quantity 0.
2. Enter quantity 11.
3. Enter a non-integer quantity.
4. Submit after each entry.
**Expected Results**: Every invalid quantity is rejected and no booking is created.
**Business Rule**: Quantity must be an integer from 1 through 10.
**Suggested Layer**: API

## TC-303 : Reject Duplicate or Invalid Event Category or City
**category**: negative-invalid
**Priority**: P2
**Preconditions**: The event creation form is open.
**Steps**:
1. Submit an unsupported category.
2. Submit an unsupported city.
**Expected Results**: Both values are rejected with clear validation messages.
**Business Rule**: Categories are Conference, Concert, Sports, Workshop, or Festival; cities are the supported domain cities.
**Suggested Layer**: API

## TC-400 : Minimum Ticket Quantity
**category**: edge cases
**Priority**: P1
**Preconditions**: The selected event has at least 1 available seat.
**Steps**:
1. Enter quantity 1.
2. Submit the booking.
**Expected Results**: One ticket is booked and the available-seat count decreases to the correct value.
**Business Rule**: Quantity minimum is 1.
**Suggested Layer**: Unit

## TC-401 : Last Available Seat
**category**: edge cases
**Priority**: P0
**Preconditions**: The selected event has exactly 1 available seat.
**Steps**:
1. Enter quantity 1 and valid customer details.
2. Submit the booking.
**Expected Results**: Booking succeeds and the event has 0 available seats.
**Business Rule**: A booking is allowed until all available seats are consumed.
**Suggested Layer**: E2E

## TC-402 : Sold-Out Event
**category**: edge cases
**Priority**: P0
**Preconditions**: The selected event has 0 available seats.
**Steps**:
1. Open the sold-out event.
2. Attempt to submit a booking.
**Expected Results**: Booking controls are disabled or the booking is rejected and an appropriate sold-out message is displayed.
**Business Rule**: No booking may consume seats beyond availability.
**Suggested Layer**: E2E

## TC-403 : Concurrent Seat Purchase
**category**: edge cases
**Priority**: P0
**Preconditions**: A selected event has 1 remaining seat; two authenticated sessions are active.
**Steps**:
1. Submit a valid 1-ticket booking from both sessions at nearly the same time.
**Expected Results**: Only one booking succeeds; the other is rejected; available seats remain 0 and seat counts remain consistent.
**Business Rule**: Available seats must be updated safely under concurrent booking.
**Suggested Layer**: API

## TC-404 : Free Event Booking
**category**: edge cases
**Priority**: P2
**Preconditions**: An event has a price of zero and available seats.
**Steps**:
1. Enter valid booking details.
2. Submit the booking.
**Expected Results**: Booking succeeds with a total price of zero.
**Business Rule**: A price of zero is valid.
**Suggested Layer**: E2E

## TC-500 : Show Initial Loading and Empty States
**category**: UI state
**Priority**: P2
**Preconditions**: The application is reachable.
**Steps**:
1. Open event browsing with a pending network response.
2. Repeat with a filter that returns no events.
**Expected Results**: A loading indicator is shown while events are loading; an appropriate no-results message appears after an empty result set.
**Business Rule**: UI should provide clear loading and empty-result feedback.
**Suggested Layer**: Component

## TC-501 : Disable Submission While Booking
**category**: UI state
**Priority**: P1
**Preconditions**: Valid booking details are entered and the booking request is pending.
**Steps**:
1. Submit the booking.
2. Observe the submit control and attempt repeated submissions.
**Expected Results**: The submit control is disabled or protected from duplicate submission while pending; exactly one booking is created after success.
**Business Rule**: A user should not create duplicate bookings through repeated clicks.
**Suggested Layer**: Component

## TC-502 : Refresh Booking Availability After Confirmation
**category**: UI state
**Priority**: P1
**Preconditions**: A booking is submitted successfully.
**Steps**:
1. Review the confirmation state.
2. Navigate back to the event and My Bookings.
**Expected Results**: Confirmation is visible, the event seat count is updated, and My Bookings lists the new confirmed booking.
**Business Rule**: Booking data, available seats, and My Bookings must remain consistent.
**Suggested Layer**: E2E

## TC-004 : Create a Valid Event
**category**: Happy path
**Priority**: P0
**Preconditions**: The user is authenticated and is on the event creation form.
**Steps**:
1. Enter a title, description, supported category, venue, supported city, future date and time, zero or positive price, and at least one seat.
2. Submit the event.
3. Browse or open the newly created event.
**Expected Results**: The event is created successfully, appears in event listings, and retains the entered details with a unique event ID.
**Business Rule**: Required event fields must be valid; eventDate must be future; price must be at least zero; totalSeats must be at least one.
**Suggested Layer**: E2E

## TC-005 : Create a Zero-Price Event
**category**: Happy path
**Priority**: P1
**Preconditions**: The user is authenticated and the event creation form is open.
**Steps**:
1. Complete all required event fields.
2. Set price to zero.
3. Submit the event.
**Expected Results**: The event is created successfully and is available for booking with a total price of zero.
**Business Rule**: Event price is allowed to equal zero.
**Suggested Layer**: E2E

## TC-104 : Enforce Future Event Date
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The user is authenticated and has valid values for the other event fields.
**Steps**:
1. Set eventDate to exactly the current time.
2. Submit the event.
3. Repeat with a date in the past.
**Expected Results**: Both submissions are rejected with future-date validation; no event is stored.
**Business Rule**: eventDate must be strictly in the future.
**Suggested Layer**: API

## TC-105 : Enforce Minimum Seat Count
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The user is authenticated and has valid values for the other event fields.
**Steps**:
1. Set totalSeats to zero.
2. Submit the event.
3. Set totalSeats to one and submit valid event details.
**Expected Results**: Zero seats are rejected; one seat is accepted and availableSeats starts at one.
**Business Rule**: totalSeats and availableSeats must be at least one at creation.
**Suggested Layer**: API

## TC-106 : Initialize Available Seats
**category**: Bussinees rules
**Priority**: P0
**Preconditions**: The user is authenticated and has entered a valid event with a positive seat count.
**Steps**:
1. Set totalSeats to 25.
2. Submit the event.
3. Read the created event.
**Expected Results**: The event stores totalSeats as 25 and availableSeats as 25 before any booking.
**Business Rule**: A newly created event has no consumed seats.
**Suggested Layer**: API

## TC-204 : Unauthenticated Event Creation
**category**: Security
**Priority**: P0
**Preconditions**: The user is logged out.
**Steps**:
1. Directly call the event creation API.
2. Directly open the event creation route.
**Expected Results**: The API returns an authentication error and the UI denies access or redirects to login.
**Business Rule**: Only authenticated users may create events.
**Suggested Layer**: API

## TC-205 : Prevent Forged Event Ownership
**category**: Security
**Priority**: P0
**Preconditions**: An authenticated user is on the event creation form.
**Steps**:
1. Tamper with request parameters to set userId to another user's ID.
2. Submit the event.
**Expected Results**: The request is rejected or ownership is assigned from the authenticated session; no event is assigned to the forged owner.
**Business Rule**: A created event belongs to the authenticated user, not a client-supplied owner.
**Suggested Layer**: API

## TC-206 : Sanitize Event Text Fields
**category**: Security
**Priority**: P1
**Preconditions**: The user is authenticated and the event creation form is open.
**Steps**:
1. Enter HTML, script markup, or SQL-style text in title and description.
2. Submit the event.
3. View the event in the UI and query it through the API.
**Expected Results**: No script executes, the UI renders text safely, and database or server details are not disclosed.
**Business Rule**: User-created event content must be safely validated and rendered.
**Suggested Layer**: E2E

## TC-304 : Reject Missing Event Arguments
**category**: negative-invalid
**Priority**: P0
**Preconditions**: The event creation form is open.
**Steps**:
1. Leave title, venue, city, category, eventDate, and totalSeats unset.
2. Submit the form.
**Expected Results**: Submission fails and each missing required field has clear field-level validation.
**Business Rule**: Event title, venue, city, category, eventDate, and totalSeats are required arguments.
**Suggested Layer**: Component

## TC-305 : Reject Invalid Event Argument Types
**category**: negative-invalid
**Priority**: P0
**Preconditions**: The event creation API is available.
**Steps**:
1. Send a string for price.
2. Send a decimal or string for totalSeats.
3. Send a malformed eventDate.
**Expected Results**: Each malformed argument is rejected with validation errors and no event is created.
**Business Rule**: Price, seat count, and date must use their required data types and formats.
**Suggested Layer**: API

## TC-306 : Reject Unsupported Category and City
**category**: negative-invalid
**Priority**: P1
**Preconditions**: The event creation form or API accepts category and city arguments.
**Steps**:
1. Submit an unlisted category.
2. Submit an unlisted city.
**Expected Results**: Both values are rejected; the record is not created.
**Business Rule**: Category must be Conference, Concert, Sports, Workshop, or Festival; city must be Bangalore, Mumbai, Hyderabad, Delhi, or Chennai.
**Suggested Layer**: API

## TC-405 : Minimum Boundary for Event Seats
**category**: edge cases
**Priority**: P1
**Preconditions**: The user is authenticated and all other event arguments are valid.
**Steps**:
1. Create an event with totalSeats equal to one.
2. Verify initial availableSeats.
**Expected Results**: The event is created with one total seat and one available seat.
**Business Rule**: One is the valid minimum seat count.
**Suggested Layer**: Unit

## TC-406 : Large Seat Count
**category**: edge cases
**Priority**: P2
**Preconditions**: The user is authenticated and all other event arguments are valid.
**Steps**:
1. Create an event with a large positive integer for totalSeats.
2. Verify the stored values.
**Expected Results**: The event accepts the supported integer value; totalSeats and availableSeats are consistent and no overflow occurs.
**Business Rule**: Seat counts must remain non-negative integers within the platform's supported integer range.
**Suggested Layer**: API

## TC-407 : Maximum-Length Event Text
**category**: edge cases
**Priority**: P2
**Preconditions**: The application defines text-length limits for event title and description.
**Steps**:
1. Submit event text at the exact documented maximum length.
2. Submit text beyond the maximum length.
**Expected Results**: The maximum-length text is accepted; over-limit text is rejected or truncated according to the documented contract.
**Business Rule**: Event text must satisfy the platform's field-length limits.
**Suggested Layer**: API

## TC-408 : Duplicate Event Submission
**category**: edge cases
**Priority**: P1
**Preconditions**: Valid event arguments are entered and the create request is submitted twice concurrently.
**Steps**:
1. Submit the same event arguments from one session.
2. Repeat the submission immediately or concurrently.
**Expected Results**: The system prevents accidental duplicate creation or clearly identifies whether an existing event is reused; duplicate records are not silently created.
**Business Rule**: Event creation must remain consistent under repeated submissions.
**Suggested Layer**: API

## TC-503 : Event Form Validation State
**category**: UI state
**Priority**: P1
**Preconditions**: The event creation form is open.
**Steps**:
1. Submit the form with missing values.
2. Correct each value.
3. Observe validation messages after field changes.
**Expected Results**: Inline errors appear on invalid fields, clear after correction, and submission remains unavailable until required arguments are valid.
**Business Rule**: Required event arguments must have visible and responsive validation.
**Suggested Layer**: Component

## TC-504 : Event Submission Loading State
**category**: UI state
**Priority**: P1
**Preconditions**: All event arguments are valid and the create request is in progress.
**Steps**:
1. Submit the event.
2. Observe the submit control and attempt repeated clicks.
**Expected Results**: Loading feedback is shown, the submit control is disabled, and only one event is created.
**Business Rule**: The UI must prevent duplicate event creation while a request is pending.
**Suggested Layer**: Component

## TC-505 : Newly Created Event Confirmation
**category**: UI state
**Priority**: P1
**Preconditions**: A valid event has been submitted successfully.
**Steps**:
1. Observe the confirmation state.
2. Navigate to the event browse list.
3. Open the created event.
**Expected Results**: A clear success confirmation is shown and the new event is visible with the submitted details and correct seat availability.
**Business Rule**: Event creation must produce consistent confirmation and browse state.
**Suggested Layer**: E2E
