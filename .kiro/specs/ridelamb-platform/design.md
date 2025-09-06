# Design Document

## Overview

RideLAMB is a premium ride-sharing platform built with a native-first approach, featuring separate mobile applications for Riders and Drivers, an Owner management app, and a web-based Admin console. The system emphasizes curated transportation packages with flat-rate pricing, real-time tracking, and seamless payment processing.

The platform operates on a multi-sided marketplace model connecting four distinct user types through a unified backend infrastructure while providing tailored experiences through role-specific client applications.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Applications"
        RA[Rider App<br/>iOS/Android]
        DA[Driver App<br/>iOS/Android] 
        OA[Owner App<br/>iOS/Android]
        AC[Admin Console<br/>Web]
    end
    
    subgraph "API Gateway & Load Balancer"
        ALB[Application Load Balancer]
        AG[API Gateway]
    end
    
    subgraph "Backend Services"
        AS[Auth Service]
        US[User Service]
        BS[Booking Service]
        LS[Location Service]
        PS[Payment Service]
        NS[Notification Service]
        FS[File Service]
    end
    
    subgraph "External Services"
        MB[Mapbox API]
        SC[Stripe Connect]
        AP[Apple Pay]
        GP[Google Pay]
        PI[Persona/Stripe Identity]
        SMS[SMS Provider]
    end
    
    subgraph "Data Layer"
        PDB[(Primary Database<br/>PostgreSQL)]
        RDB[(Redis Cache)]
        S3[(File Storage<br/>S3)]
    end
    
    RA --> ALB
    DA --> ALB
    OA --> ALB
    AC --> ALB
    
    ALB --> AG
    AG --> AS
    AG --> US
    AG --> BS
    AG --> LS
    AG --> PS
    AG --> NS
    AG --> FS
    
    AS --> PI
    BS --> SC
    PS --> AP
    PS --> GP
    LS --> MB
    NS --> SMS
    
    AS --> PDB
    US --> PDB
    BS --> PDB
    LS --> RDB
    PS --> PDB
    FS --> S3
    
    BS --> RDB
    US --> RDB
```

### Technology Stack

**Mobile Applications:**
- iOS: SwiftUI with iOS 15+ target
- Android: Jetpack Compose with API 24+ target
- Maps: Mapbox SDK for both platforms
- Real-time: WebSocket connections for live tracking
- Local Storage: Core Data (iOS) / Room (Android)

**Backend Infrastructure:**
- Runtime: Node.js with TypeScript
- Framework: Express.js with middleware architecture
- Database: PostgreSQL for transactional data
- Cache: Redis for session management and real-time data
- File Storage: AWS S3 for document and image storage
- Message Queue: Redis for background job processing

**External Integrations:**
- Payments: Stripe Connect for marketplace payouts
- Consumer Payments: Apple Pay and Google Pay
- Identity Verification: Persona or Stripe Identity
- Maps and Navigation: Mapbox API
- SMS/OTP: Twilio or similar provider
- Push Notifications: FCM (Android) / APNs (iOS)

## Components and Interfaces

### Core Backend Services

#### Authentication Service
```typescript
interface AuthService {
  // OTP-based authentication
  sendOTP(phoneNumber: string): Promise<{sessionId: string}>
  verifyOTP(sessionId: string, code: string): Promise<{token: string, user: User}>
  
  // JWT token management
  generateToken(userId: string, role: UserRole): Promise<string>
  validateToken(token: string): Promise<{userId: string, role: UserRole}>
  refreshToken(refreshToken: string): Promise<{token: string}>
}
```

#### User Service
```typescript
interface UserService {
  // User management
  createUser(userData: CreateUserRequest): Promise<User>
  updateUser(userId: string, updates: UpdateUserRequest): Promise<User>
  getUserById(userId: string): Promise<User>
  
  // Role-specific operations
  updateDriverStatus(driverId: string, status: DriverStatus): Promise<void>
  updateOwnerVehicles(ownerId: string, vehicles: Vehicle[]): Promise<void>
}
```

#### Booking Service
```typescript
interface BookingService {
  // Package and booking management
  getAvailablePackages(location: Location): Promise<Package[]>
  createBooking(bookingRequest: CreateBookingRequest): Promise<Booking>
  updateBookingStatus(bookingId: string, status: BookingStatus): Promise<Booking>
  
