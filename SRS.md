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
| Primary Actor    | Doctor     |
| Secondary Actor  | N/A         |
| Precondition     | N/A         |
| Main Flow        | 1. Doctor accesses the Sign Up page<br>2. Doctor enters their personal information and selects a username and password<br>3. System verifies the information and creates the new account |
| Postcondition    | Doctor has a new account and can log in to the Appointments Booking System |
| Alternative Flow | 1. Doctor enters invalid information and receives an error message<br>2. Doctor decides not to complete the sign up process |

| | Description |
|------------------|-------------|
| ID               | 02        |
| Name | Login  |
| Brief Description| Doctor accesses their account |
| Primary Actor    | Doctor     |
| Secondary Actor  | N/A         |
| Precondition     | Doctor has a valid account |
| Main Flow        | 1. Doctor accesses the Log In page<br>2. Doctor enters their username and password<br>3. System verifies the information and grants access to the account |
| Postcondition    | Doctor has logged in and can use the Appointments Booking System |
| Alternative Flow | 1. Doctor enters invalid information and receives an error message<br>2. Doctor decides not to complete the log in process |


|  | Description |
|------------------|-------------|
| ID               | 03        |
| Name | View Appointments  |
| Brief Description| Doctor views the details of a an appointment |
| Primary Actor    | Doctor     |
| Secondary Actor  | N/A         |
| Precondition     | Doctor has logged into the Appointments Booking System  |
| Main Flow        | 1. Doctor accesses the list of their past/upcoming appointments<br>2. Doctor selects a specific appointment and views its details |
| Postcondition    | Doctor views the details of the selected appointment |
| Alternative Flow | 1. Doctor decides not to view the appointment details |


| | Description |
|------------------|-------------|
| ID               | 04      |
| Name |  Cancel Appointment   |
| Brief Description|  Doctor cancels a reserved appointment |
| Primary Actor    | Doctor     |
| Secondary Actor  | Patient        |
| Precondition     | Doctor has logged in into the Appointment Booking System and has been reserved for an appointment |
| Main Flow        | 1. Doctor accesses the list of their upcoming appointments<br>2. Doctor selects a specific appointment that the doctor wants to cancel <br>3. Notification message to verify if the doctor is sure about the cancelation. <br>4. Doctor presses on yes.  |
| Postcondition    | Appointment is removed from the patient's calendar and is available for other patients to reserve |
| Alternative Flow | 1. Doctor decides not to cancel the appointment |

###  Patient's Specification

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
| Name | View Available Appointments  |
| Brief Description| Patient views the details of a specific appointment |
| Primary Actor    | Patient     |
| Secondary Actor  | N/A         |
| Precondition     | Patient is logged in to the Appointments Booking System and has at least one appointment |
| Main Flow        | 1. Patient accesses the list of their appointments<br>2. Patient selects a specific appointment and views its details |
| Postcondition    | Patient views the details of the selected appointment |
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
## 1. User Authentication
### 1.1 Sign Up
#### 1.1.1 Users should be able to enter their email address.
#### 1.1.2 Users should be able to enter their password.
#### 1.1.3 Users should be able to confirm their password.
#### 1.1.4 Users should be able to submit the sign-up form.


### 1.2 Log In
#### 1.2.1 Users should be able to enter their email address.
#### 1.2.2 Users should be able to enter their password.
#### 1.2.3 Users should be able to submit the login form.


## 2. Doctor Selection (Patient Side)
### 2.1 Choose Doctor
#### 2.1.1 Patient should be able to view a list of available doctors.
#### 2.1.2 Patient should be able to select a doctor for reserving an appointment.

## 3. Appointment Management (Patient Side)
### 3.1 View Available Appointments
#### 3.1.1 Patient should be able to view available appointment slots for a selected doctor.

### 3.2 Reserve Appointment (Patient Side)
#### 3.2.1 Patient should be able to select an available appointment slot.
#### 3.2.2 Patient should be able to confirm the reservation of the selected slot.

###  3.3 Cancel Appointment (Doctor Side)
#### 3.3.1 Doctors should be able to view their appointments.
#### 3.3.2 Doctors should be able to select an appointment to cancel.
#### 3.3.3 Doctors should be able to confirm the cancellation of the selected appointment.

### 3.4 View Appointments (Doctor Side)
#### 3.4.1 Doctors should be able to view a list of their past and upcoming appointments.
#### 3.4.2 Doctors should be able to filter appointments by date and status (upcoming, past).

## 4. Calendar Management (Doctor Side)
### 4.1 Create Calendar
#### 4.1.1 Doctors should be able to create and manage their availability calendar.
#### 4.1.2 Doctors should be able to add available slots to their calendar.
#### 4.1.3 Doctors should be able to remove or edit existing slots.
#### 4.1.4 Doctors should be able to view appointments booked in their available slots.




# Quality Attributes:
## Availability
### 1. Uptime
####  1. The system should achieve an uptime of 99.9% over any given month, excluding scheduled maintenance periods.

###  2. Scheduled Maintenance
#### 1. Scheduled maintenance windows should be predefined and communicated to users at least 48 hours in advance.
#### 2. Scheduled maintenance should not exceed 4 hours per month.
#### 3. Maintenance should be scheduled during off-peak hours to minimize user impact.

## Performance
###  1. Response Time
#### 1. The system should respond to user actions (e.g., login, appointment booking) within 2 seconds.
#### 2. Page load times for all major pages should be under 3 seconds under normal load conditions.

###  2. Throughput
#### 1. The system should be able to handle 1000 concurrent users without performance degradation.
#### 2. The system should support a minimum of 500 appointment bookings per minute.


# System Constrains:
## ISO 22301:
#### provides requirements for establishing, implementing, maintaining, and continually improving a business continuity management system (BCMS). Availability of critical processes and resources is a fundamental aspect of business continuity planning, and ISO 22301 addresses this within the broader context of organizational resilience.

## ISO/IEC 20000:
#### Information technology - Service management: This standard specifies requirements for an organization to establish, implement, maintain, and continually improve an IT service management system. Availability management is one of the key processes defined within this standard, focusing on ensuring that IT services are available when needed to meet business requirements.




