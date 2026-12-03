# campus-transport-system
A console-based campus transport management system written in Java. An admin can manage students, drivers and buses, and view bus routes from a simple menu. Built as a student project at COMSATS University Islamabad, Attock Campus.

Features
Admin panel with a menu-driven interface
Add students, with or without an ID
View all registered students
Add drivers and buses
View bus routes and stops
Count total students
Input validation, so wrong input does not crash the program
Java Concepts Used
Concept	Where it is used
Classes and objects	Student, Driver, Bus
Constructors	Every class initializes its data through a constructor
Method overloading	Two addStudent() methods (name only, or name and ID)
Arrays	Fixed-size arrays store students, drivers and buses
2D array	Bus routes and stops
Recursion	countStudentsRecursive()
Control flow	if-else, switch, do-while loops
Safe input	getIntInput() keeps asking until a valid number is entered
Project Structure
Mavenproject9/
└── src/main/java/com/mycompany/mavenproject9/
    └── Mavenproject9.java
How to Run
Clone the repository:
bash
git clone https://github.com/Sheharyar-saleem41/campus-transport-system.git
Open the project in NetBeans (or any Java IDE).
Make sure JDK 8 or higher is installed.
Run Mavenproject9.java.
Sample Output
=== Transport System ===
1. Admin
2. Exit
1

--- Admin Panel ---
1. Add Student
2. View Students
3. Add Driver
4. Add Bus
5. View Routes
6. Count Students
7. Exit
Limitations and Future Improvements
Data is stored in memory only, so it is lost when the program closes (file or database storage can be added)
Routes are hardcoded
No student or driver login yet
Author

Sheharyar Saleem BS Computer Science, COMSATS University Islamabad, Attock Campus GitHub: Sheharyar-saleem41
