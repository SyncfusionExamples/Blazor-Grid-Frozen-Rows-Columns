# Blazor Grid Frozen Rows and Columns

## Overview

This repository contains sample applications that demonstrate frozen rows and frozen columns in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). The samples show how specific rows and columns can remain visible while users scroll through large datasets, improving navigation and data analysis scenarios. The repository includes separate implementations for Blazor Server and Blazor WebAssembly applications and demonstrates DataGrid configurations related to frozen content and movable freeze separators.

## Key Features

- Demonstrates frozen rows in the Syncfusion Blazor DataGrid.
- Demonstrates frozen columns in the Syncfusion Blazor DataGrid.
- Shows how selected columns can remain visible while horizontally scrolling the Grid.
- Shows how selected rows can remain visible while vertically scrolling the Grid.
- Demonstrates adjusting frozen column directions.
- Demonstrates moving frozen columns by dragging the column separator.
- Includes separate implementations for both Blazor Server and Blazor WebAssembly hosting models.
- Corresponds to the Syncfusion Blazor DataGrid frozen rows and columns feature documentation.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (Wasm/Server -> `Grid_Frozen.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (Wasm/Server -> `Grid_Frozen.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project Structure

- `Frozen_Server/` — contains the Blazor Server implementation demonstrating frozen rows and frozen columns in the Syncfusion Blazor DataGrid.
- `Frozen_Wasm/` — contains the Blazor WebAssembly implementation demonstrating frozen rows and frozen columns in the Syncfusion Blazor DataGrid.
- `Frozen_Server/Pages/` — contains the page that renders the frozen-row and frozen-column DataGrid sample.
- `Frozen_Wasm/Pages/` — contains the page that renders the frozen-row and frozen-column DataGrid sample.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to this feature, see: https://help.syncfusion.com/grid-sdk/blazor/data-grid/frozen-column

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
