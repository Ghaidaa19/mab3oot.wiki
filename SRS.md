## Introduction 
Online ordering is a valuable service to many individuals, yet it often comes with challenges. It can be expensive and time-consuming, sometimes leading to frustration with current platforms that provide such services, especially when coordinating orders from multiple places or satisfying diverse family cravings from more than two restaurants. Additionally, it becomes a hassle when seeking a service that efficiently covers all your daily trips and grocery needs all at once.

Currently, there is a need in Jordan for a dependable and efficient on-demand personal delivery service that allows users to order from various stores through a single order within a mobile application. Addressing this gap in the market, there is an opportunity for a user-friendly app that meets customer demands by offering personal driver services and convenient "bring it to me" or "send it on my behalf" solutions.




## Requirements 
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
                 
                  

                  

       

                  3.3.1	The system shall allow the customer to check their balance, their current orders, and their history orders, and to log out.

                  3.3.2	The system shall allow the customer to manage their account.

                  3.3.3	The system shall allow the customer to apply as a driver.

4.	The system shall provide the following for the drivers:

       4.1 If the customer chooses to apply as a driver, the system shall allow the customer to register as a driver.

                  4.1.1 The system shall ask the customer to fill in additional data and verify it.

                  4.1.2 The system shall check if the customer meets the qualifications to register as a driver.

                  4.1.3 If the driver is accepted, the system shall display a screen that allows the driver to begin a shift.

       4.2 If the Driver chooses to take orders, the system shall display all placed orders by customers nearby on a map/ with a list view.

                  4.2.1 The system shall provide a cost estimate for the order.

                  4.2.2 The system shall allow the Driver to choose an order to work on and to enter the pricing of their choice for that order.
 4.2.3 If the customer rejects the Driver ‘s pricing, the system shall notify the Driver and the system shall allow the Driver to re-price.

4.2.4 If the customer accepts the pricing, the system shall display a confirmation for the order.

4.2.5 The system shall display/ track the order in progress details.

4.2.6 The system shall allow the Driver to contact the customer during the order progress.

4.2.7 The system shall display a screen showing the order details after completion.

4.2.7 The system shall allow the driver to attach/ upload all trip receipts to the system and to the customer.

4.3 The system shall provide a profile page for the driver.

## use case diagram 

![](https://github.com/Ghaidaa19/mab3oot/blob/main/mab3oot.png)

## use case table 
|name|sign up|
|---|---|
|description |The user will create a new account using email and password and by filling in their data (or with Google/ Facebook).|
|Used By/ Actors|1.customer. 2. Driver.|
|Preconditions|1. 1.The user must have a valid email.2.The user must fill in their data correctly.3.The user must have a phone valid number|