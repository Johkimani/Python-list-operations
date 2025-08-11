Python List Operations Example
Overview
This project demonstrates basic Python list operations, including creating a list, adding elements, inserting values at specific positions, extending with another list, removing elements, sorting, and finding the index of a specific value.

Steps Implemented
Create an empty list


my_list = []

Append elements to the list (10, 20, 30, 40)

my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)

Insert a value at a specific position (insert 15 at the second position, index 1)

my_list.insert(1, 15)

Extend the list with another list [50, 60, 70]

my_list.extend([50, 60, 70])

Remove the last element

my_list.pop()

Sort the list in ascending order
my_list.sort()

Find and print the index of the value 30

index_of_30 = my_list.index(30)
print("Index of 30:", index_of_30)

Example Output
Index of 30: 3

Purpose

This script is designed as a beginner-friendly exercise to help understand list manipulation in Python.

Conclusion
This README provides a step-by-step guide to creating and manipulating a list in Python. You can modify the values and operations as needed for your specific use case.