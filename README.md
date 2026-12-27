# 🚨 RESQNOW – Intelligent Emergency Alert & Response System

**An IoT and Mobile Application-Based Emergency Alert and Response Solution**

RESQNOW is an intelligent emergency alert and response system designed to provide rapid assistance during critical situations. By integrating a mobile application, an ESP32-powered IoT hardware device, GPS-based location tracking, and a centralized authority dashboard, the system aims to make emergency reporting faster, more accessible, and more efficient.

The project explores how software and hardware can work together to address real-world emergency communication challenges.

---

## 1. Introduction

Emergencies require immediate communication, accurate location information, and efficient coordination. However, individuals may find it difficult to communicate their situation or share their exact location during critical circumstances.

**RESQNOW** was developed with the idea of simplifying this process through an integrated emergency alert mechanism.

The system provides two ways to initiate an SOS alert:

- Through a dedicated mobile application.
- Through a physical IoT-based emergency device.

Once an alert is triggered, the system collects essential information, including the registered user's name, contact number, geographical location, and alert timestamp. The information is transmitted to a centralized authority dashboard, where incoming incidents can be monitored and managed.

The project focuses on three important aspects:

- **Accessibility:** Providing multiple ways to initiate an emergency alert.
- **Accuracy:** Capturing and transmitting relevant emergency information.
- **Coordination:** Making emergency reports accessible through a centralized monitoring interface.

## 2. Problem Identification

The first step in developing RESQNOW was identifying a practical problem that could be addressed through technology.

During emergency situations, several challenges can affect the response process:

**1. Delayed Emergency Reporting**

Individuals may not always be able to contact authorities or communicate their situation quickly.

**2. Inaccurate Location Information**

Manually describing an emergency location can be difficult, particularly when an individual is unfamiliar with the surrounding area.

**3. Limited Accessibility**

Depending entirely on a mobile application may not be practical in every situation, especially when accessing or operating a phone becomes difficult.

**4. Lack of Centralized Monitoring**

Managing multiple emergency reports without a structured monitoring interface can make incident tracking and coordination challenging.

**5. Information Gaps**

Authorities need essential information such as the individual's identity, location, and time of reporting to understand an incident and determine the appropriate response.

These observations formed the foundation of RESQNOW.

## 3. Idea Conceptualization

### The Initial Idea: Drone-Assisted Emergency Response

RESQNOW was initially conceptualized as a **drone-based emergency response solution**.

The original idea explored the possibility of using drones to assist during emergencies by reaching incident locations, providing situational information, and supporting response activities.

However, after considering practical implementation requirements, hardware availability, technical complexity, and project feasibility, the approach needed to be refined.

### Evolution of the Concept

Instead of abandoning the central objective, the project direction was revised.

The focus shifted towards developing an integrated solution using:

- A mobile application for software-based SOS activation.
- An ESP32-based IoT device for physical SOS activation.
- GPS technology for geographical location information.
- A centralized dashboard for authority-side monitoring.

This approach allowed the team to concentrate on developing and demonstrating the core emergency alert mechanism within the available resources.

The drone-assisted concept remains a potential future enhancement.

## 4. Project Objectives

The primary objectives of RESQNOW are:

1. To develop a reliable emergency alert mechanism.
2. To provide multiple methods of SOS activation.
3. To integrate mobile application functionality with IoT hardware.
4. To capture and share geographical location information.
5. To transmit essential emergency details to a centralized system.
6. To provide an interface for monitoring and managing emergency incidents.
7. To explore technology-driven approaches to improving emergency communication and coordination.

## 5. Proposed Solution

RESQNOW follows an integrated architecture consisting of three major components.

### A. Mobile Application

The mobile application acts as the user-facing interface.

It allows registered users to initiate an SOS alert without manually communicating all their emergency details.

### B. IoT-Based Emergency Device

The hardware component provides an alternative physical method of activating an SOS alert.

It is built around an ESP32 microcontroller and integrates GPS functionality, a physical activation mechanism, and supporting hardware modules.

<img width="960" height="1280" alt="IoT Device" src="https://github.com/user-attachments/assets/8138aae1-cb42-4329-816a-ae693daf998c" />


### C. Authority / Control Dashboard

The dashboard acts as the centralized monitoring interface.

It receives emergency information and displays incoming alerts, allowing authorities to view user details, identify locations, and track incident statuses.

The combination of these components creates a connected emergency reporting workflow.

## 6. System Architecture

The overall system can be understood through the following architecture:

