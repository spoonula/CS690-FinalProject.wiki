## Assigned Scenario

**Scenario: A Day in the Life of Ben**

**Morning**\
Ben wakes up and decides to reorganize his storage closet. As he pulls out boxes, he realizes he has multiple tools and gadgets he forgot he owned. “Do I really need three tape measures?”he mutters.

**Late Morning**\
While checking his home office, Ben notices his printer isn’t working. “Didn’t I buy a spare ink cartridge last year?” He searches through drawers but can’t find it. “I wish I had a way to keep track of what I have and where I store it.”

**Lunch**\
Over lunch, Ben chats with a friend who recently made an insurance claim after a fire. “I had to list everything I lost, and I couldn’t remember half of it,” they say. Ben realizes he has no record of the value of his belongings in case of an emergency.

**Afternoon**\
Later, Ben shops online for home supplies. He considers buying a new drill but hesitates. “Wait… did I lend mine to a friend? Or is it just buried somewhere in the garage?” He has no way to track loaned or misplaced items.

**Evening**\
As Ben relaxes in the evening, he thinks about how much easier life would be if he had a system to log his belongings, track their location, and record their value for insurance purposes. “If I had a tool to organize my home inventory, I’d save time, money, and stress,” he resolves.


## Business Requirement

This system will provide a way to maintain an inventory of personal belongings, track their location, record their estimated value, and monitor loaned items in order to improve day-to-day organization and simplify insurance claim preparation.

## Use Cases and Functional Requirements

#### UC1: Manage Inventory Items
- [FR1.1: The system shall allow the user to create a new item with a name, description, and estimated value.](https://github.com/spoonula/CS690-FinalProject/issues/1)
- [FR1.2: The system shall allow the user to update an item's name, description, and estimated value.](https://github.com/spoonula/CS690-FinalProject/issues/2)
- [FR1.3: The system shall allow the user to delete an item.](https://github.com/spoonula/CS690-FinalProject/issues/3)

#### UC2: Track Item Locations
- [FR2.1: The system shall allow the user to create a location.](https://github.com/spoonula/CS690-FinalProject/issues/4)
- [FR2.2: The system shall allow the user to update the name of a location.](https://github.com/spoonula/CS690-FinalProject/issues/5)
- [FR2.3: The system shall allow the user to assign a location to an item.](https://github.com/spoonula/CS690-FinalProject/issues/6)
- [FR2.4: The system shall allow the user to delete a location if it contains no items.](https://github.com/spoonula/CS690-FinalProject/issues/7)
- [FR2.5: The system shall prevent the user from deleting a location if it contains one or more items.](https://github.com/spoonula/CS690-FinalProject/issues/8)

#### UC3: Search and Retrieve Items
- [FR3.1: The system shall allow the user to search for an item by name.](https://github.com/spoonula/CS690-FinalProject/issues/9)
- [FR3.2: The system shall allow the user to filter item search by location.](https://github.com/spoonula/CS690-FinalProject/issues/10)
- [FR3.3: The system shall display item details including name, description, location, estimated value, and loan status.](https://github.com/spoonula/CS690-FinalProject/issues/11)

#### UC4: Track Loaned Items
- [FR4.1: The system shall allow the user to create a new borrower.](https://github.com/spoonula/CS690-FinalProject/issues/12)
- [FR4.2: The system shall allow the user to update the name of a borrower.](https://github.com/spoonula/CS690-FinalProject/issues/13)
- [FR4.3: The system shall allow the user to delete a borrower if no items are currently loaned to that borrower.](https://github.com/spoonula/CS690-FinalProject/issues/14)
- [FR4.4: The system shall prevent the user from deleting a borrower if one or more items are currently loaned to that borrower.](https://github.com/spoonula/CS690-FinalProject/issues/16)
- [FR4.5: The system shall allow the user to mark an item as loaned.](https://github.com/spoonula/CS690-FinalProject/issues/17)
- [FR4.6: The system shall allow the user to record the borrower name, loan date, and expected return date for a loaned item.](https://github.com/spoonula/CS690-FinalProject/issues/18)
- [FR4.7: The system shall allow the user to mark a loaned item as returned.](https://github.com/spoonula/CS690-FinalProject/issues/19)

#### UC5: Generate Reports
- [FR5.1: The system shall generate a CSV report listing items with their location and estimated value.](https://github.com/spoonula/CS690-FinalProject/issues/20)
- [FR5.2: The system shall allow the user to generate the inventory report with or without loaned items included.](https://github.com/spoonula/CS690-FinalProject/issues/21)
- [FR5.3: The system shall generate a CSV report listing loaned items, borrower names, loan dates, expected return dates, and overdue status.](https://github.com/spoonula/CS690-FinalProject/issues/22)

## Non-Functional Requirements

- [NFR1: Usability- The system shall provide clear console prompts and messages so that a user with basic computer skills can complete common tasks without special training.](https://github.com/spoonula/CS690-FinalProject/issues/23)
- [NFR2: Performance- The system shall display search results and menu responses within 2 seconds under normal usage conditions.](https://github.com/spoonula/CS690-FinalProject/issues/24)
- [NFR3: Data Accuracy / Validation- The system shall validate user input and reject invalid data, including blank required fields, negative item values, and invalid dates.](https://github.com/spoonula/CS690-FinalProject/issues/25)
- [NFR4: Reliability- The system shall store and retrieve item, location, borrower, and loan data consistently without data corruption during normal operation.](https://github.com/spoonula/CS690-FinalProject/issues/26)
- [NFR5: Maintainability- The system shall be organized into logical components so that future updates can be made more easily.](https://github.com/spoonula/CS690-FinalProject/issues/27)

## Constraints

- C1: The user interface shall be console-based.
- C2: The software shall be developed using .NET 10.
- C3: The system is intended for a single-user academic project environment.

## Prototype

Prototype is available here: (https://excalidraw.com/#json=zSCtXnXxpj8PU7PgjYQ-k,EGQ2Qh5Yoqz00rRuOo_UkQ)

## Prioritization Definition
- **priority: high** are items of most critical functionality that when completed will form a rudimentary app that meets the most essential requirements. These are to be done in the first iteration.
- **priority: medium** are items of importance especially pertaining to the user's ability to use the application longer term (such as editing and deleting data). These are to be split between the first and second iterations.
- **priority: low** are items to round out the application and complete the functional requirements. These are to be done in the second iteration.

## Design
- [Domain Model](https://github.com/spoonula/CS690-FinalProject/wiki/Design#Domain-Model)
- [Activity Diagrams](https://github.com/spoonula/CS690-FinalProject/wiki/Design#activity-diagrams)
- [UI](https://github.com/spoonula/CS690-FinalProject/wiki/Design#UI)
- [Architecture Diagram](https://github.com/spoonula/CS690-FinalProject/wiki/Design#architecture-diagram)

## Documentation
- [User Documentation](https://github.com/spoonula/CS690-FinalProject/wiki/User-Documentation)
- [Deployment Documentation](https://github.com/spoonula/CS690-FinalProject/wiki/Deployment-Documentation)
- [Development Documentation](https://github.com/spoonula/CS690-FinalProject/wiki/Developer-Documentation)