# Blazor DataGrid – Custom Command Editing

## Overview

This sample demonstrates how to perform editing operations in the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) using custom command buttons. The Grid is configured with built-in CRUD support through `GridEditSettings`, while row-level editing actions are exposed through a dedicated command column. Users can edit, delete, save, and cancel changes directly from the Grid by clicking command buttons without relying on double-click editing.

## Features

- Uses the Syncfusion Blazor `SfGrid` component with a strongly typed data source.
- Binds data using the `DataSource` property (`Orders` collection).
- Configures editing using `GridEditSettings`:
  - `AllowAdding="true"`
  - `AllowEditing="true"`
  - `AllowDeleting="true"`
  - `AllowEditOnDblClick="false"`
- Uses a custom command column implemented with `GridCommandColumns`.
- Provides row-level CRUD actions through:
  - `CommandButtonType.Edit`
  - `CommandButtonType.Delete`
  - `CommandButtonType.Save`
  - `CommandButtonType.Cancel`

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomCommandEditing.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomCommandEditing.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

- `Pages/Home.razor` — contains the `SfGrid` implementation, column definitions, command button configuration, sample data generation, and the `Order` model.

## Support and feedback
- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Full documentation on Blazor DataGrid globalization and localization: https://help.syncfusion.com/grid-sdk/blazor/data-grid/global-local

## License
This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
