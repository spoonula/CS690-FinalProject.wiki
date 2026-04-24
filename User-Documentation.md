# InventoryApp User Guide

## Overview

InventoryApp is a console-based application for managing personal inventory. It allows you to:

- Create and store items
- Assign items to locations
- Loan items to borrowers and track returns
- Browse and view item details
- Manage locations and borrowers
- Generate reports as CSV files

The application runs locally in the terminal and stores data in simple JSON files.

## Getting Started

Run the application from the project folder:
`dotnet run`

You will see the main menu:

- Items
- Locations
- Borrowers
- Reports
- Exit

Use the arrow keys to navigate and press **Enter** to select an option.

## Managing Items

### Create an Item

1. Select **Items**
2. Select **Create Item**
3. Enter:
- Item name
- Description
- Estimated value
4. Choose whether to assign a location

Notes:
- Item names must be unique and must not be empty
- Estimated value must be a valid number
- Currency symbols (e.g., `$`) are accepted and cleaned automatically

### Browse Items

1. Select **Items**
2. Select **Search/Browse Items**
3. Optionally filter by location
4. Search or scroll through items
5. Select an item

### Item Actions

After selecting an item, you can:

- View Details
- Update Item
- Delete Item
- Assign / Change Location
- Mark as Loaned
- Mark as Returned (only available if item is loaned)
- Back

### View Item Details

Displays:

- Name
- Description
- Location
- Estimated Value
- Loan Status
- Borrower (if loaned)
- Loan Date (if loaned)
- Expected Return Date (if loaned)

### Assign or Change Location

1. Open an item
2. Select **Assign / Change Location**
3. Choose one of the following:
- Select an existing location
- Create a new location
- Remove the current location
- Go back

### Loan an Item

1. Open an item
2. Select **Mark as Loaned**
3. Select a borrower:
- Choose an existing borrower
- Create a new borrower
- Go back (cancels loaning)
4. Enter:
- Loan date
- Expected return date

Notes:
- An item can only be loaned if it is not already loaned
- When an item is loaned, its location is cleared

### Return an Item

1. Open a loaned item
2. Select **Mark as Returned**
3. Confirm the return
4. Enter the return date
5. Optionally assign a new location

## Managing Locations

### Create a Location

1. Select **Locations**
2. Select **Create Location**
3. Enter a location name

Notes:
- Location names must be unique
- Locations can be assigned during item creation or later

## Managing Borrowers

### Create a Borrower

1. Select **Borrowers**
2. Select **Create Borrower**
3. Enter a borrower name

### Edit or Delete a Borrower

1. Select **Borrowers**
2. Select **Edit/Delete Borrower**
3. Choose a borrower
4. Select an action

Notes:
- Borrower names must be unique

## Reports

### Inventory Report

1. Select **Reports**
2. Select **Inventory Report**
3. Choose whether to include loaned items
4. Confirm report generation

The report includes:

- Item Name
- Location
- Estimated Value
- Loan Status

### Loaned Items Report

1. Select **Reports**
2. Select **Loaned Items Report**
3. Confirm report generation

The report includes:

- Item Name
- Borrower Name
- Loan Date
- Expected Return Date
- Overdue Status

## Data Storage

The application stores data locally in:

- Data/items.json
- Data/locations.json
- Data/borrowers.json
- Data/loans.json

Generated reports are saved in:

- Reports/

## Tips

- Use **Back** to return to previous menus at any time
- Use search within selection menus to quickly find items or borrowers
- Assigning locations helps organize and filter items
- Loan status is shown directly in item details for quick reference
