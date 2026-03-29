Bug Fixes Walkthrough
All the assigned bug fixes across the Go backend, Django backend, and Next.js frontend have been completed.

Changes Made
Go Backend Bug Fixes
SQL Error Fix: Repaired the SQL query in 
backend-go/main.go
 for the /active-bookings endpoint. The filter condition was corrected from end_time IS NOT NULL to IS NULL to correctly fetch active bookings rather than completed ones. Additionally, changed the join condition on the slots table from b.slot_id = s.slot_id to b.slot_id = s.id because the Django ORM creates standard 
id
 primary keys.
NOTE

The Go API endpoint http://localhost:8080/active-bookings will now correctly return bookings that haven't been checked out yet.

Django Backend Bug Fixes
Slot Availability Correctness: Updated the 
get_available_slots
 view in 
backend-django/parking/views.py
 from incorrectly querying is_occupied=True to accurately filtering for is_occupied=False.
Occupancy Inconsistency: Updated the POST creation logic in the 
bookings
 view. When a new booking gets created, we are immediately mutating booking.slot.is_occupied = True and saving it to ensure the slot reflects as taken.
Serializer Read/Write Adjustments: The 
BookingSerializer
 previously was permanently restricted by depth = 1, making nested creation difficult. We removed the depth parameter from 
BookingSerializer
 (thereby supporting IDs for object relations) and created 
BookingReadSerializer
 preserving depth = 1 which is now used for return responses and GET operations in 
views.py
.
Next.js Frontend Bug Fixes
API Connectivity Correction: The API_DJANGO_BASE in 
frontend-nextjs/lib/api.js
 was misconfigured to communicate along port 8001. We corrected this to http://localhost:8000/api aligning perfectly with the provided Django setup variables.
UI Refresh Capability: On the Dashboard, when tapping 'Load Available Slots', we updated the implementation to successfully route the selectedLot to the backend. Previously, it omitted the lotId leaving the query failing. We also added an invocation to await the UI refresh mechanism fetchSlots() seamlessly inside 
SlotGrid.js
 specifically whenever a booking creation happens successfully.
Verification Instructions
First, start the Postgres database with Docker provided: docker compose up -d.
Start the Django application using the manage.py runserver 8000 execution context in /backend-django.
Start the Go application parallel to the system executing go run main.go in /backend-go.
Initiate the Next.js runtime through npm run dev in /frontend-nextjs.
Access the Next.js frontend on http://localhost:3000. Select a parking lot and a vehicle. Loading slots will return correctly and booking one triggers the refresh rendering the chosen slot occupied implicitly. Navigating to the http://localhost:3000/bookings report will appropriately showcase identical active reports fetched jointly between both backend microservices