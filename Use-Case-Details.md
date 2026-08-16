# Use Case Details

## 1. Register Account

**Actor:** Customer / Vehicle Owner / Driver

### Scenario
1. User opens the registration page.
2. User enters the required personal information.
3. User selects a role: Customer, Vehicle Owner, or Driver.
4. User submits the registration form.
5. System validates the provided information.
6. System checks whether the email or username already exists.
7. System creates the user account.
8. System displays a successful registration message.

### Exception
1. Required information is missing.
2. User enters invalid information.
3. Email or username already exists.
4. Database error occurs.

### Precondition
1. User is not logged into the system.
2. Registration page is accessible.
3. User has a device with internet connectivity.
4. User can interact with the website.

### Post Condition
1. **Successful:** A new user account is created successfully.
2. **Unsuccessful:** Due to invalid information or server/database error, the account cannot be created and an error message is displayed.
3. **Exception:** User remains on the registration page if possible.

---

## 2. Login

**Actor:** Admin / Customer / Vehicle Owner / Driver

### Scenario
1. User opens the login page.
2. User enters email or username.
3. User enters password.
4. User selects the appropriate role.
5. System validates the login credentials.
6. System authenticates the user.
7. System creates the appropriate session.
8. User is redirected to the relevant dashboard.

### Exception
1. Invalid email or username.
2. Invalid password.
3. Invalid role.
4. User account does not exist.
5. Database or server error occurs.

### Precondition
1. User has a registered account.
2. User has a device with internet connectivity.
3. User can access the login page.
4. User knows the correct login credentials.

### Post Condition
1. **Successful:** User is successfully authenticated and redirected to the appropriate dashboard.
2. **Unsuccessful:** Due to invalid credentials or server error, user cannot log in and an error message is displayed.
3. **Exception:** User remains on the login page if possible.

---

## 3. Browse Vehicles

**Actor:** Customer

### Scenario
1. Customer opens the vehicle browsing page.
2. System retrieves available vehicle records.
3. System displays vehicle name, type, price, location and availability.
4. Customer views the available vehicles.
5. Customer can select a vehicle to view its details.

### Exception
1. No vehicles are currently available.
2. Vehicle information cannot be retrieved.
3. Database or server error occurs.

### Precondition
1. Customer has a device with internet connectivity.
2. Vehicle records exist in the system.
3. Vehicle browsing page is accessible.

### Post Condition
1. **Successful:** Customer can view available vehicle information.
2. **Unsuccessful:** Due to server or database error, vehicles cannot be displayed and an error message is shown.
3. **Exception:** Customer remains on the vehicle page if possible.

---

## 4. Search Vehicles

**Actor:** Customer

### Scenario
1. Customer opens the vehicle search page.
2. Customer enters a vehicle type if required.
3. Customer enters a minimum price if required.
4. Customer enters a maximum price if required.
5. Customer enters a location if required.
6. System applies the selected search filters.
7. System retrieves matching vehicles.
8. System displays the matching vehicle results.

### Exception
1. Invalid filter information is entered.
2. No matching vehicles are found.
3. Database or server error occurs.

### Precondition
1. Customer has a device with internet connectivity.
2. Customer can access the vehicle search page.
3. Vehicle records exist in the system.

### Post Condition
1. **Successful:** Customer can search and view matching vehicles successfully.
2. **Unsuccessful:** Due to invalid information, no matching vehicles, or server error, the search cannot provide the expected result.
3. **Exception:** Customer remains on the search page if possible.

---

## 5. Compare Vehicles

**Actor:** Customer

### Scenario
1. Customer opens the vehicle comparison page.
2. Customer selects the vehicles to compare.
3. System retrieves information for the selected vehicles.
4. System displays the selected vehicles.
5. Customer compares vehicle information such as type, price, location and availability.

### Exception
1. Selected vehicle does not exist.
2. Insufficient vehicles are selected for comparison.
3. Database or server error occurs.

### Precondition
1. Customer has a device with internet connectivity.
2. Vehicle records exist in the system.
3. Customer can access the comparison page.

### Post Condition
1. **Successful:** Customer can compare the selected vehicles successfully.
2. **Unsuccessful:** Due to invalid selection or server error, vehicles cannot be compared.
3. **Exception:** Customer remains on the comparison page if possible.

---

## 6. Book Vehicle

