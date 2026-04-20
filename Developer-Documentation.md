# InventoryApp Developer Guide

## Overview

InventoryApp is a console-based .NET application for managing personal inventory. It uses a simple layered structure separating user interface, business logic, and data persistence.

The application supports item management, location management, and CSV report generation.

## Technology Stack

- C# / .NET
- Spectre.Console (UI)
- System.Text.Json (data storage)
- CsvHelper (CSV report generation)

## Project Structure

```
InventoryApp/
  Models/
  Services/
  Persistence/
  UI/
  Data/
  Reports/
```

## Application Flow

```
Program → App → Menu (UI) → Manager (Services) → JsonStore → JSON Files
```

- `Program` starts the application
- `App` handles the main menu
- UI classes handle user interaction
- Managers contain business logic
- `JsonStore` persists data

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

## Services

### ItemManager

Responsible for:

- Loading items from storage
- Creating items
- Updating items
- Deleting items
- Assigning or removing locations
- Validating item data
- Saving changes to storage

### LocationsManager

Responsible for:

- Loading locations from storage
- Creating locations
- Retrieving locations
- Saving changes to storage

## Persistence

### JsonStore<T>

Handles file-based persistence using JSON.

Responsibilities:

- Ensure data files exist
- Load data into memory (`List<T>`)
- Save data back to disk

Files used:

```
Data/items.json
Data/locations.json
```

## UI Layer

The UI uses Spectre.Console to provide interactive terminal menus.

### Key Classes

- `App` — main application entry and routing
- `ItemsMenu` — item-related workflows
- `LocationsMenu` — location-related workflows
- `ReportsMenu` — report generation
- `PromptHelpers` — shared input validation methods

## Data Relationships

- Items reference locations via `LocationId`
- `LocationId` is nullable to allow unassigned items
- Location details are resolved through `LocationsManager`

## Reports

Reports are generated using CsvHelper.

### Inventory Report

- Collects item data
- Resolves location names
- Outputs CSV file

Example fields:

- Item Name
- Location
- Estimated Value

## Extending the Application

### Adding a New Entity

1. Create a model in `Models/`
2. Create a manager in `Services/`
3. Use `JsonStore<T>` for persistence
4. Add UI flows in `UI/`
5. Route to UI in `App`

### Adding a New Feature

1. Add logic to the appropriate manager
2. Update UI menus
3. Persist changes using existing store pattern

### Adding a New Report

1. Add a new option in `ReportsMenu`
2. Gather data from managers
3. Shape data into rows
4. Write using CsvHelper
5. Save to `Reports/`

## Design Decisions

- **GUIDs** are used for unique identifiers
- **Nullable LocationId** allows unassigned items
- **JSON storage** keeps persistence simple and local
- **Separate managers** isolate business logic
- **Shared instances** ensure consistent data access across menus

## Notes

- The application is designed for a single-user environment
- No database or external services are required
- Data is stored locally in JSON files