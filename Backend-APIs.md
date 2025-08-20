# APIS NEEDED# 

* REGISTRATION
* LOGIN
* (CRUD) MENUS
* (CRUD) BRANCH CONTACTS
* (CRUD) SUBSCRIPTION PLANS
* (CRUD) USER PROFILE


# Backend APIs to Develop

---

## 1. Authentication
- **POST /auth/register** – Register user (phone, name, surname, password)
- **POST /auth/verify-phone** – Verify 4-digit SMS code
- **POST /auth/login** – Login with phone + password
- **POST /auth/logout** – Logout, invalidate token
- **POST /auth/refresh** – Refresh access token using refresh token
- **POST /auth/request-password-reset** – Request 4-digit SMS OTP for password reset
- **POST /auth/reset-password** – Reset password using OTP

---

## 2. Branch & Contacts
- **GET /branch** – Get branch address + contact info (phone, WhatsApp)
- **GET /branch/banners** – Get banner images (2–3)

---

## 3. Subscription Plans
- **GET /plans** – Get list of subscription plans (title, image, description, price, duration, discounts)

---

## 4. Cart
- **POST /cart** – Create/Update cart (subscription plan, persons, start date, branch)
- **GET /cart** – Get current cart details
- **POST /cart/calculate** – Calculate price & discounts
- **DELETE /cart** – Clear/remove cart

---

## 5. Menu
- **GET /menu** – Get menu data (banner image, title, description)

---

## 6. Daily Menu
- **GET /daily-menu** – Get today’s daily menu
- **GET /daily-menu/{date}** – Get daily menu by date

---

## 7. User Profile
- **GET /user/profile** – Get user profile (name, surname, phone)
- **PUT /user/profile** – Update user profile (name, surname, phone)
- **PUT /user/password** – Update password (old + new)

---

## 8. Subscriptions
- **GET /subscriptions/active** – Get active subscription details
- **GET /subscriptions/history** – Get past subscriptions
- **POST /subscriptions** – Create new subscription request
- **PUT /subscriptions/{id}/status** – Update subscription status (request sent → waiting for payment → paid → started)
- **DELETE /subscriptions/{id}** – Cancel subscription request

---

## 9. Admin/Management
*(for internal use, not in client app but needed later for CMS/admin panel)*  
- **POST /admin/plans** – Create new subscription plan  
- **PUT /admin/plans/{id}** – Update subscription plan  
- **DELETE /admin/plans/{id}** – Delete subscription plan  
- **POST /admin/menu** – Create/update menu info  
- **POST /admin/daily-menu** – Add/update daily menu  
- **POST /admin/banners** – Upload/update banner images  
- **PUT /admin/branch** – Update branch info + contacts  
