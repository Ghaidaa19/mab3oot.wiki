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

## Conceptual Class Diagram
![](https://github.com/Ghaidaa19/mab3oot/blob/main/FinalClassDiagram.png)

## Components and Interactions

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

## Design Patterns and Principles

* Singleton Pattern: This pattern ensures that a class has only one instance and provides a global point of access to it. It is useful when we need to ensure that only one object of a particular class is created.

* Factory Pattern: This pattern provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created. It is useful when we need to create objects of different types based on certain conditions.

* Observer Pattern: This pattern defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically. It is useful when we need to implement event handling or publish-subscribe systems.

* Decorator Pattern: This pattern allows us to add new behavior to objects by placing them inside special wrapper objects that contain the new behavior. It is useful when we need to extend or modify the functionality of an object without changing its code.

* Strategy Pattern: This pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. It is useful when we need to choose an algorithm dynamically at runtime.

## Design Principles

* Single Responsibility Principle (SRP): This principle states that a class should have only one reason to change. It is useful when we need to ensure that a class is focused on a single task.

* Open-Closed Principle (OCP): This principle states that a class should be open for extension but closed for modification. It is useful when we need to add new functionality to a class without changing its code.

* Liskov Substitution Principle (LSP): This principle states that objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program. It is useful when we need to ensure that inheritance is used correctly.

* Interface Segregation Principle (ISP): This principle states that clients should not be forced to depend on interfaces they do not use. It is useful when we need to ensure that interfaces are focused on a single task.

* Dependency Inversion Principle (DIP): This principle states that high-level modules should not depend on low-level modules. Both should depend on abstractions. It is useful when we need to ensure that dependencies are managed correctly.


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

## Provisional Database ER Diagram
An Entity-Relationship (ER) Diagram was deemed unnecessary for this project, as the implementation relies on Firebase—
a non-relational database model—rather than a traditional relational database.

## Dataset
You can download datasets as instructed in the original SSD project github site.

## User Interface Design 




## Dependencies