**Actor:** Customer

### Scenario
1. Customer selects an available vehicle.
2. Customer selects the rental start date.
3. Customer selects the rental end date.
4. System checks vehicle availability.
5. System checks for conflicting bookings.
6. System calculates the total rental price.
7. Customer reviews the booking information.
8. Customer confirms the booking.
9. System creates the booking record.

### Exception
1. Selected vehicle is unavailable.
2. Selected dates conflict with an existing booking.
3. Invalid rental dates are entered.
4. Database or server error occurs.

### Precondition
1. Customer is registered.
2. Customer is logged into the system.
3. Vehicle exists in the system.
4. Vehicle is available for the requested rental period.
5. Customer has selected valid rental dates.

### Post Condition
1. **Successful:** Customer successfully creates a vehicle booking.
2. **Unsuccessful:** Due to vehicle unavailability, conflicting dates, invalid information, or server error, the booking cannot be created.
3. **Exception:** Customer remains on the booking page if possible.

---

## 7. Make Payment

**Actor:** Customer

### Scenario
1. Customer opens the payment page for a valid booking.
2. System displays booking and payment information.
3. Customer selects a payment method.
4. Customer enters the required payment information.
5. Customer submits the payment.
6. System processes and records the payment status.
7. System displays payment confirmation.

### Exception
1. Invalid payment information is entered.
2. Payment fails.
3. Booking is invalid.
4. Payment service or server error occurs.

### Precondition
1. Customer is registered.
2. Customer is logged into the system.
3. Customer has a valid booking.
4. Customer has valid payment information.

### Post Condition
1. **Successful:** Payment is successfully processed and the payment status is updated.
2. **Unsuccessful:** Due to invalid payment information or payment failure, the payment cannot be completed and an error message is displayed.
3. **Exception:** Customer remains on the payment page if possible.

---

## 8. View Customer Bookings

**Actor:** Customer

### Scenario
1. Customer opens the bookings page.
2. System retrieves bookings belonging to the logged-in customer.
3. System displays booking information.
4. Customer can view booking status.
5. Customer can view vehicle and rental dates.
6. Customer can open individual booking details.

### Exception
1. Customer has no bookings.
2. Booking information cannot be retrieved.
3. Database or server error occurs.

### Precondition
1. Customer is registered.
2. Customer is logged into the system.
3. Customer has access to the bookings page.

### Post Condition
1. **Successful:** Customer can view their booking information.
2. **Unsuccessful:** Due to server or database error, booking information cannot be displayed.
3. **Exception:** Customer remains on the bookings page if possible.

---

## 9. Add Review

**Actor:** Customer

### Scenario
1. Customer opens an eligible completed booking.
2. Customer selects the review option.
3. Customer enters a rating.
4. Customer enters review text.
5. System validates the review information.
6. System stores the review.
7. System displays a successful review message.

### Exception
1. Invalid rating is entered.
2. Customer is not eligible to review the booking.
3. Booking does not exist.
4. Database or server error occurs.

### Precondition
1. Customer is registered.
2. Customer is logged into the system.
3. Customer has an eligible booking.
4. Customer has completed the relevant rental.

### Post Condition
1. **Successful:** Customer can successfully submit a review.
2. **Unsuccessful:** Due to invalid information or server error, the review cannot be submitted.
3. **Exception:** Customer remains on the review page if possible.

---

## 10. Add Vehicle

**Actor:** Vehicle Owner

### Scenario
1. Vehicle Owner opens the Add Vehicle page.
2. Owner enters vehicle information.
3. Owner provides vehicle type, price, location and other required details.
4. Owner uploads a vehicle image if required.
5. Owner submits the vehicle form.
6. System validates the submitted information.
7. System stores the vehicle information.
8. System submits the vehicle for administrator approval.

### Exception
1. Required vehicle information is missing.
2. Invalid information is entered.
3. Invalid vehicle image or file is uploaded.
4. Database or server error occurs.

### Precondition
1. Vehicle Owner is registered.
2. Vehicle Owner is logged into the system.
3. Owner has permission to add a vehicle.
4. Owner has the required vehicle information.

### Post Condition
1. **Successful:** Vehicle is successfully added and submitted for approval.
2. **Unsuccessful:** Due to invalid information or server error, the vehicle cannot be added.
3. **Exception:** Owner remains on the Add Vehicle page if possible.