  // Driver assignment
  assignDriver(bookingId: string): Promise<{driverId: string, eta: number}>
  updateDriverLocation(driverId: string, location: Location): Promise<void>
}
```

#### Payment Service
```typescript
interface PaymentService {
  // Consumer payments
  processPayment(paymentRequest: PaymentRequest): Promise<PaymentResult>
  handleApplePay(paymentData: ApplePayData): Promise<PaymentResult>
  handleGooglePay(paymentData: GooglePayData): Promise<PaymentResult>
  
  // Marketplace payouts
  createConnectedAccount(userType: 'driver' | 'owner'): Promise<{accountId: string}>
  processPayouts(bookingId: string): Promise<PayoutResult>
}
```

### Mobile App Architecture

#### Rider App Structure
```
RiderApp/
├── Views/
│   ├── Auth/
│   │   ├── SplashView.swift
│   │   ├── OTPView.swift
│   │   └── OnboardingView.swift
│   ├── Home/
│   │   ├── HomeMapView.swift
│   │   ├── PackageDetailView.swift
│   │   └── SchedulePayView.swift
│   ├── Ride/
│   │   ├── LiveRideView.swift
│   │   ├── DriverCardView.swift
│   │   └── ReceiptView.swift
│   └── Account/
│       ├── ProfileView.swift
│       ├── PaymentMethodsView.swift
│       └── RideHistoryView.swift
├── ViewModels/
│   ├── AuthViewModel.swift
│   ├── HomeViewModel.swift
│   ├── BookingViewModel.swift
│   └── RideViewModel.swift
├── Services/
│   ├── APIService.swift
│   ├── LocationService.swift
│   ├── PaymentService.swift
│   └── WebSocketService.swift
└── Models/
    ├── User.swift
    ├── Package.swift
    ├── Booking.swift
    └── Driver.swift
```

#### Driver App Structure
```
DriverApp/
├── Views/
│   ├── Auth/
│   ├── Dashboard/
│   │   ├── DashboardView.swift
│   │   ├── GoOnlineToggle.swift
│   │   └── JobCardView.swift
│   ├── Jobs/
│   │   ├── JobsListView.swift
│   │   ├── JobDetailView.swift
│   │   └── NavigationView.swift
│   └── Earnings/
│       ├── EarningsView.swift
│       └── PayoutView.swift
├── ViewModels/
│   ├── DashboardViewModel.swift
│   ├── JobsViewModel.swift
│   └── EarningsViewModel.swift
└── Services/
    ├── LocationTrackingService.swift
    ├── JobMatchingService.swift
    └── NavigationService.swift
```

## Data Models

### Core Entities

#### User Model
```typescript
interface User {
  id: string
  phoneNumber: string
  role: 'rider' | 'driver' | 'owner' | 'admin'
  profile: UserProfile
  createdAt: Date
  updatedAt: Date
  status: 'active' | 'suspended' | 'pending_verification'
}

interface UserProfile {
  firstName: string
  lastName: string
  email?: string
  avatar?: string
  // Role-specific fields
  driverProfile?: DriverProfile
  ownerProfile?: OwnerProfile
}
```

#### Package Model
```typescript
interface Package {
  id: string
  name: string
  description: string
  icon: string
  basePrice: number
  inclusions: string[]
  availableZones: GeofenceZone[]
  estimatedDuration: number
  confidenceLevel: 'high' | 'medium' | 'low'
}
```

#### Booking Model
```typescript
interface Booking {
  id: string
  riderId: string
  packageId: string
  driverId?: string
  vehicleId?: string
  
  // Location and timing
  pickupLocation: Location
  dropoffLocation: Location
  scheduledTime: Date
  pickupWindow: {start: Date, end: Date}
  
  // Status and tracking
  status: BookingStatus
  timeline: BookingEvent[]
  
  // Financial
  pricing: BookingPricing
  paymentStatus: PaymentStatus
  
  createdAt: Date
  updatedAt: Date
}

type BookingStatus = 
  | 'pending_payment'
  | 'confirmed' 
  | 'driver_assigned'
  | 'driver_en_route'
  | 'driver_arrived'
  | 'in_progress'
  | 'completed'
  | 'cancelled'
