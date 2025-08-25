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

## 4.5 Navigation Map

```mermaid
flowchart TD
    A[Homepage] -->|Login| B[Resident Dashboard]
    A -->|Login| C[Manager Dashboard]
    A -->|Login| D[Secretary Dashboard]
    A -->|Login| E[Security Dashboard]

    B --> B1[Bills]
    B --> B2[Parking]
    B --> B3[Complaints]
    B --> B4[Events]

    C --> C1[Service Requests]
    C --> C2[Amenities]
    C --> C3[Announcements]

    D --> D1[Resident Verification]
    D --> D2[Events]
    D --> D3[Document Validation]

    E --> E1[Guest Entry]
    E --> E2[Emergency Alerts]
    E --> E3[Parking Violations]






