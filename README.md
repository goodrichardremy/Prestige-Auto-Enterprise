# Prestige Enterprise

Serve this folder with VS Code Live Server or run `python3 -m http.server 8000`
from the folder and open http://localhost:8000. Use the same origin in the
same browser for the homepage and admin.html. No packages are needed.

## Test a reservation

Use a sample vehicle and a rental of three days or longer. Use fictional
renter information and a dummy file. Reservations have a 9 a.m. Eastern
pickup and a return date that frees the vehicle for the next rental.
The quote includes a simulated $100 deposit credited to the total,
optional $30 delivery, and the assumption that the $8 coverage add-on is
charged per day. The demo tax rate starts at 0% and is editable in admin.
City and ZIP lookup use an editable service-area list in rental.js.

Open My booking and enter the confirmation code and renter name.
Cancel 36 hours or more before pickup to release the vehicle and record a
simulated refund. Late changes show a contact message. The 30-minute
no-show grace period and early return terms are displayed as policy text.

The admin workspace manages fleet listings, photos, key page copy, contact
links, booking extensions, cancellations, review statuses, simulated balance
payments and earnings. Booking history can be exported as CSV.

## Local demo boundary

This build stores data in browser localStorage. The admin page is open for
testing. Demo account creation and sign-in use a salted password hash.
Use a fictional email and a password reserved for the demo. The browser
checks sample file selection without uploading or retaining the files.

Production work still includes Supabase authentication, account verification
and password recovery, role-based staff invitations and access controls,
private document storage and real ID review. A backend must own availability,
payments and booking state before public bookings go live. Stripe checkout,
payment/refund webhooks, DocuSign envelopes, confirmation emails and delivery
balance payment links are integration points. No external services are
connected. Contact and social links only appear after configuration.

## Staff management

Open admin.html on localhost and create the demo owner account. The owner
can create Manager, Fleet, and Finance accounts and revoke or restore access.
Use fictional credentials. These permissions and accounts live in browser
storage and are bypassable by anyone with access to that storage. Production
requires server-side authentication, authorization, and private data storage.

Fleet forms accept up to eight pictures. A new upload replaces the gallery,
and the first picture is the listing cover. Reports use Eastern dates and
the simulated payment ledger. The history CSV includes all reservations.

## DocuSign handoff

Create and send the booking's agreement in DocuSign. Paste an existing HTTPS
DocuSign signing link into the reservation when one is available. The renter
can open it from My booking. Treat browser-stored links as demo data and use
only test links here. The app does not create envelopes or verify signatures.
The admin's signed status is a demo record. A production connection requires
server-side envelope creation, private signing links and verified callbacks.