```

#### Vehicle Model
```typescript
interface Vehicle {
  id: string
  ownerId: string
  
  // Vehicle details
  vin: string
  make: string
  model: string
  year: number
  color: string
  licensePlate: string
  
  // Documentation
  registration: Document
  insurance: Document
  photos: string[]
  
  // Availability and programs
  availabilityCalendar: AvailabilitySlot[]
  programs: ('chauffeur' | 'peer_rental')[]
  
  status: 'active' | 'maintenance' | 'inactive'
}
```

### Location and Geofencing

```typescript
interface Location {
  latitude: number
  longitude: number
  address?: string
  timestamp?: Date
}

interface GeofenceZone {
  id: string
  name: string
  type: 'airport' | 'nightlife' | 'hotel' | 'custom'
  polygon: Location[]
  pickupPoints: PickupPoint[]
  specialInstructions?: string
}

interface PickupPoint {
  location: Location
  instructions: string
  signageNotes?: string
}
```

## Error Handling

### Error Classification
```typescript
enum ErrorType {
  // Authentication errors
  INVALID_OTP = 'INVALID_OTP',
  EXPIRED_SESSION = 'EXPIRED_SESSION',
  UNAUTHORIZED = 'UNAUTHORIZED',
  
  // Booking errors
  NO_DRIVERS_AVAILABLE = 'NO_DRIVERS_AVAILABLE',
  INVALID_PICKUP_LOCATION = 'INVALID_PICKUP_LOCATION',
  BOOKING_CONFLICT = 'BOOKING_CONFLICT',
  
  // Payment errors
  PAYMENT_FAILED = 'PAYMENT_FAILED',
  INSUFFICIENT_FUNDS = 'INSUFFICIENT_FUNDS',
  PAYMENT_METHOD_INVALID = 'PAYMENT_METHOD_INVALID',
  
  // Location errors
  LOCATION_PERMISSION_DENIED = 'LOCATION_PERMISSION_DENIED',
  LOCATION_UNAVAILABLE = 'LOCATION_UNAVAILABLE',
  
  // System errors
  NETWORK_ERROR = 'NETWORK_ERROR',
  SERVER_ERROR = 'SERVER_ERROR'
}
```

### Error Handling Strategy
- **Client-side**: Graceful degradation with retry mechanisms
- **Network failures**: Offline queue for critical operations
- **Payment failures**: Multiple retry attempts with fallback methods
- **Location issues**: Blocking modals with clear recovery paths
- **Driver unavailability**: Alternative time slots and package suggestions

## Testing Strategy

### Unit Testing
- **Backend Services**: Jest with 90%+ code coverage
- **Mobile Apps**: XCTest (iOS) / JUnit (Android) for business logic
- **API Endpoints**: Automated testing with realistic data scenarios

### Integration Testing
- **Payment Flows**: Stripe test environment with various scenarios
- **Location Services**: Mapbox test data and geofence validation
- **Real-time Features**: WebSocket connection testing
- **External APIs**: Mock services for reliable testing

### End-to-End Testing
- **Critical User Journeys**: Automated testing of complete booking flows
- **Cross-platform**: iOS and Android app testing
- **Performance Testing**: Load testing for concurrent bookings
- **Security Testing**: Authentication and payment security validation

### Mobile-Specific Testing
- **Device Testing**: Multiple iOS and Android device configurations
- **Network Conditions**: Testing under various connectivity scenarios
- **Battery Optimization**: Background location tracking efficiency
- **Permission Handling**: Location and notification permission flows

### Performance Requirements
- **API Response Times**: <200ms for critical endpoints
- **Map Rendering**: 60fps during camera animations
- **Payment Processing**: <300ms for payment sheet interactions
- **Real-time Updates**: <1s latency for location updates
- **App Launch**: <2s cold start time

### Security Considerations
- **Data Encryption**: TLS 1.3 for all API communications
- **Token Management**: JWT with short expiration and refresh tokens
- **PII Protection**: Tokenization of sensitive user data
- **Payment Security**: PCI DSS compliance through Stripe
- **Location Privacy**: Minimal location data retention
- **Document Storage**: Encrypted storage for identity documents