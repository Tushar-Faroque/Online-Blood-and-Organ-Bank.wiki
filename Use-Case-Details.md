## Title: Order Online Blood Group Test
**Actor:** User

**Scenario:** 
1. User has to register to the website giving necessary information if he/she has not done it before.
2. After placing an order, the system will verify the user’s authenticity using the given NID No. and information.
3. User has to place a fixed date and time for blood collecting through the system.
4 User have to pay some amount of money before the testing after the confirmation and after the
test user has to clear his/her due payment.
5. If the user wants to cancel, he/she have to do it before confirmation.
6. User will get the result via email and text.

**Exception:**
1. Too many server requests are not controllable for the server.
2. The server access rate should not be high.
3. User Input error.
4. Invalid information

**Precondition:**
1. Users can read and write English.
2. Users have devices that support internet service.
3. Users have an internet connection.
4. Users are familiar with web browsing and can interact with the website.
5. User has registered on the system.
6. User has to log into the system to order tests from home.

**Postcondition:**
* Successful: The user can get the confirmation of the order.
* Unsuccessful: User can’t order and showing the error message and ask for try again.
* Exception: Stay on the same page if possible.

## Title: Donate Blood
**Actor:** User

**Scenario:** 

1. User has to register to the website giving necessary information if he/she has not done it before.
2. If blood is given by the user before, he/she has to confirm it was a minimum of 56 days ago during
registering for blood donation.
3. After confirmation the system will advise the user through email or, text to get plenty of sleep the
the night before the donation and eat healthy foods and drink water and other fluids.
4. User has to fix the date and time before coming to the blood bank through the system.
5. If the user is a platelet donor, the system will advise not to take aspirin for two days prior to donating.
6. After the donation, the system will suggest the user have healthy foods and liquids through email
or, text.

**Exception:**
1. Too many server requests are not controllable for the server.
2. Too many users at the same time can cause server traffic.
3. User Input error.

**Precondition:**
1. Users should have an internet connection.
2. Users are familiar with web browsing and can interact with the website.
3. Users should know how to give information.

**Postcondition:**
* Successful: The user can get the result of the confirmation of the sample.
* Unsuccessful: The user can’t get the result and shows the error message and ask for try again.
* Exception: Stay on the same page if possible.

## Title: Ask for Blood
**Actor:** User

**Scenario:** 
1. User has to register to the website giving necessary information if he/she has not done it before.
2. User has the provide authentic prescription/papers for getting the blood.
3. User has to put a request for a required blood group through the system with his/her documents.
4 After confirmation of the request, the system will notify the user via email or, text.
5. System will notify the user when and from where he/she can collect the required blood through
email or, text.

**Exception:**
4. Too many server requests are not controllable for the server.
5. Too many users at the same time can cause server traffic.
6. User Input error.

**Precondition:**
4. Users should have an internet connection.
5. Users are familiar with web browsing and can interact with the website.
6. Users should know how to give information.

**Postcondition:**
* Successful: The user can get the result of the blood match.
* Unsuccessful: The user can’t get the result and shows the error message and ask to try again.
* Exception: Stay on the same page if possible.

## Title: Donate Organ
**Actor:** User

**Scenario:** 

1. User has to register to the website giving necessary information if he/she has not done it before.
2. User has to answer some preliminary questions based on his/her health.
3. After testing this answer, the system will notify the user with an appointment date for the physical
testing through an email or, text.
4. After the physical test, the user will be notified of the donating process by the system.

**Exception:**
7. Too many server requests are not controllable for the server.
8. Too many users at the same time can cause server traffic.
9. User Input error.

**Precondition:**
7. Users should have an internet connection.
8. Users are familiar with web browsing and can interact with the website.
9. Users should know how to give information.

**Postcondition:**
* Successful: The user can get the result of the donation.
* Unsuccessful: The user can’t get the result and shows the error message and ask to try again.
* Exception: Stay on the same page if possible.


## Title: Ask for organ
**Actor:** User

**Scenario:**
1. After Login/Sign in user has to provide authentic prescription/papers for getting the organ.
2. After that if the user puts a request for the required organ through the system with his/her or, the patient’s documents, the system will authenticate this request by contacting the mentioned hospital and doctor.
3. User has to mention his/her or the patient’s blood group for the organ.
4. If the blood group or other details doesn’t match with any of the available organs, the system will notify the user that the organ is not available

**Exception:**
1. Too many server requests are not controllable for the server.
2. The server access rate should not be high.
3. User Input error.
4. Invalid information

**Precondition:**
1. Users should have an internet connection.
2. Users are familiar with web browsing and can interact with the website.
3. Users should know how to give information.

**Postcondition:**
* Successful: User can get the result of the blood and organ match.
* Unsuccessful: The user can’t get the result and shows the error message and ask to try again.
* Exception: Stay on the same page if possible.

## Title: Discuss health problem
**Actor:** User

**Scenario:**
1. User has to describe his/her health problem.
1. System will notify the the problems to an available doctor.
1. Medication or necessary steps will be sent by the system through email or, text
**Exception:**
1. Too many server requests is not controllable for the server.
1. Too much user at the same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users can read and write English.
1. User’s are registered or logged in.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with website.

**Post condition:**
* Successful: User can get the result.
* Unsuccessful: User can’t get the result and showing error message and ask for try again.
* Exception : Stay in the same page if possible.

## Title: Consult with patient’s
**Actor:** Doctor

**Scenario:**
1. Doctor will be automatically registered when they join the blood and organ bank.
1. Doctor’s will be able to view all the appointments he/she had made but first he/she need to put theappointment details in the site.
1. Doctor’s can view client’s problem.
1. System will send a notification about appointment and client’s problem.

**Exception:**
* Handling frequent data requests can slow down server.

**Precondition:**
1. Doctors have a device with internet connectivity.
1. Doctors are registered.
1. Doctors are logged in.
1. Hospitals have the patients information.

**Postcondition:**
* Successful: Doctors can consult with patients.
* Unsuccessful: Due to network error or internet connectivity, doctors can’t consult with the patients.
* Exception: Stay in the same page if possible.

## Title: Online payment
**Actor:** User

**Scenario:**
1. After login user has to confirm the amount of blood/organ he/she will buy.
1. User to set how he/she want pay. For example: Card, bKash etc.
1. User has to complete the whole order process with valid information. For example: Mobile no,city name , address, mail etce) System will notify user by sending a confirmation mail or message if the order is confirmed

**Exception:**
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
1. User Input error.

**Precondition:**
1. Users can read and write English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users are familiar with web browsing and can interact with the website.

**Post condition:**
* Successful: User will be notified with the purchase list.
* Unsuccessful: User can’t get the result and showing error message and ask for try again.
* Exception : Stay in the same page if possible.
 
 
## Title: Login/register
**Actor:** Doctor, User

**Scenario:**
1. Doctor can view the login page.
1. Users can view the login page.

**Exception:**
* Handling unregistered users & redirecting them to register page.

Precondition:
1. Doctors have a device with internet connectivity.
1. Users have a device with internet connectivity.

**Postcondition:**
* Successful: Doctors, Users, Hospital login to the site.
* Unsuccessful: Due to network error or internet connectivity, users, doctors are unable to log in.

**Exception:**
* Redirect the unregistered users to the register page.
 

