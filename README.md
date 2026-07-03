# STUDENT MANAGEMENT SYSTEM(A Mini Project Report)
# Table of Contents
1. Introduction
2. Problem Statement
3. Objectives
4. Technologies Used
5. System Requirements
6. Data Structure Used
# Step-by-Step Project Creation
7. Program Code
8. Output Description
9. Advantages
10. Limitations
11. Conclusion
# 1. Introduction
The Student Management System is a simple Python-based application used to manage student records efficiently.It helps in storing, viewing, updating, and deleting student information such as student ID, name, and marks.This system reduces manual work and improves accuracy in managing student data.
# 2. Problem Statement
Manual management of student records is time-consuming and error-prone.Maintaining records on paper may lead to data loss, duplication, and difficulty in updating information.A simple automated system using Python is required to manage student records effectively.
# 3. Objectives
The objectives of the Student Management System are:
>>To store student details
>>To view all student records
>>To update student information
>>To delete student records
>>To improve data accuracy
# 4. Technologies Used
Programming Language: Python
Data Storage: Dictionary
Interface: Console-based
# 5. System Requirements
>>Hardware Requirements
Computer or Laptop
>> Software Requirements
Python 3.x
Any IDE or terminal (VS Code, PyCharm, IDLE)
# 6. Data Structure Used
The system uses a dictionary to store student records.Each student ID acts as a key, and the value contains student name and marks.
# 7. Step-by-Step Project Creation
>>>Understand student data requirements
>>>Create a dictionary to store student data
>>>Implement add student function
>>>Implement view student function
>>>Implement update student function
>>>Implement delete student function
>>>Create a menu-driven program
# 8. Program Code
# Student Management System

students = {}

def add_student():
    student_id = input("Enter Student ID: ")
    if student_id in students:
        print("Student ID already exists!")
        return
    name = input("Enter Student Name: ")
    marks = input("Enter Student Marks: ")
    
    students[student_id] = {
        "name": name,
        "marks": marks
    }
    print("Student added successfully.")

def view_students():
    if not students:
        print("No student records found.")
        return
    print("\nStudent Records:")
    for sid, info in students.items():
        print(f"ID: {sid}, Name: {info['name']}, Marks: {info['marks']}")

def update_student():
    student_id = input("Enter Student ID to update: ")
    if student_id not in students:
        print("Student not found.")
        return
    name = input("Enter new name: ")
    marks = input("Enter new marks: ")
    
    students[student_id]["name"] = name
    students[student_id]["marks"] = marks
    print("Student record updated successfully.")

def delete_student():
    student_id = input("Enter Student ID to delete: ")
    if student_id not in students:
        print("Student not found.")
        return
    del students[student_id]
    print("Student record deleted successfully.")

def main():
    while True:
        print("\n--- Student Management System ---")
        print("1. Add Student")
        print("2. View Students")
        print("3. Update Student")
        print("4. Delete Student")
        print("5. Exit")
        
        choice = input("Enter your choice: ")
        
        if choice == "1":
            add_student()
        elif choice == "2":
            view_students()
        elif choice == "3":
            update_student()
        elif choice == "4":
            delete_student()
        elif choice == "5":
            print("Exiting program.")
            break
        else:
            print("Invalid choice.")

main()
# 9. Output Description
>>>The user selects options from the menu.
>>>Student records can be added, viewed, updated, or deleted.
>>>All operations are displayed on the console.
# 10. Advantages
*Simple and easy to use
*Reduces manual work
*Improves data accuracy
*Beginner-friendly project
# 11. Limitations
*Data is not stored permanently
*No graphical user interface
*Single-user access only
# 12. Conclusion
The Student Management System is a simple Python-based application that efficiently manages student records.This project demonstrates the use of dictionaries, functions, and loops in Python and is suitable for beginners and academic purposes.
Click to add a cell.