---

## 11. Edit Vehicle

**Actor:** Vehicle Owner

### Scenario
1. Owner opens the vehicle management page.
2. Owner selects one of their vehicles.
3. System displays the vehicle information.
4. Owner edits the required vehicle information.
5. Owner submits the changes.
6. System validates the updated information.
7. System updates the vehicle record.
8. System displays a confirmation message.

### Exception
1. Selected vehicle does not exist.
2. Vehicle does not belong to the owner.
3. Owner does not have permission.
4. Invalid information is entered.
5. Database or server error occurs.

### Precondition
1. Vehicle Owner is registered.
2. Vehicle Owner is logged into the system.
3. Vehicle belongs to the logged-in owner.
4. Vehicle exists in the system.

### Post Condition
1. **Successful:** Vehicle information is successfully updated.
2. **Unsuccessful:** Due to permission, validation, or server error, vehicle information cannot be updated.
3. **Exception:** Owner remains on the vehicle editing page if possible.

---

## 12. Delete Vehicle

**Actor:** Vehicle Owner

### Scenario
1. Owner opens the vehicle management page.
2. Owner selects one of their vehicles.
3. Owner selects the delete option.
4. System validates vehicle ownership.
5. System checks whether the vehicle can be deleted.
6. System removes the vehicle if deletion is allowed.
7. System displays a confirmation message.

### Exception
1. Vehicle does not exist.
2. Vehicle does not belong to the owner.
3. Vehicle has related records and cannot be deleted.
4. Owner does not have permission.
5. Database or server error occurs.

### Precondition
1. Vehicle Owner is registered.
2. Vehicle Owner is logged into the system.
3. Vehicle belongs to the owner.
4. Vehicle exists in the system.

### Post Condition
1. **Successful:** Vehicle is successfully removed from the system.
2. **Unsuccessful:** Due to related records, permission failure, or server error, the vehicle cannot be deleted.
3. **Exception:** Owner remains on the vehicle management page if possible.

---

## 13. Approve Vehicle

**Actor:** Administrator

### Scenario
1. Administrator opens the vehicle approval page.
2. System displays vehicles waiting for approval.
3. Administrator selects a pending vehicle.
4. Administrator reviews the vehicle information.
5. Administrator chooses to approve or reject the vehicle.
6. System updates the vehicle approval status.
7. System displays a confirmation message.

### Exception
1. Vehicle does not exist.
2. Vehicle is no longer pending.
3. Administrator does not have permission.
4. Database or server error occurs.

### Precondition
1. Administrator is registered.
2. Administrator is logged into the system.
3. Administrator has permission to manage vehicle approvals.
4. A pending vehicle exists.

### Post Condition
1. **Successful:** Vehicle approval status is successfully updated.
2. **Unsuccessful:** Due to permission or server error, the vehicle approval status cannot be updated.
3. **Exception:** Administrator remains on the approval page if possible.

---

## 14. Manage Users

**Actor:** Administrator

### Scenario
1. Administrator opens the user management page.
2. System displays registered users.
3. Administrator selects a user or user group.
4. Administrator views user information.
5. Administrator selects an allowed management operation.
6. System validates the administrator's permission.
7. System performs the requested operation.
8. System displays a confirmation message.

### Exception
1. User does not exist.
2. Administrator does not have permission.
3. Invalid management operation is requested.
4. Database or server error occurs.

### Precondition
1. Administrator is registered.
2. Administrator is logged into the system.
3. Administrator has permission to manage users.

### Post Condition
1. **Successful:** Administrator can successfully manage user information.
2. **Unsuccessful:** Due to permission or server error, the requested user management operation cannot be completed.
3. **Exception:** Administrator remains on the user management page if possible.

---

## 15. Assign Driver

**Actor:** Administrator

### Scenario
1. Administrator opens the driver assignment page.
2. Administrator selects a booking.
3. System retrieves suitable available drivers.
4. System displays the available drivers.
5. Administrator selects a driver.
6. System assigns the selected driver to the booking.
7. System displays the assignment confirmation.

### Exception
1. No suitable driver is available.
2. Selected booking does not exist.
3. Selected driver is unavailable.
4. Database or server error occurs.

