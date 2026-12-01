# Blazor Kanban Features

A sample Blazor project demonstrating key Syncfusion Kanban features and common usage patterns for card management and board configuration.

## Overview

This repository contains a small sample application that illustrates the primary features of the Syncfusion [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component. Use it as a reference to learn how to bind data, configure swimlanes, validate work-in-progress, and customize card templates.

## Features

- **Kanban Board Visualization** - Organizes and displays tasks using an intuitive card-based Kanban interface.
- **Column-Based Workflow Management** - Groups tasks into customizable workflow stages for better process tracking.
- **Drag-and-Drop Support** - Allows users to move cards between columns and update task status interactively.
- **Card Customization** - Displays key task information such as title, description, priority, assignee, and status.
- **Work Item Tracking** - Helps monitor task progress from creation to completion through different workflow stages.
- **Swimlane Support** - Demonstrates organizing tasks into logical groups for improved visibility and management.
- **Dynamic Data Binding** - Binds Kanban cards to a data source and reflects changes in real time.
- **Responsive Layout** - Provides a consistent Kanban experience across desktop, tablet, and mobile devices.
- **Syncfusion Kanban Integration** - Showcases the configuration and usage of the Syncfusion Kanban component in a Blazor application.
- **Agile Project Management Scenario** - Demonstrates how Kanban boards can be used to manage projects, workflows, and team activities efficiently.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CreatingKanbanSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CreatingKanbanSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/getting-started-with-server-app

**Online examples**: https://blazor.syncfusion.com/demos/kanban/overview?theme=fluent2