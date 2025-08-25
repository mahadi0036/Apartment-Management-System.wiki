# 1. Team and Title Details

## Project Title: Apartment Management System 

<img width="952" height="475" alt="image" src="https://github.com/user-attachments/assets/6a8f3a9b-53b5-4071-82d0-6ad704a6d73b" />

##  Team Members: 
1. Fariha Alam (371)
2. Kaushik Roy (2118)
3. Kazi Rashadul Haque (2119)
4. Mohammad Ali Mahadi (2121)

# 2. Overview of the Project

## Story:
  The Apartment Management System is a digital platform that streamlines residential community operations. It enables residents to manage utilities, bookings, and complaints, while secretaries, managers, and security guards coordinate services, events, and safety alerts efficiently.

## Target Platform:
•  Web Application (responsive for desktop, tablet, mobile)

## Visual Style:
 * Clean, modern interface with a blue/white color scheme
 * Intuitive icons and minimalistic design
 * Role-based dashboards (customized for residents, secretaries, managers, security)

## Audio Style:
 * Subtle notification sounds (e.g., bell chime for alerts)
 * Emergency alarms (siren for security alerts)
 * No background music (professional and functional)


# 3. Project flow screens and flow
 

Basic Screens:
### 1.	 Homepage →  Welcome, login/register options.
### 2.	 Login/Register Screen →  Residents register; secretary verifies; all actors can log in.
### 3.	 Resident Dashboard →  Bills, complaints, parking, event registration.
### 4.	 Manager Dashboard →  Assign service providers, track amenities, send announcements.
### 5.	 Secretary Dashboard →  Verify resident registration, create events.
### 6.   Security Guard Dashboard → Emergency alerts, guest entry monitoring, violation reporting.
### 7.	 Payment Screen →  Online utility/service bill payments.
### 8.	 Emergency Alert Screen →  Real-time notifications.
### 9.	 Closing/Logout Screen →  User exits the system.


# Flow Diagram
 
<img width="1250" height="831" alt="flow diagram" src="https://github.com/user-attachments/assets/50d2500c-1d9b-49fa-885e-adb15ec2d620" />


# Use Case Diagram
 
<img width="844" height="721" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/e1539cd9-4b3e-4fa8-be80-aeaa21e846be" />


# Class Diagram

<img width="975" height="630" alt="image" src="https://github.com/user-attachments/assets/6ae4a820-89b0-4edc-8c6e-76478f7608ba" />



# 4. User Interface

This page outlines the core UI structure, visual behaviors, and sound cues for the app. It’s formatted for GitHub Wiki—copy/paste and adjust as needed.

---

## 4.1 Screens

### Homepage
- Minimal landing page with:
  - **Login**
  - **Register**
- Optional: tagline, app logo, and quick links (Privacy Policy, Help).

### Resident Dashboard
Tabs:
- **Bills**
- **Parking**
- **Complaints**
- **Events**

### Manager Dashboard
Tabs:
- **Service Requests**
- **Amenities**
- **Announcements**

### Secretary Dashboard
Tabs:
- **Resident Verification**
- **Events**
- **Document Validation**

### Security Dashboard
Tabs:
- **Guest Entry**
- **Emergency Alerts**
- **Parking Violations**

---

## 4.2 Visual Behaviors

- **Button Hover:** Buttons highlight on hover (e.g., slight elevation, border/shadow).
- **Emergency Color:** Use **red** as the primary accent for emergency notifications (text, badges, banners).
- **Calendar Widget:** Use a calendar/date-picker for **booking/reserving amenities** (supports single date and range).

> **UI Tip:** Maintain consistent spacing (8–12px grid), rounded corners, and readable font sizes.

---

## 4.3 Sounds

- **Normal Notification:** *Ping*  
- **Emergency Alert:** *Alarm sound*  
- **Payment Success:** *Success chime*

**Recommended asset names:**
- `sounds/notify_ping.mp3`
- `sounds/alert_alarm.mp3`
- `sounds/success_chime.mp3`

**Playback rules:**
- Respect user mute/volume preferences.
- Do not autoplay on first load without a user gesture (browser policy).
- Provide an accessible caption or visual indicator alongside sound.

---

## 4.4 Accessibility (A11y)

- **Color contrast:** WCAG AA or higher.
- **Keyboard navigation:** All interactive elements focusable; visible focus ring.
- **ARIA:** Landmarks for nav/main; `aria-live="assertive"` for emergency alerts, `polite` for normal notifications.
- **Icons + Text:** Pair icons with labels for clarity.

---






# Usage – Apartment Management System

This section documents the primary user flows within the Apartment Management System.

---

## 🏠 Tenant Registration Flow

**1. Trigger:**  
A new user clicks the **"Register"** button on the homepage.

**2. Process:**  
- A registration form opens.  
- The user selects the **"Tenant"** role.  
- The user fills in details (Full Name, Email, Phone).  
- The user creates a username and password.  
- The user clicks **"Submit"**.  

**3. Outcome:**  
- ✅ **Success:** Registration successful, status set to *Pending Admin Approval*, confirmation email sent, admin notified.  
- ❌ **Failure:** Duplicate email or missing field → error message shown.  

**4. Required Assets:**  
- Images: `registration_form.png`, `success_icon.png`  
- Rules: Email validation, password strength rules  
- Data: `User` table  

---

## 🏢 Apartment Booking / Availability Check Flow

**1. Trigger:**  
A logged-in tenant clicks **"Check Availability"**.

**2. Process:**  
- System displays available apartments.  
- Tenant filters by floor, rent range, or size.  
- Tenant clicks **"Book"** on a chosen apartment.  
- A confirmation screen is displayed, tenant confirms.  

