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
