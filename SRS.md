# table of content 
1.[Introduction](#Introduction )

2.[Stakeholder Information](Stakeholder-Information)

3.[Context](Context)

4.[Requirements](#Requirements)

5.[Quality Attributes](#Quality-Attributes)

6.[Assumptions](#Assumptions)

7.[Use Case Diagram ](#Use-Case-Diagram )

8.[ Use Case Table](#Use-Case-Table)
 
9.[Assumptions](#Assumptions)
## Introduction 
Online ordering is a valuable service to many individuals, yet it often comes with challenges. It can be expensive and time-consuming, sometimes leading to frustration with current platforms that provide such services, especially when coordinating orders from multiple places or satisfying diverse family cravings from more than two restaurants. Additionally, it becomes a hassle when seeking a service that efficiently covers all your daily trips and grocery needs all at once.

Currently, there is a need in Jordan for a dependable and efficient on-demand personal delivery service that allows users to order from various stores through a single order within a mobile application. Addressing this gap in the market, there is an opportunity for a user-friendly app that meets customer demands by offering personal driver services and convenient "bring it to me" or "send it on my behalf" solutions.

## Stakeholder Information 
1. Banking System:
* Pay online 
2. Customer 
* Search serves
* View cart 
* brows serves  
* view order progress
* rate driver 
* apply as a driver 
* cancel order 
* sing up 
* loge in 
* view profile 
3. Driver 
* view orders 
* take order 
* sing up 
* loge in 
* view profile 


## Use Case Diagram 

![](https://github.com/Ghaidaa19/mab3oot/blob/main/Image.jpg)

## Use Case Table
### table 1 
|name|sign up|
|---|---|
|description |The user will create a new account using email and password and by filling in their data (or with Google/ Facebook).|
|Used By/ Actors|1.customer. 2. Driver.|
|Preconditions|1.The user must have a valid email.2.The user must fill in their data correctly.3.The user must have a phone valid number|
|postcondetion|1.the system will ask the user to log in.|
|Exceptions|1.If the email does not exist, or is already used, the app shall show an error message that tells the user to enter a another one.2.If the user’s phone number is not authenticated shall show an error and ask again for a phone number or to resend the code.|
|Extend|1.Sign up with Google.2.Sign up with Facebook.|

##### main flow
|actor|system|
|---|---|
|1.The user will press signup.2.The user enters their full name, e-mail, password, and phone number and presses “create an account.”3.The user enters the code.|1.1System opens signup form requesting full name, e-mail, password, and phone number.2.1System validates the user input.2.2System authenticates phone numbers by sending a code to the user.2.3System asks the user to enter the code sent to their email or phone number.3.1System confirms registration.3.2System navigates to the log in page and asks the user to log in.|

### table 2
|name|login|
|---|---|
|Description|the user will log in to the application using email and password(or withe google/facebook)|
|Used By/ Actors|1.Customer.2.Driver.|
|Preconditions|1.The user must have a valid account.2.The user must enter their data correctly.|
|Postconditions|1.The system will allow the user to log in as a customer or as a driver.|
|Exceptions|1.If the email is wrong the app shall show an error message that tells the user to re-enter it.2.If the password is wrong the app shall show an error message that tells the user to re-enter it or to reset password if the user forgets it.3.If the user leaves the form empty, the system shall show an error message telling the user to enter their data.4.If the user is not registered, the system shall ask the user to create a new account.|
|Extend|1.Continue with Google.2.Continue with Facebook.|
|Include|1.Continue as Customer.2.Continue as Driver.|


##### main flow  
|actor|system|
|---|---|
|1.User will open the application.2.User will press login.|1.1System will ask the user whether they want to log in or register.2.1System opens login form requesting login credentials.2.2System allows the user to log in.|

### table 3

|name|continue as customer|
|---|---|
|Description|The user logs in to the application and the system offers the option to log in either as a customer or a Driver.|
|Used By/ Actors|1.Customer.2.Driver.|
|Preconditions|1.The user must have a valid account.2.The user must enter their data correctly.|
|Postconditions|1.The app will allow the user to log in as a customer and will display customer view.|
|Exceptions|1.If there is a system error or connectivity issue during the process, the system displays an error message and prompts the user to try again.|

##### main flow  
|actor|system|
|---|---|
|1.The user will click on “Continue as Customer.”|1.1 System allows the user to log in to customer view.|


### table 4

|name|continue as driver|
|---|---|
|Description|The user logs in to the application and is offered the option to log in either as a customer or a driver, and the user will continue as a driver.|
|Used By/ Actors|Driver.|
|Preconditions|1.The user must have a valid account.
2.The user must enter their data correctly.|
|Postconditions|1.The app will allow the user to log in as a driver and will display customer view.|
|Exceptions|1.If there is a system error or connectivity issue during the process, the system displays an error message and prompts the user to try again.|

##### main flow  
|actor|system|
|---|---|
|1.The user will click on “Continue as Driver.”|1.1System allows the user to log in to Driver view.|

### table 5

|name|Search Services.|
|---|---|
|Description|The customer will search for a specific service, category, or an item within the application.|
|Used By/ Actors|customer|
|Preconditions|1.The user is logged into the system..|
|Postconditions|1.The user can view items within the selected service.
2.The system retains the search history for future reference.|
|Exceptions|1.If there is a system error or connectivity issue during the search, the system displays an error message and prompts the user to try again.2.If the user inputs irrelevant information, the system will present alternative suggestions|
|Include|1.Choose Category.|

##### main flow  
|actor|system|
|---|---|
|1.The customer enters search keywords, filters, or other criteria to specify the desired services through the search bar displayed on the home page.2.The customer reviews the search results and selects a specific category/ service for more details.|1.1The system processes the search request and retrieves relevant services based on the user's input.1.2The system displays a list of matching items, including brief descriptions and relevant details.|




## Functional Requirements 
1. The system shall allow the user to log in or sign up.
   1. If the user already has an account, the system shall allow the user to log in.
       1. The system shall allow the user to log in using Google/ Facebook.
       1. The system shall allow the user to enter their username/ email/ phone number, and password to log in.
       1. The system shall verify the user’s data.
       1. If the user forgets their password, the system shall allow the user to reset the password.
       1.  The system shall allow the user to log in either as a customer or as a driver if the user is registered as a driver.
   1. If the user does not have an account, the system shall allow the user to create a new account.
       1. The system shall allow the user to create a new account using Google/ Facebook/ Twitter.
       1. The system shall allow the user to enter their first name, last name, phone number, email, and password to create a new account.
       1. The system shall verify the user’s data and shall verify their phone number by sending a verification code to their phone number/ email.
      
1. The system shall provide the option to switch views if the user is registered as both a customer and a driver.
1. The system shall provide the following for the customers:
   1. The system shall provide a search bar for customers to search for categories/ locations/ items.
   1. The system shall display all the categories the customer can choose from.   
       1. If the customer chooses a category, the system shall display a list of all items within that category.
       1. The system shall allow the customer to add items to the cart.
       1. The system shall allow the customer to attach a picture or add more information to their order such as a written description.
       1. The system shall allow the customer to choose a specific location from which to order their items.    
       1. The system shall allow the customer to add their items to the cart.	
       1. The system shall allow the customer to view their cart.
       1. The system shall allow the customer to place another order/ order more items from another category.
       1. The system shall allow the customer to check out.
       1. The system shall provide a cost estimate for the delivery service fees for the order.
       1. The system shall display the best pricing out of all the prices that each driver nearby offers to the customer.
       1. The system shall allow the customer to accept or reject pricing and pay cash or online.
       1. The system shall allow the customer to cancel the order.
       1. The system shall display the order’s progress to the customer.            
       1. The system shall display a confirmation page of the order completion, along with all the receipts of all items purchased.
       1. The system shall allow the customer to pay cash or online.        
       1. The system shall allow the customer to rate the driver’s service.            
       1. The system shall provide a profile page for the customer. 
                 
                  
   1. The system shall provide a profile page for the customer.
       1. The system shall allow the customer to check their balance, their current orders, and their history orders, and to log out.             
       1. The system shall allow the customer to manage their account.
       1. The system shall allow the customer to apply as a driver.
       
1. The system shall provide the following for the drivers:
   1. If the customer chooses to apply as a driver, the system shall allow the customer to register as a driver.
       1.The system shall ask the customer to fill in additional data and verify it. 
       1. The system shall check if the customer meets the qualifications to register as a driver.           
       1. If the driver is accepted, the system shall display a screen that allows the driver to begin a shift.
     
    1. If the courier chooses to take orders, the system shall display all placed orders by customers nearby on a map/ with a list view
       1. The system shall provide a cost estimate for the order. 	
       1. The system shall allow the courier to choose an order to work on and to enter the pricing of their choice for that order.
       1. If the customer rejects the courier‘s pricing, the system shall notify the courier and the system shall allow the courier to re-price.        
       1. If the customer accepts the pricing, the system shall display a confirmation for the order.
       1. The system shall display/ track the order in progress details.          
       1. The system shall allow the courier to contact the customer during the order progress.
       1. The system shall display a screen showing the order details after completion.
       1. The system shall allow the driver to attach/ upload all trip’s receipts to the system and to the customer.
    
    1. The system shall provide a profile page for the driver.
       1. The system shall allow the driver to check their balance, their current orders, their history orders, and their ratings, and to log out.
       1. The system shall allow the driver to manage their account.  


## Quality Attributes
1. Login and Registration Experience:**
    1. Provide multiple login options including Google/Facebook/Twitter accounts.
    1. Seamless and straightforward login process, allowing users to choose their preferred method.

1. Account Management:**
    1. Ability to update and manage account information easily.
    1. Password reset option for users who forget their passwords.

1. Customer Experience:**
    1. User-friendly and intuitive interface for customers.
    1. Advanced search feature for customers to easily find locations and products.
    1. Clear information about service costs and delivery prices.

1. Ordering Experience:**
    1.  Simple and direct ordering process, allowing customers to add and modify items to their cart easily.
    1.  Multiple payment options including cash and online payment.

1. Store Experience:**
    1. Provide a comprehensive view of all available categories and items.
    1. Display the best available prices to customers, optimizing decision-making.

1. Order Management and Rating:**
    1. Provide up-to-date and accurate information about order status and service ratings.
    1. Facilitate order cancellation and enable customers to provide feedback on service quality.

1. Driver Experience:**
    1. Easy and efficient registration and qualification procedures for potential drivers.
    1. Provide a dedicated user interface for drivers to efficiently receive and execute orders.

1. Account Management for Drivers:**
    1. Provide account management features for drivers including checking balances, tracking orders, and viewing service ratings.

## Constraints

### Technical Constraints

1. Integration with External Services:
   OAuth Integration: Integration with Google, Facebook, and Twitter for user authentication requires compliance with their specific APIs and security protocols.
    1.  Payment Gateways: Secure integration with payment gateways for online payments.
 Scalability:
  
    1.  The system must handle a large number of concurrent users, especially during peak times.

1.  Data Security:
    1. Secure storage and transmission of user data, including passwords, personal information, and payment details.
    1.  Compliance with data protection regulations such as GDPR or CCPA.

1.  Real-Time Features:
    1. Real-time tracking of orders and live updating of order status requires robust and efficient backend infrastructure.
    1.  Real-time communication between customers and drivers.

### Operational Constraints

1.  User Verification:
    1.  Efficient and reliable methods for verifying user phone numbers and emails.
    1.  Verification process for drivers, including qualifications and background checks.

1.  Geographical Coverage:
    1. Ensuring accurate location services and map integration for various regions.
    1.  Availability of drivers in different locations to meet customer demand.

### User Experience Constraints

1.  User Interface (UI) Design:
    1. Designing an intuitive and user-friendly interface for both customers and drivers.
    1.  Providing seamless navigation between different features and sections of the application.

1.  Multilingual Support:
    1.  Supporting multiple languages if the application targets a diverse user base.

### Legal and Compliance Constraints

1.  Regulatory Compliance:
    1.  Ensuring that the application complies with local laws and regulations related to delivery services and employment.

1.  Contracts and Agreements:
    1.  Clear terms of service and privacy policies that users must agree to.

### Performance Constraints

1.  Response Time:
    1.  Ensuring low latency in user interactions, especially for real-time updates and search functionalities.

1.  Load Testing:
    1.  Regular testing to ensure the system performs well under heavy load.

### Development Constraints

1.  Timeline and Budget:
    1.  Meeting project deadlines and staying within budget while ensuring all features are implemented and tested thoroughly.
1.  Resource Availability:
    1.  Availability of skilled developers, testers, and project managers.

### Maintenance Constraints

1.  Updates and Upgrades:
    1.  Regular updates to add new features, fix bugs, and improve security.
    1.  Backward compatibility with older versions of the application.

1.  Support and Troubleshooting:
    1.  Providing timely customer support for issues and queries.


## Assumptions
Introducing a comprehensive delivery app, we aim to provide a seamless experience, allowing users to order from diverse stores, request personal drivers for delivery services, and shop effortlessly in both Arabic and English. Our commitment extends to ensuring secure payments, reliable driver networks, and a user-friendly mobile application tailored to the local market.

•To offer an app that delivers everything from all types of stores and restaurants across all areas in Jordan. 

•To ensure the delivery of any item to anyone, in any condition.

•Enable users to request personal drivers for shopping, item pickup, and package delivery with a few simple taps on their smartphones.

•Enable customers to shop from the comfort of their homes as if they were personally picking out items from their resolute shopper.

•Ensure the app is available in both Arabic and English languages.

•Implement a secure and transparent payment system.

•Build a reliable network of drivers to fulfill customer requests efficiently.

•Develop and launch a user-friendly mobile application tailored to the Jordanian market.

## Initial Project Plan
### Initial Project Plan for a Student Graduation Project

### Phase 1: Preparation and Planning (1 weeks)

1. Requirements Gathering and Analysis:
    1.  Meet with supervisors and stakeholders to understand detailed requirements.
    1.  Document the requirements in an organized and detailed manner.

1. Project Feasibility Analysis:
    1.  Conduct a cost-benefit analysis.
    1.  Identify potential risks and develop mitigation plans.

3. **Team Formation:**
   - Define and assign roles and responsibilities among team members.
   - Organize a kickoff meeting to clarify goals and the project plan.

### Phase 2: Design (1 weeks)

1. User Interface (UI/UX) Design:
    1.  Create wireframes and prototypes using design tools (e.g., Figma, Sketch).
    1.  Design the user experience to ensure ease of use.
    1.  Review designs with supervisors for feedback.

1. System and Infrastructure Design:
    1.  Define the back-end and front-end architecture.
    1.  Design the database schema using tools like MySQL or MongoDB.
    1.  Define security and integration requirements.

### Phase 3: Development (8-10 weeks)

1. Front-End Development:
    1.  Use technologies such as HTML, CSS, JavaScript (and frameworks like React or Angular).
    1.  Develop the registration and login pages.
    1.  Develop user interfaces for both customers and drivers.

1. Back-End Development:
    1.  Set up databases.
    1.  Develop APIs using Node.js, Django, or other frameworks.
    1.  Integrate payment systems and identity verification services.

1. Third-Party Integration:
    1.  Integrate OAuth for Google, Facebook, and Twitter login.
    1.  Integrate payment services such as PayPal or Stripe.

1. Unit Testing:
    1.  Conduct unit testing for each component using tools like Jest or Mocha.
    1.  Ensure each unit functions correctly before integration.

### Phase 4: Testing (1 weeks)

1. System Testing:
    1.  Conduct comprehensive testing to ensure all components work together correctly.
    1.  Perform load testing using tools like JMeter to assess system performance.
    1.  Conduct security testing to ensure data protection.

1. Bug Fixing:
    1.  Identify and fix bugs discovered during testing.
    1.  Perform regression testing to verify bug fixes.


### Estimated Timeline

| Phase               | Duration       |
|---------------------|----------------|
| Preparation and Planning | 1 weeks    |
| Design              | 1 weeks      |
| Development         | 8-10 weeks    |
| Testing             | 1 weeks      |






















































































































































































































































































































































































































































































































































































































