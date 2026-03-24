### Business Requirement

This system will provide a means to keep an inventory list of belongings, track their location, and record their value, in order to make day to day organization easier and to make the process of filing insurance claims simpler and more accurate.

### Use Cases and Requirements
* UC1: Manage Inventory Items
    * FR1.1: System allows user to create a new item with name, description, and value
    * FR1.2: System allows user to update an items name and description
    * FR1.3: System allows user to delete an item
* UC2: Track Item Locations
    * FR2.1: System allows user to create a location
    * FR2.2: System allows user to update the name of a location
    * FR2.3: System allows user to assign a location to an item
    * FR2.4: System allows user to delete a location if it contains no items
    * FR2.5: System prevents a user from deleing a location if it contains items
* UC3: Search and Retrieve Items
    * FR3.1: System allows user to search for an item by name
    * FR3.2: System allows to filter the search by location
* UC4: Track Loaned Items
    * FR4.1: System allows the user to create a new borrower
    * FR4.2: System allows the user to update the name of a borrower
    * FR4.3: System allows the user to delete a borrower if no items are loaned to the borrower
    * FR4.4: System prevents the user from deleting a borrower if items are loaned
    * FR4.5: System allows user to mark an item as loaned
    * FR4.6: System allows user to record the name of the borrower, the loan date, and the expected return date
* UC5: Generate Reports
    * FR5.1: System generates a csv report listing items with location, estimated value
    * FR5.2: Report can be produced with or without loaned items listed
    * FR5.3: System generates a csv report listing items loaned, who they are loaned to, and whether they are overdue or not

### Constraints
* C1: The UI will be console-based
* C2: The software will use the latest dotnet version (10)