```text
                  RESQNOW SYSTEM
                        |
             +----------+----------+
             |                     |
       MOBILE APP             IoT DEVICE
             |                     |
         SOS Trigger          ESP32 Controller
             |                     |
       User Details            GPS Module
             |                     |
             |                 SOS Trigger
             |                     |
             +----------+----------+
                        |
                 Data Transmission
                        |
                    Firebase
                        |
                AUTHORITY DASHBOARD
                        |
              +---------+---------+
              |                   |
         View Alerts         Location Details
              |                   |
              +---------+---------+
                        |
                Incident Management
                        |
               Active / In Progress
                    / Resolved
```

### Architecture Explanation

**User Layer:** Individuals interact with the mobile application or the physical IoT device to initiate emergency alerts.

**Hardware Layer:** The ESP32 processes hardware-triggered alerts and works with the connected GPS module to obtain location information.

**Communication Layer:** Firebase is used as part of the system's backend infrastructure to facilitate data exchange and storage.

**Monitoring Layer:** The authority dashboard displays the received emergency information and provides incident monitoring functionality.

## 7. System Workflow

The system follows a structured process from emergency activation to incident monitoring.

### Step 1: User Registration and Information

The system uses registered user information to associate an emergency alert with the relevant individual.

The information includes:
- User name.
- Contact number.
- Other relevant registered details.

### Step 2: Emergency Detection or Activation

When an emergency occurs, the user can initiate an SOS alert through either available interface:

- Mobile application.
- IoT-based hardware device.

The hardware provides a physical alternative to mobile-based activation.

### Step 3: SOS Countdown

The system incorporates a short **15-second countdown** before alert activation.

This provides an opportunity to cancel an accidental SOS trigger before the alert is submitted.

### Step 4: Location Capture

The system uses GPS functionality to obtain geographical coordinates associated with the emergency.

This reduces the need for users to manually describe their location.

### Step 5: Emergency Information Collection

The system prepares the relevant information for transmission:

| Information | Purpose |
|---|---|
| User Name | Identifies the registered individual |
| Contact Number | Provides contact information |
| GPS Coordinates | Identifies the reported location |
| Timestamp | Records when the alert was generated |

### Step 6: Data Transmission

The emergency information is transmitted through the connected backend infrastructure using Firebase.

### Step 7: Authority Dashboard

The dashboard receives and displays the incoming alert.

Authorities can access the associated information and monitor reported incidents.

### Step 8: Incident Status Management

Reported incidents can be organized according to their status:

- **Active:** Newly received emergency alerts.
- **In Progress:** Incidents currently being handled.
- **Resolved:** Incidents marked as completed.

This provides a structured way to monitor multiple reports.

## 8. Hardware Components

The IoT device is an important part of RESQNOW because it provides an alternative to mobile-based SOS activation.

| Component | Role |
|---|---|
| ESP32 Microcontroller | Main processing and control unit |
| GPS Module | Obtains geographical coordinates |
| Push Button | Enables physical SOS activation |
| Supporting Sensors | Provide additional hardware inputs, depending on the configured setup |
| Connecting Modules | Support communication between the hardware components |

### ESP32 Microcontroller

The ESP32 acts as the central controller of the hardware device.

It processes the physical SOS input and coordinates the connected modules involved in emergency reporting.

### GPS Module

The GPS module provides geographical coordinates that can be associated with an emergency alert.

This information helps the monitoring interface identify the reported location.

### Physical SOS Button

The physical button provides a direct method of initiating an emergency alert without navigating through a mobile application.

## 9. Software and Technologies

The project combines embedded programming, mobile application development, backend communication, and dashboard functionality.

| Technology | Purpose |
|---|---|
| ESP32 | IoT hardware controller |
| Arduino IDE | Embedded programming and firmware development |
| C/C++ | ESP32 programming |
| GPS | Geographical location tracking |
| Firebase | Backend data storage and communication |
| Mobile Application | User-side emergency reporting |
| Dashboard | Authority-side alert monitoring |

## 10. Core Features

### 1. Dual SOS Activation

Provides two methods of generating emergency alerts through the mobile application and the IoT hardware device.

### 2. GPS-Based Location Information

Captures geographical coordinates to provide authorities with more useful location information.

### 3. Registered User Identification

Associates emergency reports with registered user information, including name and contact number.

### 4. Fifteen-Second SOS Countdown

Introduces a short cancellation window before an SOS alert is activated, helping reduce accidental submissions.

### 5. Firebase Integration