**3. Outcome:**  
- ✅ **Success:** Booking request submitted, status = *Pending Admin Approval*.  
- ❌ **Failure:** Apartment already booked → error message shown.  

**4. Required Assets:**  
- Images: `apartment_list.png`, `booking_confirmation.png`  
- Rules: Availability check logic  
- Data: `Apartment` table, `Booking` table  

---

## 💳 Rent Payment Flow

**1. Trigger:**  
A logged-in tenant clicks **"Pay Rent"**.

**2. Process:**  
- Rent amount, due date, and breakdown are displayed.  
- Tenant selects a payment method (Credit Card, bKash, Nagad).  
- Tenant is redirected to secure payment gateway.  
- Tenant confirms payment.  

**3. Outcome:**  
- ✅ **Success:** Payment successful, digital receipt generated, rent status updated to *Paid*, admin notified.  
- ❌ **Failure:** Payment failed → error message, tenant retries with another method.  

**4. Required Assets:**  
- Images: `payment_page.png`, `payment_icons.png`  
- Sounds: `payment_success.wav`  
- Rules: Payment gateway API integration, receipt generation  

---

## 🔧 Maintenance Request Flow

**1. Trigger:**  
Tenant clicks **"Submit Maintenance Request"**.

**2. Process:**  
- A form opens with issue details.  
- Tenant selects problem category (Plumbing, Electrical, etc.).  
- Tenant writes a description.  
- Tenant uploads optional images.  
- Tenant clicks **"Submit"**.  

**3. Outcome:**  
- ✅ **Success:** Request submitted, unique tracking ID generated, confirmation shown, request in *Pending queue*, email sent.  
- ❌ **Failure:** Missing required fields → errors highlighted, request not submitted.  

**4. Required Assets:**  
- Images: `maintenance_form.png`, `upload_icon.png`  
- Rules: Form validation, notification rules, priority assignment  
- Data: `Maintenance Request` table  

---

## 👩‍💼 Admin Approval Flow

**1. Trigger:**  
Admin checks **"Pending Requests"** in dashboard.

**2. Process:**  
- Admin reviews tenant registrations → Approve/Reject.  
- Admin reviews booking requests → Approve/Reject.  
- Admin reviews maintenance requests → Assign worker/Reject.  

**3. Outcome:**  
- ✅ **Success:** Status updated accordingly (*Approved, Rejected, In Progress*).  
- ❌ **Failure:** System error → "Unable to process request".  

**4. Required Assets:**  
- Images: `admin_dashboard.png`, `approve_reject_icons.png`  
- Rules: Approval workflow logic  

---

## 📢 Notice / Bulletin Board Update Flow

**1. Trigger:**  
Admin clicks **"Post Notice"**.

**2. Process:**  
- Admin writes title and content.  
- Admin attaches optional files/images.  
- Admin clicks **"Publish"**.  

**3. Outcome:**  
- ✅ **Success:** Notice posted, visible to all tenants.  
- ❌ **Failure:** Empty title/content → error message.  

**4. Required Assets:**  
- Images: `notice_board.png`  
- Data: `Notice` table  

---

## 🚪 User Logout Flow

**1. Trigger:**  
User clicks **"Logout"**.

**2. Process:**  
- System clears user session/token.  
- User redirected to homepage.  

**3. Outcome:**  
- ✅ **Success:** User logged out successfully.  
- ❌ **Failure:** Server error → "Logout Failed, Try Again".  

**4. Required Assets:**  
- Images: `logout_icon.png`  
- Rules: Session clear logic  




## 6. Assets

This section lists the required resources (images, sounds, etc.) needed for the project.  
The assets will be grouped by type for clarity.

### 6.1 Images
- **Logo**: Application/game logo (PNG, high resolution).
- **Backgrounds**: 
  - Home screen background  
  - Gameplay screen background  
  - Credits screen background  
  - Loading screen background  
- **Icons & Buttons**:
  - Play button  
  - Settings icon  
  - Exit button  
  - Pause button  
  - Volume control icon  
- **Characters/Avatars**:  
  - Main character sprite  
  - Enemy sprites (different variations)  
  - NPC (non-player character) sprites  
- **UI Elements**:
  - Health bar  
  - Mana/energy bar  
  - Inventory icons  
  - Popup/modal windows  
- **Animations**:
  - Character walk cycles  
  - Explosion effects  
  - Collectible item animations  

### 6.2 Audio
- **Background Music**:
  - Main menu theme  
  - Gameplay loop soundtrack  
  - Victory theme  
  - Game over theme  
- **Sound Effects**:
  - Button click sound  
  - Success notification sound  
  - Error/failure sound  
  - Game over sound  
  - Footsteps (walking/running)  
  - Item pickup sound  
  - Enemy hit sound  
  - Level-up sound  

### 6.3 Text & Fonts
- **Fonts**:
  - Title font (stylized for logo or headers)  
  - Body font (readable for menus and UI)  
  - Special fonts (e.g. for in-game signs, notes)  
- **Text**:
  - Tutorial/help text snippets  
  - In-game dialogue scripts  
  - Achievement descriptions  

### 6.4 Other
- **Particle Effects**:  
  - Fire, smoke, magic effects  
- **Shaders**:  
  - Water shader  
  - Lighting effects  
- **3D Models** (if applicable):
  - Characters  
  - Environment props  
- **Localization Files**:  
  - Language translation data  
- **Version Control Resources**:  
  - README files for assets folder  
  - Asset licensing information  
- **Placeholder Assets**: Prototype or temporary images and sounds for testing  

---
