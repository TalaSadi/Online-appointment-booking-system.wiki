#  Introduction
  ### purpose:
The purpose of an online appointment booking system is to facilitate the easy and efficient scheduling of appointments by allowing patients  to book services online, thus improving convenience and accessibility. It aims to enhance the patient  experience, reduce administrative burdens, decrease no-shows through automated reminders, and optimize the overall management of appointments for Doctors . 

  ### scope:
The scope of an online appointment booking system includes streamlining the scheduling process for Doctors  and patients , reducing administrative workload, minimizing no-shows with automated reminders, offering 24/7 accessibility for bookings, and integrating with various calendar and management tools to enhance overall efficiency and customer satisfaction.


# Overview
## Component Diagram
 For the Appointment Booking System, a layered architecture is implemented to ensure performance, security, and availability. The DNS layer directs user requests, while Load Balancers distribute traffic efficiently. The User Interface provides a responsive front-end, with Authentication securing user access. The Business Logic layer processes core functions, and Replicated Databases ensure high availability and data redundancy.
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/WhatsApp%20Image%202024-05-20%20at%206.44.16%20PM.jpeg)

# Components
This class diagram represents the structure of an Appointment Booking System. The `User` class includes attributes like `userId`, `name`, and `email`, and methods for `signUp` and `logIn`. The `Patient` and `Doctor` classes inherit from `User`, with `Patient` having methods for viewing and reserving appointments, and `Doctor` managing appointments through the `Calendar`. The `Appointments` class handles details of individual appointments, while the `Calendar` class manages a doctor's schedule, linking back to `Doctor` and `Appointments`.
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/class.png)

# Interaction
In the sequence diagram for the "Reserve Appointment" use case, the patient begins by logging into the system, which sends an authentication request. Upon successful authentication, the patient chooses a doctor. The system queries the database to retrieve the doctor's information, which is then displayed to the patient. The patient proceeds to reserve an appointment, triggering an update query in the database. Once the database confirms the update, the online booking system notifies the doctor of the new appointment.
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/seq2.PNG)


# Design Patterns and principles
## Availability
* To achieve availability, we'll implement a redundant spare pattern to ensure that if one component fails, an immediate backup is available, minimizing downtime and ensuring continuity of operations. We'll utilize a cold spare for our system due to its lower cost.

* Cold spare pattern will be used, cold sparing refers to a configuration in which redundant spares remain out of service until a failover occurs, at which point a power-on-reset procedure is initiated on the redundant spare prior to its being placed in service.

##  performance
* To enhance performance, we'll implement dynamic load balancing to evenly distribute traffic across multiple servers, ensuring efficient resource usage and preventing bottlenecks. This approach adjusts in real-time to varying traffic loads, optimizing server efficiency and responsiveness for consistent high performance, especially during peak usage.
# Data Design
## Physical ERD
In the ERD (Entity-Relationship Diagram) representing an Appointment Booking System, the **User** entity includes attributes such as userId, name, and email. **Patient** and **Doctor** entities are distinct entities, with **Patient** focusing on viewing and reserving appointments, and **Doctor** managing appointments through the **Calendar** entity. The **Appointments** entity handles details of individual appointments, while the **Calendar** entity tracks a doctor's schedule, linking back to **Doctor** and **Appointments**.
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/ERD.png)
#  User Interface Design
  * Wireframes
<img width="448" alt="Screenshot 2024-05-18 at 10 19 01 AM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/c2fd1c5b-8eee-4343-9ced-1eaf048e72d5">
<img width="488" alt="Screenshot 2024-05-18 at 10 22 08 AM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/b312ba8a-4f65-4075-b40f-b0c7d461547b">
<img width="488" alt="Screenshot 2024-05-18 at 10 29 44 AM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/f912b32a-44f1-4c87-8f65-782d14159f31">

<img width="582" alt="Screenshot 2024-05-17 at 4 40 46 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/9d15f4d9-e7a8-411c-8787-97260c86284b">

