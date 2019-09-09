Welcome to the Ibm-wave8-fund-a-cause wiki!


DESCRIPTION: 
Fund A Cause is a top fundraising platform that allows individuals and nonprofit organizations alike to raise funds for a cause. Individuals and organizations can capitalize on their online networks and effortlessly acquire a larger reach to help increase donations and support causes.This site can be used for personal fundraising to cover medical expenses,natural calamities,education etc.The platform should be able to give appropriate recommendations of the top trending causes.

1.REGISTRATION:
 *  Donor Registration
 *  Receipient Registration

2. STAKEHOLDERS:
 * Donor
 * Recipient
 * Admin
 * NGO's
 * CSR (Corporate Social Responsibility)
 * Victim's friends or family

3. FEATURES:

 * Communication establishment for donor and recipient for donation.
 * A chat application is implemented which will allow users to chat among each other.
 * 

4. USER-FLOW:

 * Main-Screen
 * Common Login Page for Donors and Recipient
 * Donor Registration Screen
 * Donors Dashboard
    ->Edit-Profile for Donor
    ->Donate for a cause
      -Donation Page
 * Recipient Registration Screen
 * Recipient Dashboard
   -> Edit-Profile for Recipient 
   -> Add a Cause
   -> Delete a Cause
 * Chat Application
 * Donate
   *On donating it should go to payment gateway
 * Recommendation Page

5. MICROSERVICES:

  * Donor Microservice - Its contains donors details Username,Name,Email Id,Password,Phone number(MongoDb).

  * Recipient Microservices- It contains recipient details Username,Name,Email Id,Password,Phone 
    number(MongoDb).

  * User-Authentication Microservices- It contains authentication EmailId,password,role(MySQL).

  * Cause Microservices- It contains CauseId,Name,RecipientId,CauseType,CauseDescription,Timestamp,Location
    (MongoDb).

  * Donation Microservices- DonationId,CauseID,RecipientId,DonorId,Amount(MongoDb).

  * Notify Microservices- Name,Cause,Email,Amount.
  
  * Recommendation Microservices-

6. LOGIN SCREEN:
  * Email ID
  * Password
  * Role

7. DONOR INFORMATION:
  * UserId
  * Name
  * MailId
  * Phone Number
  * Password
  * Role
  * Operation  

8. RECIPIENT INFORMATION:
  * UserId
  * Name
  * MailId
  * Phone Number
  * Password
  * Role
  * Operation  
9.FORGOT PASSWORD:
  * EmailId
  * Password
9. USER-AUTHENTICATION:
  * EmailId
  * Password
  * Role 

10. CAUSE:
  * CauseId
  * CauseName
  * ReceiverId
  * CauseType
  * Cause Description
  * Timestamp
  * Location
  
11. DONATION:
  * CauseId
  * RecepientId
  * DonationId
  * DonorId
  * Amount

12. NOTIFICATION:
  * Name
  * Cause
  * EmailId
  * Amount