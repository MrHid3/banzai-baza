# Banzai Baza

###### Up and running on [baza.banzaijiujitsu.pl](https://baza.banzaijiujitsu.pl)

A membership and payment management system built for Banzai Jiu-Jitsu, a sports club that runs classes across several locations.

Baza brings the club's day-to-day admin into one application: who trains where, who has paid, how much was collected, and who needs a reminder. Coaches record payments from a phone or a laptop, while administrators manage staff access and see the finances for the whole club.

The interface is in Polish, as it was made for the club's staff.

## Features

### Payment tracking

The main screen is a three-month grid of members, covering the previous, current and next month.

- Record a cash or card payment directly in the grid, with an optional comment
- See running totals for each month, split by payment method, which update as filters change
- Filter by name, contact details, comment, location or category
- Track one-off entry fees alongside monthly fees
- Months before a member joined are marked as not applicable, so they don't look like missed payments
- Changes to existing payments older than three months are rejected, which protects closed periods
- Every payment stores who recorded it and when, and the full history is available on a separate screen

### Financial breakdown

A yearly summary of the money collected, with one collapsible section per month.

- Headline figures for the year: total collected, entry fees, number of transactions and number of periods
- Monthly fees and entry fees reported separately, as tables of location against payment method
- Row and column totals, with the number of payments behind each amount
- Entry fees grouped into billing periods that run from the 12th to the 11th, matching how the club counts them

### SMS communication

- **Automatic reminders:** on six fixed days in the second half of each month, members with no payment for the previous month are sent a reminder. Members who joined during the current month are left out.
- **Bulk messaging:** staff build a recipient list using location, free-text search and categories, with a choice of AND or OR matching for categories.
- **Scheduled sending:** a message can go out immediately or at a chosen date and time.
- **Deduplicated recipients:** each phone number receives one copy, so a family sharing a number doesn't get the same text several times.

### Member and location management

- Member profiles with contact details, location, individual monthly fee, comments and any number of categories
- Deactivating a member hides them without losing their payment history, and they can be restored later
- Monthly price multipliers for each location, which adjust the expected fee shown in the payment grid without changing a member's base price
- A location can't be deleted while members are still assigned to it

### Access control

- **Roles:** administrators see the whole club, while coaches see the members and payments of their assigned locations
- **Invitation-only accounts:** an administrator invites a user by email, and the user sets their own password through a link
- **Single-use links:** invitation and password reset links expire after a set time and can't be reused
- **Sessions:** short-lived JWT access tokens are renewed from a longer-lived refresh token, both held in `HttpOnly`, `SameSite=Strict` cookies
- **Passwords:** hashed with BCrypt

## Architecture

```mermaid
flowchart LR
    Browser --> Nginx
    Nginx -- "/api" --> Backend["Spring Boot API"]
    Nginx -- "/" --> Frontend["SvelteKit (SSR)"]
    Frontend --> Backend
    Backend --> Postgres[("PostgreSQL")]
    Backend --> Twilio["Twilio (SMS)"]
    Backend --> Resend["Resend (email)"]
```

## Technology

| Area | Stack |
| --- | --- |
| Backend | Java 17, Spring Boot 4, Spring Security, Spring Data JPA |
| Frontend | SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS 4 |
| Database | PostgreSQL 16, with Flyway migrations |
| Integrations | Twilio for SMS, Resend and Thymeleaf templates for email |
| Infrastructure | Docker Compose, Nginx as a reverse proxy |

## Implementation highlights

- **Session renewal on the server:** a SvelteKit server hook checks the access token on each request and renews it when it has expired, so tokens stay out of client-side JavaScript and users aren't interrupted.
- **Location-based data scoping:** member, payment, location and multiplier listings are all filtered by the locations assigned to the signed-in user.
- **Versioned schema:** the database is managed through Flyway migrations, and roles, privileges and the first administrator account are created at startup only if they don't already exist.
- **Background jobs:** Spring's scheduler sends the payment reminders and one-off scheduled messages, and clears out expired verification tokens every night.
- **Single-command deployment:** Docker Compose runs the database, API, frontend and proxy together, and the API waits for a database health check before starting.
- **Responsive interface:** the payment grid has a dedicated mobile layout, so coaches can use it on a phone during class.