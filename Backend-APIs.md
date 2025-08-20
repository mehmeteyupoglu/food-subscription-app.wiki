# APIS NEEDED# 

* REGISTRATION
* LOGIN
* (CRUD) MENUS
* (CRUD) BRANCH CONTACTS
* (CRUD) SUBSCRIPTION PLANS
* (CRUD) USER PROFILE

# Backend APIs list

---

## 1. Authentication
- **POST /auth/register** – Register user (phone, name, surname, password)
- **POST /auth/login** – Login with phone + password
- **POST /auth/logout** – Logout, invalidate token
- **PUT /auth/password** – Update password (old + new)
- **DELETE /auth/account** – Delete user account and all related data

---

## 2. SMS Verification (3rd Party Twilio?)
- **POST /sms/send-code** – Send OTP via SMS to a phone number  
- **POST /sms/verify-code** – Verify OTP code  

---

## 2. Branch Info (includes contacts)
- **GET /branch-info** – Returns:
  - Branch address
  - Contact info (phone, WhatsApp)

---

## 3. Banner Images
- **GET /banners** – Get list of banner images (2–3)

---

## 4. Plans & Menus
- **GET /plans** – Returns subscription plans (title, image, description, price, duration, discounts)
- **GET /menus** – Returns:
  - Static menu data (banner image, title, description)
  - Daily menu (optional query param `?date=` to get a specific day, default to today)

---

## 5. User Profile
- **GET /user** – Get user profile (name, surname, phone)
- **PUT /user** – Update user profile (name, surname, phone)
- **PUT /user/password** – Update password (old + new)
- **DELETE /user** – Delete user account and all related data

---

## 6. Subscriptions
- **POST /subscriptions** – Create new subscription request (price already calculated on frontend)
- **GET /subscriptions/active** – Get active subscription details
- **GET /subscriptions/history** – Get past subscriptions
- **DELETE /subscriptions/{id}** – Cancel subscription request

---

## 7. Admin / Content Management
*(for internal use, manages all dynamic content)*
- **POST /admin/content** – Create/update content, with payload type: `plan|menu|daily-menu|banner|branch`
- **DELETE /admin/content/{id}** – Delete content, type specified in payload
