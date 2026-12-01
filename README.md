Car Rental System (Java)
A console-based car rental management system written in Java, built with object-oriented design (models, service layer, and a menu-driven UI).

Features
Add, view, and remove cars (with category and daily price)
Register customers (name, phone, license number)
Rent a car and get an estimated cost
Return a car and get the final bill (late days are charged at 1.5x)
View active rentals and full rental history
Input validation and error handling
Project Structure
car-rental-system-java/
├── src/com/carrental/
│   ├── Main.java                  # Menu / user interface
│   ├── model/
│   │   ├── Car.java
│   │   ├── Customer.java
│   │   └── Rental.java
│   └── service/
│       └── RentalService.java     # Business logic
├── .gitignore
├── LICENSE
└── README.md
Requirements
JDK 17 or newer
How to Run
git clone https://github.com/<your-username>/car-rental-system-java.git
cd car-rental-system-java
mkdir out
javac -d out src/com/carrental/*.java src/com/carrental/model/*.java src/com/carrental/service/*.java
java -cp out com.carrental.Main
Sample Menu
1. View all cars
2. View available cars
3. Add car
4. Register customer
5. Rent a car
6. Return a car
7. Active rentals
8. Rental history
9. Remove car
0. Exit
Billing Logic
On time: days x price per day
Late: planned days at normal price + extra days at 1.5 x price per day
Future Improvements
Save data to files or a database (MySQL / SQLite with JDBC)
GUI with JavaFX or Swing
Login system (admin / customer)
Date-based booking and availability calendar
Unit tests with JUnit
License
MIT# car-rental-system-
