# InventoryApp User Guide

## Overview

InventoryApp is a console-based application for managing personal inventory. It allows you to:

- Create and store items
- Assign items to locations
- Browse and view item details
- Manage locations
- Generate an inventory report as a CSV file

The application runs locally in the terminal and stores data in simple JSON files.

## Getting Started

Run the application from the project folder:
`dotnet run`

You will see the main menu:

- Items
- Locations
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
- Item names must unique and must not be empty
- Estimated value must be a valid number
- Currency symbols (e.g., `$`) are accepted and cleaned automatically

### Browse Items

1. Select **Items**
2. Select **Search/Browse Items**
3. You may filter by a location
4. Key through or search the list of items
5. Select an item from the list

### Item Actions

After selecting an item, you can:

- View Details
- Delete Item
- Assign / Change Location
- Back

### View Item Details

Displays:

- Name
- Description
- Location
- Estimated Value
- Loan Status

### Assign or Change Location

1. Open an item
2. Select **Assign / Change Location**
3. Choose one of the following:
   - Select an existing location
   - Create a new location
   - Remove the current location
   - Go back

## Managing Locations

### Create a Location

1. Select **Locations**
2. Select **Create Location**
3. Enter a location name

Locations can be assigned to items during creation or later.

## Reports

### Generate Inventory Report

1. Select **Reports**
2. Select **Inventory Report**

A CSV file will be created in the `Reports` folder.

The report includes:

- Item Name
- Location
- Estimated Value (formatted with two decimal places)

## Data Storage

The application stores data locally in the following files:
- Data/items.json
- Data/locations.json


Generated reports are saved in:
- Reports/


## Tips

- Use **Back** to return to previous menus at any time
- Use search within selection menus to quickly find items
- Assigning locations helps organize and filter items