Uses Firebase as part of the backend infrastructure for emergency information exchange and storage.

### 6. Centralized Authority Dashboard

Displays incoming emergency reports and their associated information through a single monitoring interface.

### 7. Incident Status Tracking

Allows incidents to be categorized as Active, In Progress, or Resolved.

### 8. IoT-Based Accessibility

Provides an additional physical alert mechanism for situations where interacting with a mobile application may be difficult.

## 11. Development Process

The development of RESQNOW involved several stages of planning, evaluation, implementation, and refinement.

### Phase 1: Problem Identification

The project began by exploring challenges associated with emergency communication and response.

The focus was on understanding why emergency reporting can be delayed and how technology could simplify the process.

### Phase 2: Brainstorming and Concept Development

Different approaches were explored to identify a suitable technology-driven solution.

The initial concept involved drone-assisted emergency response. The idea was subsequently refined after considering implementation feasibility and available resources.

### Phase 3: Requirement Analysis

The major system requirements were identified:

- A mechanism for triggering SOS alerts.
- A way to capture user and location information.
- An alternative hardware-based activation method.
- A backend for handling emergency information.
- A dashboard for viewing and managing alerts.

### Phase 4: System Design

The system was divided into three major components: the mobile application, IoT hardware, and authority dashboard.

This modular approach helped separate user interaction, hardware functionality, and incident monitoring.

### Phase 5: Hardware Development

The ESP32 was selected as the main microcontroller.

The hardware implementation focused on integrating the physical SOS trigger and GPS functionality.

Arduino IDE was used for programming the microcontroller.

### Phase 6: Application and Backend Integration

The mobile application was designed to provide user-side emergency activation.

Firebase was incorporated into the backend infrastructure to support the exchange and storage of emergency information.

### Phase 7: Dashboard Development

The authority-side interface was designed to display emergency reports and their associated details.

Incident status categorization was incorporated to support organized monitoring.

### Phase 8: Integration and Testing

The hardware, application, and dashboard components were brought together to evaluate the emergency alert workflow.

The primary focus was on checking the SOS activation process, information collection, location handling, data transmission, and dashboard display.

## 12. Design Decisions and Technical Thinking

An important part of RESQNOW was deciding how to make the emergency reporting process more accessible and practical.

### Why provide two SOS activation methods?

Relying exclusively on a mobile application could limit accessibility in certain emergency situations.

Introducing an IoT-based physical device provides an alternative activation mechanism.

This creates flexibility in how emergency alerts can be initiated.

### Why use GPS?

Manually communicating an exact location may be difficult during an emergency.

GPS integration allows the system to obtain geographical coordinates and associate them with the emergency report.

### Why use ESP32?

The ESP32 provides a programmable microcontroller platform for integrating physical inputs, GPS functionality, and communication capabilities.

It serves as the central controller for the hardware-based alert mechanism.

### Why use Firebase?

The system requires a backend infrastructure to handle emergency information generated by different components.

Firebase was incorporated to support data storage and communication between the system components.

### Why develop a centralized dashboard?

Receiving emergency information is only one part of the process.

Authorities also need a way to view incoming reports and track their progress.

The dashboard provides a centralized interface for incident visibility and status management.

### Why refine the original drone-based concept?

The original drone-assisted concept involved additional hardware, integration, and implementation requirements.

The team therefore reconsidered the approach and prioritized a more feasible implementation that retained the central objective of rapid emergency communication.

This allowed the project to focus on building a functional mobile and IoT-based emergency reporting system.

## 13. Challenges and Considerations

Developing an integrated hardware and software solution involves several technical considerations.

Some of the important areas addressed during the project included:

- **Hardware Integration:** Coordinating the ESP32 with GPS and other connected components.
- **Location Accuracy:** Obtaining useful geographical coordinates for emergency reporting.
- **Communication:** Ensuring that information generated by the application and hardware can reach the backend.
- **System Integration:** Connecting different components into a unified workflow.
- **Accidental Activation:** Introducing a countdown mechanism to allow cancellation of unintended SOS triggers.
- **Feasibility:** Refining the original concept to match available hardware, resources, and implementation constraints.

## 14. Testing and Validation

The system can be evaluated through the following functional testing scenarios:

| Test Scenario | Expected Result |
|---|---|
| Mobile SOS activation | Emergency alert is generated |
| Hardware SOS activation | Physical trigger initiates the alert process |
| Countdown cancellation | Alert is cancelled before activation |
| GPS data capture | Geographical coordinates are obtained |
| User information handling | Relevant registered details are associated with the alert |
| Backend communication | Emergency information reaches the backend |
| Dashboard monitoring | Incoming alerts are displayed |
| Status management | Incidents can be categorized by status |

