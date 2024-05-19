# 1.Introduction:
## Purpose
Introducing a comprehensive delivery app, we aim to provide a seamless experience, allowing users to order from diverse stores, request personal drivers for delivery services, and shop effortlessly in both Arabic and English. Our commitment extends to ensuring secure payments, reliable driver networks, and a user-friendly mobile application tailored to the local market.

*  To offer an app that delivers everything from all types of stores and restaurants across all areas in Jordan.

*  To ensure the delivery of any item to anyone, in any condition.

*  Enable users to request personal drivers for shopping, item pickup, and package delivery with a few simple taps on their smartphones.

* Enable customers to shop from the comfort of their homes as if they were personally picking out items from their resolute shopper.

*  Ensure the app is available in both Arabic and English languages.

*  Implement a secure and transparent payment system.

*  Build a reliable network of drivers to fulfill customer requests efficiently.

*  Develop and launch a user-friendly mobile application tailored to the Jordanian market.

## System scope with explanation
We aim to elevate the standards of delivery services in Jordan. This project focuses on enhancing the functionality of delivery apps and introducing innovative features to create a unique ordering and delivery experience for both customers and service providers. Our primary goal is to improve the efficiency, reliability, and inclusivity of delivery apps in the Jordanian market.

Our focus is to develop a user-friendly mobile application compatible with both Android and iOS platforms, the application will be available in both Arabic and English languages, catering to a broader user base. We are working towards establishing and maintaining a reliable network of drivers, integrating a map solution for real-time order tracking for efficient delivery route planning, and implementing a secure and transparent payment system. We are dedicated to the ongoing improvement of the application by actively collecting feedback and integrating user suggestions, contributing to the platform's continual improvement.

Facilitating a seamless and efficient experience, the application offers a Multi-Order Placement feature, allowing users to order items from various stores and locations within a single transaction, by selecting items weather through searching for them or by browsing the apps’ available categories, customers are offered the option to choose which location to get items from, add details and notes to their order, and even attach pictures of their desired items for further accuracy. The application provides a personalized ordering experience that caters to all scenarios a customer may encounter. The Pick-Up feature adds flexibility, enabling users to choose pick-up services from any location for any item. The Send-It feature brings yet another unique option, allowing users to choose send-it services to any location for any item, offering users versatile options within the application. Users can actively track and manage their ordering experience through real-time communication channels with the assigned driver. The implementation of a flexible bidding system further empowers customers, allowing them to select from multiple service providers based on different pricing options. Simultaneously, drivers gain autonomy in setting their service prices, promoting a dynamic and competitive marketplace.

# 2.System Architecture:

## Component Diagram
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Untitled%20Diagram2.drawio.png)



## Class Diagram
![](https://github.com/Ghaidaa19/mab3oot/blob/main/FinalClassDiagram.png)


## Sequence Diagram
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Untitled%20Diagram.png)



### User Class
The User class represents a general user of the system, which can include customers, drivers, or store owners. It has the following attributes:

* userID: A unique identifier for each us* er.

* userName: The username chosen by the user to log in to the system.

* email: The user's email address.

* password: The user's password for logging in to the system.

* phoneNumber: The user's phone number.

* userAddress: The user's address.

* birthDate: The user's date of birth.

* userPicture: The user's profile picture.

* orderHistory: A list of orders placed by the user.

* driverStatus: The driver's status, such as available or unavailable.

* avgRating: The user's average rating based on feedback from other users.

### Customer Class
The Customer class is a specific type of User that represents a customer who uses the system to place orders and make payments. It has all the attributes of the User class, as well as an additional attribute called accountBalance, which represents the amount of money they have available in their account.

The accountBalance attribute is used to keep track of the amount of money a customer has available in their account. This can be used to determine whether a customer has enough funds to place an order or make a payment.
* 
### Order Class
The Order class represents an order placed by a customer. It has the following attributes:

* orderID: A unique identifier for each order.
* customerID: The ID of the customer who placed the order.
* orderDate: The date and time the order was placed.
* orderTotal: The total cost of the order.
* orderStatus: The status of the order, such as pending, in progress, or completed.
* orderItems: A list of items in the order.
### Payment Class
The Payment class represents a payment made by a customer. It has the following attributes:

* paymentID: A unique identifier for each payment.
* customerID: The ID of the customer who made the payment.
* paymentDate: The date and time the payment was made.
* paymentAmount: The amount of money paid.
* paymentMethod: The method of payment, such as credit card or PayPal.
### Cart Class
The Cart class represents a customer's shopping cart. It has the following attributes:

* cartID: A unique identifier for each cart.
* customerID: The ID of the customer who owns the cart.
* cartItems: A list of items in the cart.
### Item Class
The Item class represents a product or service offered by the system. It has the following attributes:

* itemID: A unique identifier for each item.
* itemName: The name of the item.
* itemDescription: A description of the item.
* itemPrice: The price of the item.
* itemQuantity: The quantity of the item available.
These classes are related to each other in various ways. For example, a Customer can place an Order and make a Payment using their accountBalance. An Order can contain multiple CartItems, which are associated with Items. The Item class is used to represent the products or services offered by the system, which can be added to a Cart and purchased through an Order.

# Design Patterns and Principles

* Factory Method Pattern: This pattern can be used to create objects of the User, Customer, Order, Payment, Cart, and Item classes. The factory method can take the necessary parameters and return an object of the corresponding class. This will encapsulate the object creation process and make the code more modular and easier to maintain.

## Design Principles
* Factory Method Pattern
This pattern can be used to create objects of the User, Customer, Order, Payment, Cart, and Item classes. The factory method can take the necessary parameters and return an object of the corresponding class. This will encapsulate the object creation process and make the code more modular and easier to maintain.

* Decorator Pattern
This pattern can be used to add functionality to the Item class. For example, you might want to add a discount to a particular item in the cart. Instead of modifying the Item class, you can create a decorator class that wraps the Item object and adds the discount functionality.

* Observer Pattern



## Provisional Database ER Diagram
![](https://github.com/Ghaidaa19/mab3oot/blob/main/mab3oot.drawio.png)


## User Interface Design 
### customer:
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214203.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214350.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214421.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214543.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214620.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20214651.png)
### driver:
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213425.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213628.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213705.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213759.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213833.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213914.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20213950.png)
### PickUp:
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20221505.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20221538.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20221640.png)
### shopping:
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20215200.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20215238.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20215258.png)
![](https://github.com/Ghaidaa19/mab3oot/blob/main/Screenshot%202024-05-19%20215333.png)
### New Order:
![](https://github.com/Ghaidaa19/mab3oot/blob/main/neworder.png)
## Dependencies
Maps API:
Google Maps API can be utilized in the project to provide geolocation features such as displaying company branches, ATMs, and offering navigation directions to users. This API helps enhance the user experience by delivering accurate and up-to-date information about nearby locations and services.

Bank API:
Using a bank API in the project can facilitate the payment and financial transactions within the application. This interface can allow users to perform operations such as checking balances, executing transactions, and transferring funds easily and quickly. For example, in an e-commerce application, users can use the bank API to complete online purchases securely, using their bank accounts or credit cards. The interface is used to provide a reliable and convenient means for users to manage payments and financial transactions within the application.