### Precondition
1. Administrator is registered.
2. Administrator is logged into the system.
3. Administrator has permission to assign drivers.
4. A valid booking exists.
5. Suitable drivers are registered in the system.

### Post Condition
1. **Successful:** Driver is successfully assigned to the selected booking.
2. **Unsuccessful:** Due to driver unavailability or server error, the driver cannot be assigned.
3. **Exception:** Administrator remains on the driver assignment page if possible.

---

## 16. Manage Driver Availability

**Actor:** Driver

### Scenario
1. Driver opens the availability page.
2. Driver selects Available or Unavailable status.
3. System validates the driver's request.
4. System updates the driver availability status.
5. System displays the updated availability.

### Exception
1. Invalid availability status is selected.
2. Driver is not authenticated.
3. Database or server error occurs.

### Precondition
1. Driver is registered.
2. Driver is logged into the system.
3. Driver has access to the availability page.

### Post Condition
1. **Successful:** Driver availability status is successfully updated.
2. **Unsuccessful:** Due to authentication or server error, driver availability cannot be updated.
3. **Exception:** Driver remains on the availability page if possible.

---

## 17. View Driver Earnings

**Actor:** Driver

### Scenario
1. Driver opens the earnings page.
2. System retrieves the driver's completed paid bookings.
3. System calculates the driver's earnings.
4. System calculates the completed trip count.
5. System displays the earnings and trip information.

### Exception
1. No completed paid bookings exist.
2. Earnings information cannot be retrieved.
3. Database or server error occurs.

### Precondition
1. Driver is registered.
2. Driver is logged into the system.
3. Driver has access to the earnings page.

### Post Condition
1. **Successful:** Driver can view earnings and completed trip information.
2. **Unsuccessful:** Due to unavailable data or server error, earnings cannot be displayed.
3. **Exception:** Driver remains on the earnings page if possible.

---

## 18. View Driver Performance

**Actor:** Driver / Administrator

### Scenario
1. Driver or Administrator opens the driver performance page.
2. System retrieves driver booking information.
3. System retrieves driver rating information.
4. System calculates the required performance metrics.
5. System displays the driver performance information.

### Exception
1. No performance records are available.
2. Driver or Administrator does not have permission.
3. Database or server error occurs.

### Precondition
1. Driver exists in the system.
2. Driver is registered.
3. Driver is authenticated where required.
4. Performance information exists in the system.

### Post Condition
1. **Successful:** Driver performance metrics are successfully displayed.
2. **Unsuccessful:** Due to unavailable records or server error, performance information cannot be displayed.
3. **Exception:** User remains on the performance page if possible.

---

## 19. Manage Bookings

**Actor:** Administrator / Customer / Vehicle Owner / Driver

### Scenario
1. Actor opens the relevant booking page.
2. System retrieves bookings authorized for the actor.
3. Actor selects a booking.
4. System displays the booking details.
5. Actor performs an allowed booking operation.
6. System validates the requested operation.
7. System updates the booking information.
8. System displays a confirmation message.

### Exception
1. Booking does not exist.
2. Actor is not authorized to perform the requested action.
3. Invalid booking operation is requested.
4. Database or server error occurs.

### Precondition
1. Actor is registered.
2. Actor is authenticated.
3. Actor has permission to access the relevant booking.
4. Booking exists in the system.

### Post Condition
1. **Successful:** Authorized actor can view or update booking information successfully.
2. **Unsuccessful:** Due to authorization, invalid booking information, or server error, the booking cannot be managed.
3. **Exception:** Actor remains on the booking page if possible.

---

## 20. Generate Reports

**Actor:** Administrator

### Scenario
1. Administrator opens the reports page.
2. System retrieves booking information.
3. System retrieves vehicle information.
4. System retrieves customer information.
5. System retrieves revenue information.
6. System calculates the required report statistics.
7. System generates the requested report.
8. Administrator views the report.

### Exception
1. No data is available for the requested report.
2. Required information cannot be retrieved.
3. Database or server error occurs.

### Precondition
1. Administrator is registered.
2. Administrator is logged into the system.
3. Administrator has permission to generate reports.
4. Required system data exists.

### Post Condition
1. **Successful:** Administrator can successfully generate and view the requested report.
2. **Unsuccessful:** Due to missing data or server/database error, the report cannot be generated and an error message is displayed.
3. **Exception:** Administrator remains on the reports page if possible.