# 🚦 RideLAMB User Journeys

## ➀ Rider Journey (Premium Client)

**Goal:** Book a curated ride (Airport Black Card) in <30 seconds, enjoy a premium experience, and tip graciously.

1. **Discovery** → Opens RideLAMB app, sees full-screen map with package cards.
2. **Selection** → Taps “✈️ Airport Black Card.” Sees flat rate, ETA confidence, inclusions.
3. **Scheduling** → Picks pickup window, route preview animates on map.
4. **Payment** → Apple Pay sheet slides up, haptic confirm → booked.
5. **Pre-pickup** → Driver assigned. Rider sees driver card (photo, plate, ETA chip). Can share live link.
6. **Ride experience** → Driver greets politely, cabin has water + charger. Smooth route.
7. **Completion** → Rider dropped off. App shows receipt → tip options: 15% (Standard), 20% (Appreciated), 25% (Generous).
8. **Post-ride** → Rider gets email receipt + “Book Again” option.

---

## ➁ Driver Journey (Operator)

**Goal:** Onboard quickly, accept jobs, and get paid instantly.

1. **Onboarding**

   * Phone OTP
   * License scan, liveness selfie
   * Insurance + registration upload
   * Stripe Express setup
   * Vehicle VIN + photos

2. **Going live**

   * Opens app, taps “Go Online.”
   * Next job card appears (e.g., Airport → Downtown).

3. **Accepting a ride**

   * Accept → navigation launches.
   * App transitions to pickup mode.

4. **Pickup & ride**

   * Arrives at curb (geofence confirms).
   * “Start Ride” → app shows progress timeline.

5. **Dropoff & payout**

   * “Complete Ride” → Stripe instant payout available.
   * Rating & notes collected automatically.

---

## ➂ Owner Journey (Silent Partner)

**Goal:** Earn passive income from vehicle(s) without doing the work.

1. **Setup**

   * Phone OTP
   * Owner profile & tax info
   * Stripe Express onboarding

2. **Add vehicle**

   * VIN decode + photos
   * Choose program: Chauffeur fleet, Peer rental, or both
   * Availability calendar

3. **Passive participation**

   * Operator/driver assigned to vehicle.
   * Owner sees revenue dashboard update after each ride.
   * Can request reports (weekly/monthly payouts).

4. **Trust cues**

   * Maintenance logs uploaded
   * Receipts archived
   * Transparency into bookings ensures fairness

---

## ➃ Admin Journey

**Goal:** Approve users, manage bookings, and oversee compliance.

1. **Login** → Access secure admin dashboard.
2. **Monitor** → View live bookings, fleet status, revenue share.
3. **Verify** → Approve/reject driver ID, insurance, vehicle docs.
4. **Manage** → Adjust payout schedules, resolve disputes.
5. **Compliance** → Store permits, audit logs, insurance proofs.

---

# 🎬 Navigation & Motion Layer

Across all journeys:

* **Navigation:**

  * Rider = map-first with draggable booking card.
  * Driver = dashboard-first with bottom navigation.
  * Owner = fleet-first with availability calendar.
  * Admin = web console with left-rail nav.

* **Motion:**

  * Bottom sheets spring expand/collapse.
  * Map camera pans smoothly to show routes.
  * Driver card slides in with ETA chip.
  * Tip screen cascades tip options with haptic pulse.
  * Everything <300ms animation, minimal but premium.

