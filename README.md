# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
name = input("Enter student name: ")

class Student:
    def __init__(self):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

obj = Student()
obj.show()

## Output
<img width="1077" height="178" alt="image" src="https://github.com/user-attachments/assets/010e4b60-67c3-47c9-b198-eab2d6510ed4" />

## Result
The Python program was executed successfully. A `Student` class was created using a default (non-parameterized) constructor to store the student's name and display a welcome message along with the name entered by the user.
# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Programclass Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is destroyed")

obj = Demo()
del obj
## 🧪 Output
<img width="895" height="181" alt="image" src="https://github.com/user-attachments/assets/22a3da3c-664c-406f-99b1-73cf6149bb22" />

## Result
The Python program was executed successfully. A Demo class was created using a constructor to initialize the status as "Alive" and a destructor to display the message "Object is destroyed" when the object is deleted using the del keyword.
# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        print("Name:", self.name)

    def getAge(self):
        print("Age:", self.age)


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        self.getName()
        self.getAge()
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


e = Employee("Arun", 25, 101, "CSE")
p = Patient("Kumar", 30, 201, "Fever")

print("Employee Details")
e.getEmployeeDetails()

print("\nPatient Details")
p.getPatientDetails()
## Sample Output
<img width="1135" height="392" alt="image" src="https://github.com/user-attachments/assets/e8b87cf1-3fdb-4c1f-b75a-e9f7ad136a5e" />

## Result:

The Python program was executed successfully. Hierarchical inheritance was implemented using a base class Details and two derived classes, Employee and Patient. The program successfully displayed the employee and patient details using inherited methods.
# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

obj = Grandchild(name, age, location)

print("Name:", obj.getName())
print("Age:", obj.getAge())
print("Location:", obj.getLocation())
## Sample Output
<img width="1150" height="342" alt="image" src="https://github.com/user-attachments/assets/4fc03ae2-febf-40eb-80c0-e58f329401fe" />
## Result:

The Python program was executed successfully. Multilevel inheritance was implemented using the Parent, Child, and Grandchild classes. The program successfully accepted and displayed the person's name, age, and location using inherited methods.
# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division by zero is not possible")
## Output Example
<img width="1177" height="265" alt="image" src="https://github.com/user-attachments/assets/d08c62bf-c52b-4444-9028-e11a2bd3d924" />
## Result:

The Python program was executed successfully. Multiple inheritance was implemented using the Calculation1, Calculation2, and Derived classes to perform addition, subtraction, and division of two numbers and display the results.
