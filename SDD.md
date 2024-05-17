#  Introduction
  * purpose
  * scope

# System Architecture
  * Component Diagram

    **Layered Architecture that achieves Availability and Performance**
![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/WhatsApp%20Image%202024-05-16%20at%204.12.36%20PM.jpeg)

  * Class Diagram
  * Sequence Diagram:

![](https://github.com/TalaSadi/Online-appointment-booking-system/blob/main/seq2.PNG)


# Design Patterns and principles
To achieve availability, we'll implement a **redundant spare** pattern to ensure that if one component fails, an immediate backup is available, minimizing downtime and ensuring continuity of operations. We'll utilize a cold spare for our system due to its lower cost.

Spare (cold spare). Cold sparing refers to a configuration in which redundant spares remain out of service until a failover occurs, at which point a power-on-reset procedure is initiated on the redundant spare prior to its being placed in service.


 # Data Design
  * ERD

#  User Interface Design
  * Wireframes
<img width="608" alt="Screenshot 2024-05-17 at 4 37 53 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/297decc8-59e2-4cc9-9f09-cd17764f3045"> 
<img width="608" alt="Screenshot 2024-05-17 at 4 38 13 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/3ad33f55-ca20-4388-9a88-8f2ece185d0d">
<img width="608" alt="Screenshot 2024-05-17 at 4 38 30 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/59b4827b-a542-4d2f-91af-58b4454c924b">
<img width="608" alt="Screenshot 2024-05-17 at 4 38 39 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/34aabebe-1e78-4ceb-94aa-7cb56bf4eca5">
<img width="608" alt="Screenshot 2024-05-17 at 4 38 47 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/adadff2b-1869-47fa-91fe-75055886d0ac">
<img width="608" alt="Screenshot 2024-05-17 at 4 39 13 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/e70ab1d7-8232-4ff3-9a15-5fd8e9974fbe">
<img width="608" alt="Screenshot 2024-05-17 at 4 39 28 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/44e0d749-563f-4bdd-ae57-4e3e69b854f6">
<img width="485" alt="Screenshot 2024-05-17 at 4 39 39 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/57921161-4c32-4e5e-84e4-b97c994ea716">
<img width="578" alt="Screenshot 2024-05-17 at 4 39 52 PM" src="https://github.com/TalaSadi/Online-appointment-booking-system/assets/163130791/b8fcd421-664c-4c02-bd34-4a2e4a760f10">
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

 **Examples**

 **Status and Errors**

 **Authentication**

 **HTTP Requests**

 **Quotas and Limit Requests**