# Software Requirements Specification (SRS) – Backend for Mobile App

---

## 1. Introduction
The backend system will provide APIs and services to support the mobile application. It will handle user authentication, subscription management, menus, and customer profile data. The backend will expose REST (or GraphQL) APIs secured with authentication and authorization.

---

## 2. System Features

### 2.1 Authentication
- **Register**
  - Input: phone number, name, surname, password
  - Validate phone number uniqueness
  - Store user data securely with encrypted password
- **Phone Number Confirmation**
  - Generate and send a 4-digit SMS code
  - Verify SMS code before completing registration
- **Sign In**
  - Input: phone number + password
  - JWT-based authentication
- **Password Reset**
  - Input: phone number
  - Send 4-digit SMS OTP
  - Reset password after OTP verification

---

### 2.2 Home
- **Branch Address API**
  - Returns location(s) of branches
- **Banner Images API**
  - Returns 2–3 images to display on the home screen
- **Subscription Plans API**
  - Returns list of available subscription plans with fields:
    - title
    - image
    - description
    - price per portion
    - duration
    - discounts

---

### 2.3 Cart
- **Subscription Details API**
  - Retrieve selected plan and associated info
- **Price & Discount Calculation**
  - Apply pricing rules based on plan, duration, and discounts
- **Number of Persons Selection**
  - Store and calculate based on number of persons
- **Subscription Start Date API**
  - Store and validate start date
- **Branch Address API** (reuse from Home)

---

### 2.4 Menu
- **Menu Data API**
  - Returns:
    - Banner image
    - Title
    - Description

---

### 2.5 Monthly Menu
- **Monthly Menu API**
  - Monthly menu should have a list of menu items depending on the number of days within a month
  - Menu Item shall have the following fields
  - Fields:
    - date
    - title
    - description (list of meals)
    - image
    - main course, soup, side dish 1, side dish 2, notes

---

### 2.6 Personal Info
- **Update User Info API**
  - Update name, surname, phone number (with verification)
- **Update Password API**
  - Change password (with old password check)

---

### 2.7 Active Subscription Details
- **Subscription Details API**
  - Fields:
    - Title
    - Number of people
    - Duration
    - Cost
    - Subscription dates (start, end)
    - Status:
      - Request sent
      - Waiting for payment
      - Paid
      - Started

---

### 2.8 Contacts
- **Contacts API**
  - Returns:
    - Address
    - Phone number
    - WhatsApp number

---

## 3. Non-Functional Requirements
- **Security:**
  - All sensitive data encrypted (passwords, tokens)
  - Secure API endpoints with JWT authentication
- **Performance:**
  - Average API response < 300ms
- **Scalability:**
  - Support scaling horizontally for increased traffic
- **Reliability:**
  - Handle SMS retries and API failures gracefully
- **Documentation:**
  - Provide OpenAPI/Swagger for frontend team

---

## 4. Future Extensions
- Online payment integration (Stripe, Iyzico, etc.)
- Push notifications
- Admin dashboard for managing content (banners, menus, subscriptions)
