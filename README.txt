: RSVP Web App
👋 Introduction
This project is a small but complete prototype of a wedding RSVP platform—something we
believe can help couples, families, and guests come together effortlessly.
You’ll be building an MVP-style version of this platform, focusing on a clean flow from event
creation (admin) to event RSVP (guest/participant).
The scope is intentionally large so you can expand your imagination, and leverage AI assist as
much as possible.
🛠 Project Scope
1. Admin Flow
● Admin can log in.
● Admin can create a new event with the following fields:
○ Title
○ Date & Time
○ Location
○ Description
○ Optional: +1 allowed?
● Admin can view a list of attendees who RSVPed.
● Add Pagination
● Add Filters & Sorting
● Search Bar (Search by guest name etc )
● Export data in .xlx (Use a worker or a library to generate the .xlsx on the admin side
without freezing the UI)
● Real-time Updates: Use WebSockets or Supabase/Firebase listeners so the Admin
sees new RSVPs pop up in real-time without refreshing.
2. Participant Flow
● Participant lands on the event RSVP page via link (e.g., /event/:eventId)
● Can view:
○ Event title, date/time, description, location
● Can RSVP yes or no, optionally include:
○ Name
○ Email
○ Dietary preferences
○ Will bring a +1 (if allowed)
● Should see a success message or confirmation after submitting.
● Multiple email submissions not allowed
● Capacity Management: Add a "Max Capacity" field to events. If the limit is reached, the
RSVP form should automatically disable and show a "Waitlist" option.
● QR Code Check-in: Generate a unique QR code for each participant upon RSVP.
🧰 Tech Requirements
● Frontend: Next.js + React + TypeScript
● Backend & DB: Supabase (auth + database + functions)
✅ Deliverables
● Functional end-to-end flow from event creation to RSVP through a web link to the
product
○ Optionally a demo video
● Clean, minimal UI. Bonus for mobile responsiveness.
● Code should be structured, readable, and well-commented.
● GitHub repo.

🧪 Optional Bonus
● Add admin authentication using Supabase Auth.
● Add email confirmation for RSVP using Supabase functions.
● Show total RSVP count to the admin dashboard.
● Add support for private/public events (i.e., RSVP link access control).
● Implement analytics: % RSVP’d, % bringing +1s, etc.(show in chart)
Admin Flow
[ Login Page ]
↓
[ Dashboard Page ]
- Create Event Button
- List of Events (past + upcoming)
↓
[ Create Event Form ]
- Title, Date, Time, Location, Description, +1 toggle
↓
[ Event Detail View ]
- Event info
- List of RSVPs (Name, +1?, Dietary, etc.)
Participant Flow
[ Event RSVP Page - /event/:eventId ]
- View event info
- RSVP Form:
- Name
- Email
- RSVP (Yes/No)
- Dietary Preferences
- +1 (if allowed)
↓
[ Confirmation Screen ]
- “Thanks for RSVPing!”