# Mini_database
Simple Database Management System in C++
Overview

This project is a basic Database Management System (DBMS) implemented in C++. It demonstrates how database operations can be performed using object-oriented programming concepts and file handling. The system allows users to create tables, insert records, update existing data, delete records, and display stored information through a console-based application.

The project also includes file storage functionality, making it possible to save the database contents to a file and reload them later. This simulates a lightweight relational database system and helps in understanding the core concepts of DBMS implementation.

Features
Create tables with custom column names and data types
Insert new records into tables
Update existing records
Delete records from tables
Display table contents
Save database data into a file
Load database data from a file
Basic error handling for invalid operations
Technologies Used
C++
Object-Oriented Programming (OOP)
STL Vectors
File Handling (fstream)
String Processing (stringstream)
Project Structure

The project is mainly based on a Database class that manages:

Table creation
Record storage
Data manipulation
File operations

Each table contains:

Table name
Column information
Row data
How It Works
Creating a Table

Users can create a table by providing:

Table name
Column names
Column data types
Inserting Records

Records are stored as rows inside the selected table.

Updating and Deleting Records

Specific rows and columns can be modified or removed using their indexes.

File Storage

The database can be:

Exported to a text file
Loaded back into memory later

This allows data persistence even after the program closes.

Sample Operations
db.createTable("students", {"id", "name", "age"}, {"int", "string", "int"});

db.insertRecord("students", {"1", "Alice", "20"});

db.updateRecord("students", 0, 2, "21");

db.deleteRecord("students", 1);

db.viewRecords("students");
Learning Outcomes

This project helps in understanding:

Basic DBMS concepts
CRUD operations
Object-oriented design in C++
Data organization using vectors
File handling and persistence
Error handling in applications
Limitations
Data is stored in plain text format
No SQL query support
No advanced indexing or searching
Limited validation of data types
Future Improvements

Possible enhancements include:

SQL-like query support
Search and filter functionality
Better file format handling
User authentication system
Improved data validation
Graphical User Interface (GUI)
Conclusion

This project is a beginner-friendly implementation of a database management system in C++. It provides a practical understanding of how databases manage and manipulate data internally while strengthening concepts of OOP, data structures, and file handling.
