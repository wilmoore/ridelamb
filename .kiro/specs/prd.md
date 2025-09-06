# RideLAMB: Actors, Screens, Navigation, Motion

Below is a tight blueprint you can hand to design and engineering. It defines who uses the system, every v1 screen, how you move between them, and how the interface feels in motion. Native-first stack: SwiftUI on iOS, Jetpack Compose on Android, Mapbox SDK for maps, Stripe Connect for payouts, Apple Pay and Google Pay for checkout, OTP for auth, Persona or Stripe Identity for driver KYC.

---

## 1) Actors

**Rider**

* Books curated packages like Airport Black Card, Beach Day, Rooftop Circuit
* Pays with Apple Pay or Google Pay
* Tracks driver arrival and shares live link
* Tipping and receipts

**Driver (Operator)**

* Onboards with ID, insurance, vehicle docs
* Goes online, accepts jobs, navigates, completes rides
* Sees earnings and instant payouts

**Owner (Silent Partner)**

* Lists car for chauffeur use or peer rental
* Sets availability and revenue share
* Views utilization and payouts

**Admin**

* Approves drivers and vehicles
* Manages bookings, disputes, payouts, compliance

---

## 2) App Map by Actor

### Rider App

Auth and Setup

1. Splash and cold start
2. Phone OTP
3. Permissions setup: location precise, notifications, Apple Pay or Google Pay
4. Add payment if missing
5. Profile basics: name, photo optional

Home and Booking
6\. Home map

* Mapbox map full bleed
* Bottom sheet with package tiles
* Quick actions row: Tonight, Morning Flight, Custom later (placeholder)

7. Package detail

   * Flat price, inclusions, ETA confidence, pickup window selector
   * Route preview on map
8. Schedule and pay

   * Time picker
   * Apple Pay or Google Pay sheet
   * Success toast with checkmark and subtle haptic

Live Ride
9\. Pre pickup status

* Driver card: name, photo, plate, rating
* ETA chip
* Share live link, quick messages like I am here, Running 2 minutes

10. In ride

    * Progress timeline and arrival estimate
    * Safety actions sheet

Post Ride
11\. Receipt and gratuity
\- Tip options 15, 20, 25, Other
\- Hospitality copy
12\. Past rides list
13\. Ride detail and export receipt

Account
14\. Payment methods
15\. Profile and preferences
16\. Support and help
17\. Legal and policies

Empty and Error
18\. No drivers available
19\. Payment failure
20\. Location permissions off

### Driver App

Auth and Setup

1. Phone OTP
2. KYC and documents

   * ID scan and selfie
   * Insurance, registration, vehicle photos
3. Stripe Connect onboarding
4. Vehicle profile

Work
5\. Dashboard

* Go Online toggle
* Next job card or empty state

6. Jobs list
7. Job detail

   * Pickup and dropoff points
   * Navigate with native maps intent
   * Arrival, Start ride, Complete ride actions
8. Earnings

   * Today, week, month, instant payout
9. Ratings and feedback
10. Documents and vehicle

### Owner App

Auth and Setup

1. Phone OTP
2. Owner profile and tax info
3. Stripe Connect onboarding

Fleet
4\. Add vehicle

* VIN decode and photos
* Availability calendar
* Choose program: chauffeur, peer rental, or both

5. Earnings and utilization
6. Contracts and policies
7. Maintenance reminders

### Admin Console (web)

1. Login
2. Dashboard metrics
3. Riders
4. Drivers and vehicles
5. Owners and contracts
6. Bookings
7. Payouts
8. Compliance
9. Settings and zones

---

## 3) Navigation Model

Rider

* Root is Home map
* Navigation is sheet-driven and modal
* Primary stack: Home map → Package detail → Schedule and pay → Live ride → Receipt and gratuity
* Secondary stack: Account → Payment, Profile, Support

Driver

* Root uses bottom nav

  * Dashboard, Jobs, Earnings, Profile
* Job detail is a modal over Dashboard or Jobs

Owner

* Root uses bottom nav

  * Fleet, Earnings, Calendar, Profile
* Add vehicle is a guided flow modal

Admin

* Left rail navigation with breadcrumbs

Deep links and intents

* ride://book/airport opens Package detail preset
* ride://track/{bookingId} opens Live ride share view
* Notification tap routes to the correct screen state

Back behavior

* iOS swipe to dismiss sheets and modals
* Android system back closes the current sheet or modal first, then pops the stack

---

## 4) Motion and Microinteractions

Principles

* Smooth, purposeful, never flashy
* Motion explains state changes and builds trust
* 60 fps target, defer heavy work off main thread

