# InventoryApp Developer Guide

## Overview

InventoryApp is a console-based .NET application for managing personal inventory. It follows a layered architecture separating user interface, business logic, and data persistence.

The application supports:

- Item management
- Location management
- Borrower management
- Loan tracking (loan/return lifecycle)
- CSV report generation

## Technology Stack

- C# / .NET
- Spectre.Console (UI)
- System.Text.Json (data storage)
- CsvHelper (CSV report generation)
- xUnit (unit testing)

## Project Structure

```
InventoryApp/
Models/
Services/
Persistence/
UI/
Data/
Reports/

InventoryApp.Tests/
```

## Application Flow

```
Program → App → Menu (UI) → Manager (Services) → JsonStore → JSON Files
```

- `Program` starts the application
- `App` handles top-level routing
- UI classes manage user interaction
- Managers contain business logic
- `JsonStore<T>` handles persistence

## Models

### Item

Represents an inventory item.

Properties:

- `Guid Id`
- `string Name`
- `string Description`
- `decimal EstimatedValue`
- `Guid? LocationId`

### Location

Represents a physical or logical location.

Properties:

- `Guid Id`
- `string Name`

### Borrower

Represents a person or entity borrowing an item.

Properties:

- `Guid Id`
- `string Name`

### Loan

Represents the loan lifecycle of an item.

Properties:

- `Guid Id`
- `Guid ItemId`
- `Guid BorrowerId`
- `DateTime LoanDate`
- `DateTime ExpectedReturnDate`
- `DateTime? ReturnedDate`

Notes:

- An item can only have one active loan
- Active loan = `ReturnedDate == null`

## Services

### ItemManager

Responsible for:

- Loading items
- Creating items
- Updating items
- Deleting items
- Assigning/removing locations
- Bulk reassignment of item locations
- Validating item data
- Persisting changes

### LocationsManager

Responsible for:

- Loading locations
- Creating locations
- Updating locations
- Deleting locations
- Validating uniqueness

Key behaviors:

- A location can only be deleted if it contains no items
- Location deletion is coordinated with item reassignment logic in the UI layer

### BorrowersManager

Responsible for:

- Loading borrowers
- Creating borrowers
- Updating borrowers
- Deleting borrowers
- Enforcing name uniqueness

Key behaviors:

- A borrower can only be deleted if they have no active loans
- Borrower deletion is coordinated with loan resolution logic in the UI layer

### LoansManager

Responsible for:

- Creating loans
- Ensuring one active loan per item
- Marking items as returned
- Retrieving active loans
- Determining loan status

Key behaviors:

- Prevents duplicate active loans per item
- Tracks loan lifecycle via `ReturnedDate`
- Supports batch return operations

### ReportsManager

Responsible for:

- Generating inventory reports
- Generating loaned items reports
- Writing CSV output

Key behaviors:

- Filters items based on loan status
- Resolves borrower and location names
- Calculates overdue status
- Centralizes CSV export logic

## Persistence

### JsonStore<T>

Handles file-based persistence using JSON.

Responsibilities:

- Ensure file existence
- Load data into memory
- Save data to disk

Files:

```
Data/items.json
Data/locations.json
Data/borrowers.json
Data/loans.json
```

## UI Layer

Uses Spectre.Console for interactive terminal UI.

### Key Classes

- `App` — main routing
- `ItemsMenu` — item workflows
- `LocationsMenu` — location workflows
- `BorrowersMenu` — borrower workflows
- `ReportsMenu` — report workflows
- `PromptHelpers` — shared validation

### Design Pattern

Menus:

- Handle input/output only
- Delegate logic to managers
- Coordinate multi-step workflows
- Do not contain core business rules

## Data Relationships

- Item → Location via `LocationId`
- Loan → Item via `ItemId`
- Loan → Borrower via `BorrowerId`

Notes:

- Location is cleared when item is loaned
- Location is reassigned on return via shared UI flow
- Borrower names are resolved dynamically

## Loan Lifecycle

1. Item is available
2. User marks item as loaned
3. Loan record is created
4. Item location is cleared
5. User marks item as returned
6. Return date is recorded
7. User is prompted to optionally assign a return location
8. Location is updated if selected

## Deletion Workflows

### Location Deletion

Behavior:

- A location **cannot be deleted** if it contains items
- If items exist, the user must resolve them before deletion

Resolution options:

- Transfer items to an existing location (only shown if available)
- Create a new location and transfer items
- Clear the location from all items (set to null)
- Cancel

After resolution:

- User is prompted again to confirm deletion

Design notes:

- UI handles resolution flow
- `ItemManager` performs bulk reassignment
- `LocationsManager` performs final deletion

### Borrower Deletion

Behavior:

- A borrower **cannot be deleted** if they have active loans
- If loans exist, the user must resolve them first

Resolution options:

- Return all loaned items
- Remove loaned items from inventory
- Cancel

Return flow:

- Uses the same return interface as `ItemsMenu`
- For each item:
- Mark as returned
- Prompt for optional return location

After resolution:

- User is prompted again to confirm deletion

Design notes:

- Ensures consistency with item-level return behavior
- Avoids duplicating return logic
- Uses batch-first approach with per-item confirmation

## Reports

### Inventory Report

Features:

- Optional inclusion of loaned items
- Displays loan status

Fields:

- Item Name
- Location
- Estimated Value
- Loan Status

### Loaned Items Report

Features:

- Lists active loans only
- Calculates overdue status

Fields:

- Item Name
- Borrower Name
- Loan Date
- Expected Return Date
- Overdue Status

## Testing

Uses xUnit.

### Strategy

Test:

- Managers (core logic)
- ReportsManager (data shaping and CSV output)

Do not test:

- Spectre.Console UI directly

### Test Isolation

Managers accept file paths:

```csharp
new ItemManager("test-items.json");
```

Benefits:

- No shared state
- No working directory changes
- Safe parallel execution

### Test Coverage Areas

- Item creation and uniqueness
- Location assignment/removal
- Location deletion constraints
- Borrower uniqueness
- Borrower deletion constraints
- Loan creation and constraints
- Loan return lifecycle
- Report filtering and output

## Extending the Application

### Adding a New Entity

1. Create model in `Models/`
2. Create manager in `Services/`
3. Use `JsonStore<T>`
4. Add UI flows
5. Wire into `App`

### Adding a New Feature

1. Add logic to manager
2. Update UI
3. Persist via store

### Adding a New Report

1. Add method to `ReportsManager`
2. Shape data into DTO/anonymous objects
3. Use shared CSV writer
4. Expose via `ReportsMenu`

## Design Decisions

- **GUIDs** for unique identifiers
- **Nullable LocationId** for flexibility
- **Loan model instead of flags** for lifecycle tracking
- **Manager pattern** for separation of concerns
- **UI-coordinated workflows** for complex operations (delete, return)
- **Centralized reporting service** for reuse
- **JSON storage** for simplicity
- **Constructor-based file paths** for testability

## Notes

- Single-user application
- No external services or database
- Local JSON storage