# ABAP Flight Discount

This project demonstrates an ABAP report that reads flight data from the SAP standard table **SFLIGHT**, applies a user-selected discount, calculates the final price, and stores the result in a custom database table with proper locking.

## Features

* Selection screen with flight parameters
* Dropdown list for discount selection (VRM_SET_VALUES)
* Price calculation logic
* Database update using MODIFY
* Lock handling (ENQUEUE / DEQUEUE)
* Output display using cl_demo_output

## Process Overview

1. User selects flight and discount
2. Program reads data from SFLIGHT
3. Calculates final price
4. Locks the record (ENQUEUE)
5. Saves result in custom table
6. Commits changes
7. Unlocks record (DEQUEUE)
8. Displays result

## Technologies

* ABAP
* SAP standard table: SFLIGHT
* Function module: VRM_SET_VALUES
* Lock objects: ENQUEUE / DEQUEUE

## Author

Michał Bełdyga
