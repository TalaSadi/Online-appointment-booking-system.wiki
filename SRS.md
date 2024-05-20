# Online Appointment Booking System
# Table Of Contents:
[Introduction](#Introduction )

[Stakeholders Information](#Stakeholders-Information)

[Context](#Context )

[Use Case Diagrams and Specifications](#Use-Case-Diagram )

[Functional Requirements](#Functional-Requirements )

[Quality Attributes](#Quality-Attributes )

[System Constrains](#System-Constrains )


# Introduction
The Online Appointment Booking System is a mobile application designed to streamline the process of scheduling appointments between doctors and patients. This system aims to provide a convenient and efficient platform for users to manage their appointments, reducing manual efforts and enhancing accessibility. 



#  Stakeholders Information
* Doctors: professionals offering medical services or consultations. 
* Patients: Individuals seeking medical services or consultations.


# Context Diagram
[![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/contexttt.png)](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/updated%20use%20case.png)

# Use Case Diagram
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/useCaseLastUpdate.png)
# Use Case Specification
### Doctor's Specification
|  | Description |
|------------------|-------------|
| ID               | 01        |
| Name | Sign Up |
| Brief Description| Doctors creates a new account |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | N/A         |
| Main Flow        | 1. Patient accesses the Sign Up page<br>2. Patient enters personal information and selects a username and password<br>3. System verifies the information and creates the new account |
| Postcondition    | Patient has a new account and can log in to the Appointments Booking System |
| Alternative Flow | 1. Patient enters invalid information and receives an error message<br>2. Patient decides not to complete the sign up process |

| | Description |
|------------------|-------------|
| ID               | 02        |
| Name | Login  |
| Brief Description| Patient accesses their account |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient has a valid account |
| Main Flow        | 1. Patient accesses the Log In page<br>2. Patient enters their username and password<br>3. System verifies the information and grants access to the account |
| Postcondition    | Patient is logged in and can use the Appointments Booking System |
| Alternative Flow | 1. Patient enters invalid information and receives an error message<br>2. Patient decides not to complete the log in process |

| | Description |
|------------------|-------------|
| ID               | 03       |
| Name | Choose Doctor   |
| Brief Description| Patient selects a doctor for an appointment |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient is logged in to the Appointments Booking System |
| Main Flow        | 1. Patient accesses the list of available doctors<br>2. Patient selects a doctor and views their available appointments |
| Postcondition    | Patient has selected a doctor and can reserve an appointment |
| Alternative Flow | 1. Patient decides not to select a doctor |

|  | Description |
|------------------|-------------|
| ID               | 04        |
| Name | View Appointment  |
| Brief Description| Patient views the details of a specific appointment |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient is logged in to the Appointments Booking System and has at least one appointment |
| Main Flow        | 1. Patient accesses the list of their appointments<br>2. Patient selects a specific appointment and views its details |
| Postcondition    | Patient has viewed the details of the selected appointment |
| Alternative Flow | 1. Patient decides not to view the appointment details |

| | Description |
|------------------|-------------|
| ID               | 05       |
| Name | Reserve Appointment  |
| Brief Description| Patient reserves a specific appointment time with a doctor |
| Primary Actor    | Patient     |
| Secondary Actor  | Doctor        |
| Precondition     | Patient has logged in to the Appointments Booking System and has selected a doctor |
| Main Flow        | 1. Patient views the available appointments for the selected doctor<br>2. Patient selects a specific appointment time and reserves it |
| Postcondition    | Patient has reserved the selected appointment time and it is visible in their calendar |
| Alternative Flow | 1. Patient decides not to reserve the appointment time |



| | Description |
|------------------|-------------|
| ID               | 06       |
| Name |  Cancel Appointment   |
| Brief Description|  Doctor cancels a reserved appointment |
| Primary Actor    | Doctor     |
| Secondary Actor  | N/A        |
| Precondition     | Doctor has logged in into the Appointment Booking System and has been reserved for an appointment |
| Main Flow        | 1. Doctor accesses the list of their upcoming appointments<br>2. Doctor selects a specific appointment that the doctor wants to cancel <br>3. Notification message to verify if the doctor is sure about the cancelation. <br>4. Doctor presses on yes.  |
| Postcondition    | Appointment is removed from the patient's calendar and is available for other patients to reserve |
| Alternative Flow | 1. Doctor decides not to cancel the appointment |

## Patient's Specification

|  | Description |
|------------------|-------------|
| ID               | 01        |
| Name | Sign Up |
| Brief Description| Patient creates a new account |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | N/A         |
| Main Flow        | 1. Patient accesses the Sign Up page<br>2. Patient enters personal information and selects a username and password<br>3. System verifies the information and creates the new account |
| Postcondition    | Patient has a new account and can log in to the Appointments Booking System |
| Alternative Flow | 1. Patient enters invalid information and receives an error message<br>2. Patient decides not to complete the sign up process |

| | Description |
|------------------|-------------|
| ID               | 02        |
| Name | Login  |
| Brief Description| Patient accesses their account |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient has a valid account |
| Main Flow        | 1. Patient accesses the Log In page<br>2. Patient enters their username and password<br>3. System verifies the information and grants access to the account |
| Postcondition    | Patient is logged in and can use the Appointments Booking System |
| Alternative Flow | 1. Patient enters invalid information and receives an error message<br>2. Patient decides not to complete the log in process |

| | Description |
|------------------|-------------|
| ID               | 03       |
| Name | Choose Doctor   |
| Brief Description| Patient selects a doctor for an appointment |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient is logged in to the Appointments Booking System |
| Main Flow        | 1. Patient accesses the list of available doctors<br>2. Patient selects a doctor and views their available appointments |
| Postcondition    | Patient has selected a doctor and can reserve an appointment |
| Alternative Flow | 1. Patient decides not to select a doctor |

|  | Description |
|------------------|-------------|
| ID               | 04        |
| Name | View Available Appointment  |
| Brief Description| Patient views the details of a specific appointment |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient is logged in to the Appointments Booking System and has at least one appointment |
| Main Flow        | 1. Patient accesses the list of their appointments<br>2. Patient selects a specific appointment and views its details |
| Postcondition    | Patient has viewed the details of the selected appointment |
| Alternative Flow | 1. Patient decides not to view the appointment details |

| | Description |
|------------------|-------------|
| ID               | 05       |
| Name | Reserve Appointment  |
| Brief Description| Patient reserves a specific appointment time with a doctor |
| Primary Actor    | Patient     |
| Secondary Actor  | Doctor        |
| Precondition     | Patient has logged in to the Appointments Booking System and has selected a doctor |
| Main Flow        | 1. Patient views the available appointments for the selected doctor<br>2. Patient selects a specific appointment time and reserves it |
| Postcondition    | Patient has reserved the selected appointment time and it is visible in their calendar |
| Alternative Flow | 1. Patient decides not to reserve the appointment time |



#  Functional Requirements
### 1. User Registration and Authentication
 1. Registration:
     * Users can register for an account by providing necessary details such as name, 
       email, and password.
      * Registration forms should include validation for required fields and email format.
2. Authentication:
     * Users must be able to log in to the system using their registered email and password.
     * Passwords must be securely hashed and stored in the database.
     * Forgot password functionality should allow users to reset their passwords via 
      email verification.
### 2.  Appointment Management
1. Search for doctor
     * patients should be able to search for doctors based on various criteria 
2. View Availability
     * patients should be able to view the availability schedule of doctors.
      *doctors should be able to set their availability schedules.
3. Book Appointment
    * patients should be able to book appointments with available doctors by selecting a suitable time slot.
    * doctors should receive notification of appointment requests and be able to accept or reject them
4. Cancel/Reschedule Appointment
   *  patients should have the option to cancel or reschedule appointments within a specified timeframe.
   *doctors should be notified of appointment cancellations or rescheduling requests.
5. Appointment History
   * Both patients and doctors should be able to view their past and upcoming appointments.
### 3.Notification System

1. In-App Notifications:
     * patients should receive in-app notifications for real-time updates on appointment status changes, new messages, etc.

# Quality Attributes:
**Availability**
 ensures that customers can access the booking system whenever they need to schedule appointments. In today's fast-paced world, customers expect round-the-clock access to services, and any downtime or unavailability can lead to frustration and loss of business.

# System Constrains:
**ISO 22301:**
provides requirements for establishing, implementing, maintaining, and continually improving a business continuity management system (BCMS). Availability of critical processes and resources is a fundamental aspect of business continuity planning, and ISO 22301 addresses this within the broader context of organizational resilience.

**ISO/IEC 20000:**
Information technology - Service management: This standard specifies requirements for an organization to establish, implement, maintain, and continually improve an IT service management system. Availability management is one of the key processes defined within this standard, focusing on ensuring that IT services are available when needed to meet business requirements.