Global

* Launch fade for content, 150 ms
* Haptics light impact on confirmations, success medium on completed ride

Home map and sheet

* Bottom sheet spring expand and collapse

  * iOS interpolating spring with low damping
  * Android spring stiffness medium bouncy
* Tile hover and press scales to 0.98 with 80 ms ease

Route preview

* Map camera animates to frame origin, destination, and path within 500 ms
* Path draws with 400 ms stroke reveal
* Confidence badge fades in after camera settle

Schedule and pay

* Time picker slides up from bottom at 240 ms
* OS pay sheet uses system animation
* Success uses checkmark morph and confetti dots 250 ms max

Live ride

* ETA chip counts down smoothly
* Driver card slides in from top with 160 ms
* Share link bottom sheet pops with spring
* Status transitions crossfade with 140 ms and haptic tick

Receipt and tip

* Tip options scale in 1 by 1 cascade, 60 ms stagger
* Selected tip pulses 1.03 for 120 ms

Driver flow

* Go Online toggle snaps with haptic light
* Incoming job notification uses full-width banner slide from top 200 ms
* Accept animates job into Dashboard card stack
* Arrival, Start, Complete buttons confirm with brief ripple and state change

Owner

* Calendar expands with content size animation
* Vehicle cards animate reorder on availability changes

Error and empty

* Gentle shake for validation errors
* Skeleton loaders for map card and lists

Performance

* Prefer vector assets and Lottie only for small accents
* Limit blur and drop shadows on lower end devices
* Pre-warm map tiles for airport and nightlife geofences

---

## 5) Screen Specs with Key Elements

Rider Home map

* Mapbox view full screen
* Location puck, zoom controls hidden by default
* Search pill hidden in v1
* Bottom sheet collapsed shows 3 featured packages
* Floating my location button

Package detail

* Hero card: name, icon, flat price, inclusions
* Route preview polyline
* Pickup window selector and small calendar link
* Primary button Book now

Schedule and pay

* Native time picker
* Pay buttons for Apple Pay or Google Pay
* Legal line and cancel policy link

Live ride

* Top chip with ETA and status
* Driver card with avatar, car photo thumb, plate, call and message
* Big cancel button with confirmation dialog and policy
* Share live link
* Timeline: confirmed, en route, arrived, in ride, dropoff

Receipt and gratuity

* Fare breakdown
* Tip options
* Export PDF and email receipt
* Book again quick action

Account

* Payment methods list
* Profile fields
* Support links
* Legal

Driver Dashboard

* Go Online toggle
* Next job card or empty state with suggestion
* Quick access to Documents and Earnings

Job detail

* Pickup and dropoff addresses
* Navigate button
* State buttons: Arrived, Start, Complete
* Notes and rider contact

Earnings

* Totals and line items
* Instant payout

Owner Fleet

* Vehicles grid
* Add vehicle CTA
* Availability calendar
* Earnings and utilization

Admin

* Tables with filters and search
* Detail drawers for moderation and actions

---

## 6) State and Edge Cases

* No drivers available: show alternatives like later pickup windows
* Location off: blocking modal with system prompt
* Payment failure: retry and fallback method
* ID check needed: Just-in-time verification gate
* Flight delays: later service artifact, hold for v2

---

## 7) Mapping Rules and Geofence Intent

* Airport geofences at PBI, FLL, MIA with custom pickup points and signage notes
* Route cost and ETA confidence badge: High, Medium, Low
* Snap to curb lane near airports and nightlife zones
* Suppress reroutes within short distances to avoid jitter

---

## 8) Data, Telemetry, and Observability

* Track funnel: open, tile tap, schedule view, pay sheet open, paid, no drivers, cancel
* Latency budgets: map camera under 16 ms per frame during interactions, pay sheet open within 300 ms
* Crash-free sessions target 99.8 percent+
* Privacy: do not log PII, tokenize IDs from providers

---

## 9) v1 Out of Scope

* Freeform destination entry
* Multi city beyond tri-county pilot
* Alcohol or add-on catalog
* In-app chat beyond canned quick replies
* Peer rental booking UX for owners as a rider-facing product; owners can list and see utilization, rentals can be activated later

---

## 10) Hand Off Checklist

Design

* iOS and Android frame sets for each screen above
* Motion specs exported as short clips and numerical timing
* Maps styles and POI layers
* Empty and error states

Engineering

* Route names and deep link matrix
* Component list: Bottom sheet, Package tile, ETA chip, Driver card, Tip selector
* Feature flags for airport geofences and confidence badges
* Test accounts for payments and identity
