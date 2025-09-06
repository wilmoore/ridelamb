# Requirements Document

## Introduction

RideLAMB is a premium ride-sharing platform that offers curated transportation packages rather than traditional point-to-point rides. The platform serves four distinct user types: Riders who book premium experiences, Drivers who operate vehicles, Owners who provide vehicles for the fleet, and Admins who manage the entire ecosystem. The system emphasizes luxury service, flat-rate pricing, and seamless mobile experiences across iOS and Android platforms.

## Requirements

### Requirement 1: Rider Authentication and Onboarding

**User Story:** As a rider, I want to quickly authenticate and set up my account so that I can start booking premium rides immediately.

#### Acceptance Criteria

1. WHEN a rider opens the app for the first time THEN the system SHALL display a splash screen followed by phone OTP authentication
2. WHEN OTP verification is successful THEN the system SHALL request location permissions, notification permissions, and payment method setup
3. IF payment method is missing THEN the system SHALL require Apple Pay or Google Pay setup before proceeding
4. WHEN onboarding is complete THEN the system SHALL display the home map with available packages

### Requirement 2: Package Discovery and Booking

**User Story:** As a rider, I want to browse and book curated ride packages so that I can enjoy premium transportation experiences at flat rates.

#### Acceptance Criteria

1. WHEN a rider views the home screen THEN the system SHALL display a full-screen Mapbox map with a bottom sheet containing package tiles
2. WHEN a rider taps a package tile THEN the system SHALL show package details including flat price, inclusions, ETA confidence, and pickup window selector
3. WHEN a rider selects a pickup window THEN the system SHALL display route preview on the map with animated path drawing
4. WHEN a rider confirms booking THEN the system SHALL process payment through Apple Pay or Google Pay
5. IF payment is successful THEN the system SHALL display success confirmation with haptic feedback

### Requirement 3: Live Ride Tracking and Communication

**User Story:** As a rider, I want to track my driver's arrival and communicate during the ride so that I feel informed and secure throughout the experience.

#### Acceptance Criteria

1. WHEN a driver is assigned THEN the system SHALL display driver card with photo, name, plate number, and live ETA
2. WHEN the driver is en route THEN the system SHALL update ETA in real-time with smooth countdown animation
3. WHEN a rider wants to share their ride THEN the system SHALL generate a live tracking link that can be shared with others
4. WHEN the ride is in progress THEN the system SHALL show progress timeline with current status and estimated arrival
5. WHEN the ride is complete THEN the system SHALL display receipt and tip options (15%, 20%, 25%, or custom)

### Requirement 4: Driver Onboarding and Verification

**User Story:** As a driver, I want to complete identity verification and vehicle documentation so that I can start earning money by providing premium rides.

#### Acceptance Criteria

1. WHEN a driver registers THEN the system SHALL require phone OTP verification
2. WHEN identity verification begins THEN the system SHALL require ID scan, liveness selfie, insurance documents, and vehicle registration
3. WHEN vehicle documentation is submitted THEN the system SHALL require vehicle photos and VIN verification
4. WHEN all documents are submitted THEN the system SHALL initiate Stripe Connect onboarding for payouts
5. IF all verifications pass THEN the system SHALL activate the driver account for accepting rides

### Requirement 5: Driver Job Management

**User Story:** As a driver, I want to go online, accept jobs, and navigate to pickups so that I can efficiently complete rides and earn money.

#### Acceptance Criteria

1. WHEN a driver opens the app THEN the system SHALL display a dashboard with "Go Online" toggle
2. WHEN a driver goes online THEN the system SHALL show available jobs or next job card
3. WHEN a job is available THEN the system SHALL display pickup and dropoff locations with job details
4. WHEN a driver accepts a job THEN the system SHALL launch native maps navigation to pickup location
5. WHEN a driver arrives at pickup THEN the system SHALL provide "Arrived", "Start Ride", and "Complete Ride" action buttons

### Requirement 6: Owner Fleet Management

**User Story:** As an owner, I want to list my vehicles and manage their availability so that I can earn passive income from my fleet.

#### Acceptance Criteria

1. WHEN an owner registers THEN the system SHALL require phone OTP, owner profile setup, and tax information
2. WHEN an owner adds a vehicle THEN the system SHALL decode VIN, require vehicle photos, and set up availability calendar
3. WHEN setting up a vehicle THEN the system SHALL allow selection of programs: chauffeur service, peer rental, or both
4. WHEN a vehicle is active THEN the system SHALL display earnings and utilization metrics
5. WHEN payouts are due THEN the system SHALL process payments through Stripe Connect

### Requirement 7: Admin Platform Management

**User Story:** As an admin, I want to manage users, bookings, and compliance so that I can ensure platform quality and regulatory compliance.

#### Acceptance Criteria

1. WHEN an admin logs in THEN the system SHALL display a web dashboard with metrics overview
2. WHEN reviewing driver applications THEN the system SHALL provide tools to approve or reject based on document verification
3. WHEN managing bookings THEN the system SHALL display real-time booking status and allow intervention if needed
4. WHEN handling disputes THEN the system SHALL provide access to ride history, communications, and resolution tools
5. WHEN monitoring compliance THEN the system SHALL maintain audit logs and regulatory documentation

### Requirement 8: Payment Processing and Payouts

**User Story:** As a platform user, I want secure payment processing and timely payouts so that financial transactions are reliable and transparent.

#### Acceptance Criteria

1. WHEN a rider makes payment THEN the system SHALL process through Apple Pay or Google Pay with secure tokenization
2. WHEN a ride is completed THEN the system SHALL calculate driver and owner payouts according to revenue share agreements
3. WHEN payouts are requested THEN the system SHALL provide instant payout options through Stripe Connect
4. WHEN payment fails THEN the system SHALL provide retry options and fallback payment methods
5. WHEN tips are added THEN the system SHALL process tip payments separately and add to driver earnings

### Requirement 9: Geofencing and Location Services

**User Story:** As a platform user, I want accurate location services and geofenced pickup zones so that rides start and end at optimal locations.

#### Acceptance Criteria

1. WHEN operating near airports THEN the system SHALL use predefined geofences at PBI, FLL, and MIA with custom pickup points
2. WHEN calculating routes THEN the system SHALL provide ETA confidence badges (High, Medium, Low) based on traffic and historical data
3. WHEN near designated zones THEN the system SHALL snap pickup/dropoff points to curb lanes for safety
4. WHEN location permissions are disabled THEN the system SHALL display blocking modal with system permission prompt
5. WHEN in geofenced areas THEN the system SHALL suppress frequent rerouting to avoid navigation jitter

### Requirement 10: Mobile App Performance and Motion

**User Story:** As a mobile app user, I want smooth animations and responsive interactions so that the app feels premium and professional.

#### Acceptance Criteria

1. WHEN any animation plays THEN the system SHALL maintain 60 fps target performance
2. WHEN bottom sheets expand or collapse THEN the system SHALL use spring animations with appropriate damping
3. WHEN map camera moves THEN the system SHALL complete route framing within 500ms
4. WHEN payment sheets open THEN the system SHALL complete the action within 300ms
5. WHEN state changes occur THEN the system SHALL provide appropriate haptic feedback (light for confirmations, medium for completions)