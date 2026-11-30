# Travel Agency CRM

A Django application that brings traveler records, tour departures, enrollments, quotes, and payments into one workflow for travel agency staff.

## The problem

A traveler can join multiple departures, and each enrollment can have its own agreed price, deposit, balance, and cancellation history. Staff need a consistent record of those changes when answering customer questions and reconciling payments.

## Design decisions

- **Separate participation and payment status.** Participation describes whether the traveler is joining the departure. Payment status tracks what has been paid, refunded, or remains due.
- **Preserve payment and status history.** Authorized staff can void a payment while retaining the original entry. Participation changes and price changes have history records for later review.
- **Apply permissions on the server.** Routine tasks and sensitive actions such as financial corrections or bulk exports have distinct permissions.

## Example workflow

In a fictional booking, a traveler pays a deposit and later cancels. Staff record the cancellation, review any applicable charge, and record the refund when it is issued. The booking history and payment records remain available for reconciliation.

**Stack** · Django and Python, with MySQL and Excel export.
