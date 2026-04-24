# InventoryApp Deployment Guide

## Overview

InventoryApp is a console-based application built with .NET. It runs locally and does not require a database or server.

This guide explains how to download, build, and run the application.

## Prerequisites

Before running the application, make sure you have:

- .NET SDK version 10
- A terminal or command prompt

You can verify your .NET installation with:

```
dotnet --version
```

## Download the Application

1. Go to the Releases page:
https://github.com/spoonula/CS690-FinalProject/releases

2. Select the latest release

3. Download the **Source code (zip)** file

4. Extract the zip file to a location on your machine

## Run the Application

Open a terminal and navigate to the extracted project folder (InventoryApp)

Then run:

```
dotnet run
```

This command will automatically restore dependencies and build the project if needed.

The application will start and display the main menu.

## Build the Application (Optional)

To build the project without running it:

```
dotnet build
```

## Data and Report Files

The application automatically creates the following folders and files:

### Data Files

```
Data/items.json
Data/locations.json
Data/borrowers.json
Data/loans.json
```

These files store all application data.

### Report Files

```
Reports/
```

CSV reports are generated and saved here.

## First Run Behavior

- Required data files are created automatically if they do not exist
- The application starts with an empty inventory
- You can immediately begin creating items, locations, and borrowers
- Loan tracking becomes available once items and borrowers are created

## Notes

- The application runs entirely locally
- No internet connection is required after downloading
- No database setup is needed
- All data is stored in JSON files in the project directory