These scenarios provide a structured approach to validating the major components of RESQNOW.

## 15. Applications and Potential Impact

RESQNOW explores potential applications in several areas:

- **Personal Safety:** Providing an additional mechanism for reporting emergencies.
- **Educational Institutions:** Exploring emergency alert systems within campuses.
- **Public Spaces:** Supporting structured emergency reporting.
- **Disaster Management:** Providing a mechanism for sharing incident information.
- **Remote Locations:** Exploring hardware-based emergency activation where mobile application access may be inconvenient.

The broader objective is to reduce communication barriers and make essential emergency information more accessible to responders.

## 16. Limitations

RESQNOW is a prototype and should not be considered a replacement for official emergency services.

Some practical limitations and considerations include:

- GPS accuracy can vary depending on environmental conditions.
- Internet connectivity may affect data transmission.
- Hardware operation depends on power availability and component reliability.
- The availability of an alert on the dashboard does not guarantee that an authority has received or acted upon it.
- Real-world deployment would require security testing, privacy safeguards, reliable infrastructure, and integration with authorized emergency response services.

## 17. Future Enhancements

RESQNOW provides a foundation that can be extended through additional features and integrations.

Potential enhancements include:

1. **Drone Integration:** Reintroducing the original drone-assisted concept to explore aerial situational awareness and emergency support.
2. **Live Location Updates:** Supporting continuous location tracking during an active emergency.
3. **Automated Notifications:** Sending alerts to designated emergency contacts.
4. **Advanced Sensor Integration:** Exploring automated detection of specific emergency conditions.
5. **Improved Dashboard Analytics:** Adding incident summaries, geographical visualization, and reporting.
6. **Offline Alert Mechanisms:** Exploring alternative communication methods for areas with limited internet connectivity.
7. **Authority Integration:** Exploring secure integration with authorized emergency response organizations.
8. **Enhanced Security:** Introducing stronger authentication, access control, and protection of sensitive user information.

## 18. Learning Outcomes

Working on RESQNOW provided practical exposure to several areas of technology and project development.

- Understanding how IoT hardware can address real-world problems.
- Working with ESP32 microcontrollers and Arduino IDE.
- Exploring GPS-based location tracking.
- Understanding the integration of hardware and software components.
- Working with Firebase for backend communication and data handling.
- Understanding the importance of system architecture and modular design.
- Evaluating technical feasibility and refining an initial project concept.
- Approaching problem-solving from both technical and practical perspectives.
- Presenting a technology-based solution in a research and innovation setting.

## 19. Conclusion

RESQNOW represents an attempt to address emergency communication challenges through the integration of mobile technology, IoT hardware, GPS functionality, and centralized monitoring.

By providing multiple methods of SOS activation and organizing emergency information in a structured manner, the system aims to improve accessibility, information flow, and incident monitoring.

The journey from the initial drone-assisted concept to the implemented mobile and IoT-based approach also highlights the importance of feasibility analysis, adaptability, and practical problem-solving during technology development.

Ultimately, RESQNOW demonstrates how connected technologies can be explored to address meaningful real-world challenges and contribute towards more efficient emergency response systems.

---

## Project Information

| Detail | Description |
|---|---|
| Project Name | RESQNOW |
| Project Category | IoT and Emergency Response |
| Domain | Internet of Things, Public Safety, Emergency Management |
| Microcontroller | ESP32 |
| Programming Environment | Arduino IDE |
| Hardware Technology | GPS and IoT |
| Backend | Firebase |
| Application | Mobile Application |
| Monitoring Interface | Authority / Control Dashboard |
| Project Type | Academic Innovation Project |
| Research Platform | Aavishkar – University of Mumbai |

## Acknowledgement

RESQNOW was developed as an academic innovation project and presented at **Aavishkar – the Research & Innovation Convention organised by the University of Mumbai**.

The experience provided an opportunity to explore a real-world problem, develop a technology-based solution, and understand the importance of research, innovation, and practical implementation.

<img width="1080" height="1080" alt="ResQnow Poster" src="https://github.com/user-attachments/assets/69d8285d-abef-44d8-acee-b14f6bd1ed9d" />


---

**Note:** RESQNOW is an academic prototype intended for demonstration and further development. It has not been established as a certified emergency response service.
