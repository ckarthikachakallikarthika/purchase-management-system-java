# Purchase Management System

## Description

The **Purchase Management System** is a simple console-based Java application used to manage product purchases.

The system allows users to add purchase details, view purchase records, and calculate the total purchase amount.

## Features

* Add purchase details
* Store purchase ID and product name
* Store product price and quantity
* Display all purchase records
* Calculate total purchase amount
* Menu-driven application
* Beginner-friendly Java project

## Technologies Used

* Java
* ArrayList
* Scanner
* Classes and Objects
* Methods
* Loops
* Switch Statement

## Requirements

* Java JDK 8 or later
* Any Java IDE
* Command Prompt or Terminal

## Project Structure

```text
purchase-management-system-java/
│
├── PurchaseManagementSystem.java
└── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/purchase-management-system-java.git
```

### 2. Open the project folder

```bash
cd purchase-management-system-java
```

### 3. Compile the program

```bash
javac PurchaseManagementSystem.java
```

### 4. Run the program

```bash
java PurchaseManagementSystem
```

## Sample Output

```text
===== Purchase Management System =====
1. Add Purchase
2. Display Purchases
3. Calculate Total Purchase
4. Exit
Enter your choice: 1

Enter Purchase ID: 101
Enter Product Name: Laptop
Enter Product Price: 50000
Enter Quantity: 2

Purchase added successfully!
```

### Display Purchases

```text
===== Purchase Management System =====
1. Add Purchase
2. Display Purchases
3. Calculate Total Purchase
4. Exit
Enter your choice: 2

Purchase Records
-----------------------------------------------
ID         Product         Price        Quantity   Total
101        Laptop          50000.00     2          100000.00
```

### Calculate Total Purchase

```text
Enter your choice: 3

Total Purchase Amount: 100000.00
```

## How It Works

1. The user selects an option from the menu.
2. Purchase details are entered.
3. The purchase is stored in an `ArrayList`.
4. The user can display all purchase records.
5. The system calculates the total purchase amount.
6. The program continues until the user selects **Exit**.

## Formula

```text
Total Purchase = Price × Quantity
```

## Concepts Used

* Object-Oriented Programming
* Classes and Objects
* ArrayList
* Methods
* Loops
* Conditional Statements
* Switch Case
* User Input

## Future Enhancements

* Add supplier details
* Add purchase date
* Add product stock management
* Add search functionality
* Add update and delete options
* Generate purchase reports
* Add database connectivity
* Add login system
* Add graphical user interface

## Author

c.karthika

## License

This project is created for educational and learning purposes.
