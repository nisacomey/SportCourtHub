
# SportCourtHub
## Campus Sports Court and Equipment Booking System

### 1. Group Members

| No. | Name | Matric Number |
|---|---|---|
| 1. |ASNIMAA SURUURI BINTI MD TAJUDIN |2320288 |
| 2. | NUR NISA SYA'IRAH BINTI SUBKI LATIF |2424880 |
| 3. | RAHMAH ZAHRA URFA |2411820 |

### 2. Introduction

Sports and recreational activities play an important role in promoting a healthy and active lifestyle among university students. At International Islamic University Malaysia (IIUM), students participate in various sports activities, such as badminton, swimming, archery, volley ball and futsal. However, managing sports court reservations can be challenging when students have to check court availability and arrange bookings manually.

A web-based sports court and equipment booking system called SportCourtHub is suggested as a solution to this problem, especially for IIUM students. The Laravel framework will be used in the development of the system, which will give students an easy way to see the sporting facilities that are available, verify booking information, and make online bookings.

In addition, SportCourtHub will allow administrators to manage sports courts, equipment, and student bookings efficiently. Through this system, the booking process can become more organised, accessible, and convenient for the IIUM community.

### 3. Problem Statement

Currently, managing sports court reservations can be challenging for university students, especially when information about court availability is not easily accessible. Students may need to contact the relevant person or check manually to find out whether a sports court is available.

There are several problems that SportCourtHub aims to address:

1. Difficulty Checking Court Availability

Students may face difficulties in checking available sports courts and time slots before making a reservation. This can make the booking process less convenient and time-consuming.

2. Manual Booking Process

A manual booking process may require students to communicate with administrators to arrange their reservations. This can cause delays and make the booking process less efficient.

3. Difficulty Managing Booking Records

Without a centralised booking system, managing student reservations, updating booking details, and tracking booking status may become challenging for administrators.

Consequently, it is suggested that SportCourtHub offer a centralized web platform that facilitates sports court reservations and aids administrators in more effectively managing booking data.

### 4. Project Objectives

The objectives of developing SportCourtHub are:

1. To develop a web-based sports court and equipment booking system using the Laravel framework specifically for IIUM students.

2. To provide information about available sports courts, equipment, and time slots easily accessible to students.

3. To enable students to make, view, update, and cancel their sports court and equipment reservations online.

4. To give administrators a productive platform for handling student reservations, equipment details, and sports court information.

5. To improve the overall booking process by providing a more organised, convenient, and accessible reservation system for the IIUM community.

### 5. Features and Functionalities



### 6. Entity Relationship Diagram (ERD)



### 7. Sequence Diagram
The sequence diagram below illustrate how an IIUM student interacts with **SportCourtHub* when submitting a court booking through the Laravel Model-View-Controller (MVC) flow (Route -> Controller -> Model/Database -> Blade View).
![Sequence Diagram](sequence-diagram.png)

### 8. References
- Laravel. (2026). *Laravel documentation*. https://laravel.com/docs
- Otwell, T. (2026). *Laravel: The PHP framework for web artisans*. https://laravel.com


### 9. Mock-up Design
1. **Login & Registration Page**
   Allows students to sign in using their IIUM email and password before making reservations.
   ![Login Mock-up](1-login.png)

2. **Sports Courts & Equipment Page**
   Displays available courts (such as Badminton Court A and Futsal Court 1) and sports equipment with quick booking buttons.
   ![Courts List Mock-up](2-courts.png)

3. **Court Reservation Form Page**
   Enables students to choose a court or equipment item, select a date and time slot, and confirm a booking.
   ![Booking Form Mock-up](3-booking-form.png)

4. **My Bookings Management Page**
   Displays existing bookings with options to edit or cancel a reservation.
   ![My Bookings Mock-up](4-my-bookings.png)
