## Business Requirement

This system will provide a way to maintain an inventory of personal belongings, track their location, record their estimated value, and monitor loaned items in order to improve day-to-day organization and simplify insurance claim preparation.

## Use Cases and Functional Requirements

#### UC1: Manage Inventory Items
- FR1.1: The system shall allow the user to create a new item with a name, description, and estimated value.
- FR1.2: The system shall allow the user to update an item's name, description, and estimated value.
- FR1.3: The system shall allow the user to delete an item.

#### UC2: Track Item Locations
- FR2.1: The system shall allow the user to create a location.
- FR2.2: The system shall allow the user to update the name of a location.
- FR2.3: The system shall allow the user to assign a location to an item.
- FR2.4: The system shall allow the user to delete a location if it contains no items.
- FR2.5: The system shall prevent the user from deleting a location if it contains one or more items.

#### UC3: Search and Retrieve Items
- FR3.1: The system shall allow the user to search for an item by name.
- FR3.2: The system shall allow the user to filter item search by location.
- FR3.3: The system shall display item details including name, description, location, estimated value, and loan status.

#### UC4: Track Loaned Items
- FR4.1: The system shall allow the user to create a new borrower.
- FR4.2: The system shall allow the user to update the name of a borrower.
- FR4.3: The system shall allow the user to delete a borrower if no items are currently loaned to that borrower.
- FR4.4: The system shall prevent the user from deleting a borrower if one or more items are currently loaned to that borrower.
- FR4.5: The system shall allow the user to mark an item as loaned.
- FR4.6: The system shall allow the user to record the borrower name, loan date, and expected return date for a loaned item.
- FR4.7: The system shall allow the user to mark a loaned item as returned.

#### UC5: Generate Reports
- FR5.1: The system shall generate a CSV report listing items with their location and estimated value.
- FR5.2: The system shall allow the user to generate the inventory report with or without loaned items included.
- FR5.3: The system shall generate a CSV report listing loaned items, borrower names, loan dates, expected return dates, and overdue status.

### Non-Functional Requirements

- NFR1: Usability- The system shall provide clear console prompts and messages so that a user with basic computer skills can complete common tasks without special training.

- NFR2: Performance- The system shall display search results and menu responses within 2 seconds under normal usage conditions.

- NFR3: Data Accuracy / Validation- The system shall validate user input and reject invalid data, including blank required fields, negative item values, and invalid dates.

- NFR4: Reliability- The system shall store and retrieve item, location, borrower, and loan data consistently without data corruption during normal operation.

- NFR5: Maintainability- The system shall be organized into logical components so that future updates can be made more easily.

### Constraints

- C1: The user interface shall be console-based.
- C2: The software shall be developed using .NET 10.
- C3: The system is intended for a single-user academic project environment.