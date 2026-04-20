# InventoryApp Deployment Guide

## Overview

InventoryApp is a console-based application built with .NET. It runs locally and does not require a database or server.

This guide explains how to download, build, and run the application.

## Prerequisites

Before running the application, make sure you have:

- .NET SDK installed (version compatible with the project)
- A terminal or command prompt

You can verify your .NET installation with:
```
dotnet --version
```

## Download the Application

Clone the repository:
```
git clone https://github.com/spoonula/CS690-FinalProject.git
```

Navigate to the project directory:
```
cd CS690-FinalProject/InventoryApp
```

## Install Dependencies

Restore required packages:
```
dotnet restore
```

## Run the Application

Start the application with:
```
dotnet run
```

The application will open in the terminal and display the main menu.

## Build the Application

To build the project:
```
dotnet build
```

## Data and Report Files

The application automatically creates the following folders and files:

### Data Files
```
Data/items.json
Data/locations.json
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
- You can immediately begin creating items and locations

## Notes

- The application runs entirely locally
- No internet connection is required after downloading
- No database setup is needed
- All data is stored in JSON files in the project directory