* UI components 
    1. ##  **UI for Doctors**

<img width="291" alt="Screenshot 2024-05-01 at 11 48 01 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/f06544c9-d532-4fb2-ac6e-e71e355ef47d">
<img width="291" alt="Screenshot 2024-05-01 at 11 48 08 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/318e4ceb-c3bd-4ef6-9b68-d043f1599f06">

<img width="291" alt="Screenshot 2024-05-01 at 11 10 53 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/31bfc94c-ac08-4241-84fa-d768816c42cb">
<img width="291" alt="Screenshot 2024-05-01 at 11 24 30 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/0917a55b-f460-4303-939a-97d5531b66b9">

<img width="291" alt="Screenshot 2024-05-01 at 11 28 56 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/f2493d42-1ca3-4b4e-b3d7-36d88c7754d9"><img width="291" alt="Screenshot 2024-05-01 at 11 33 55 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/e453740d-620f-4a9d-b3da-7311121880dc">
<img width="291" alt="Screenshot 2024-05-01 at 11 32 53 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/c487c289-6a8d-49cf-8c81-10a4bfc21e0d">
<img width="291" alt="Screenshot 2024-05-01 at 11 33 45 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/6e4ed34f-6804-428e-8411-bafd4b24a1db">
<img width="291" alt="Screenshot 2024-05-01 at 11 34 40 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/5e9953d1-e171-46a3-9c5f-42dd7893b7d8">
<img width="291" alt="Screenshot 2024-05-01 at 11 34 26 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/c551e6a6-ce33-4d08-9025-a76eb8174879">
<img width="291" alt="Screenshot 2024-05-01 at 11 34 06 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/71bbb985-6697-42f8-ab69-2b1cdd09d457">
<img width="291" alt="Screenshot 2024-05-01 at 11 35 01 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/729db458-8017-41ea-b268-44c65d8e4757">
<img width="291" alt="Screenshot 2024-05-01 at 11 35 17 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/a0e4992f-5dfc-4e4c-b9cf-0d9c93b8fae0">








   2. ## **UI for Patients**


<img width="291" alt="Screenshot 2024-05-01 at 11 48 01 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/e077db7f-6ade-41be-9605-02934981887b">
<img width="291" alt="Screenshot 2024-05-01 at 11 48 08 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/cbe6c93f-cfbf-4cdb-bd3d-c030221f046a">

<img width="291" alt="Screenshot 2024-05-01 at 11 10 53 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/99bd3d3c-6cfe-4e7b-a18a-4ab87cdf63df">
<img width="291" alt="Screenshot 2024-05-01 at 11 27 06 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/3249f28d-991a-48bc-961d-c0b419642aad">
<img width="291" alt="Screenshot 2024-05-01 at 11 12 05 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/b9d97ef3-eec5-40ca-86e0-0a27c34579ba">
<img width="291" alt="Screenshot 2024-05-01 at 11 28 56 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/e10761ea-f26d-4071-b69e-5078001b3e90">
<img width="291" alt="Screenshot 2024-05-01 at 11 28 43 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/05f7b0a3-0018-478b-9bd9-c28e86944e8e">
<img width="291" alt="Screenshot 2024-05-01 at 11 30 08 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/0b5f7074-9743-4b98-a84d-5753324f3f94">
<img width="291" alt="Screenshot 2024-05-01 at 11 30 40 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/afb82583-f50d-429e-a1ae-ee60fe427156">
<img width="291" alt="Screenshot 2024-05-01 at 11 31 01 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/88752377-1b0b-42c5-8709-80a14515c4c1">
<img width="291" alt="Screenshot 2024-05-01 at 11 31 57 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/3718c6b5-5f5a-497e-b3e3-20d298b7f8c0">


#  Dependencies
Calendrer API:

The Google Calendar API is a RESTful API that can be accessed through explicit HTTP calls or using the Google Client Libraries. The API exposes most of the features available in the Google Calendar Web interface.

[Google Calendar API](https://developers.google.com/calendar/api/guides/overview)