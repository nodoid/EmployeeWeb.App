# Projects and dependencies analysis

This document provides a comprehensive overview of the projects and their dependencies in the context of upgrading to .NETCoreApp,Version=v11.0.

## Table of Contents

- [Executive Summary](#executive-Summary)
  - [Highlevel Metrics](#highlevel-metrics)
  - [Projects Compatibility](#projects-compatibility)
  - [Package Compatibility](#package-compatibility)
  - [API Compatibility](#api-compatibility)
- [Aggregate NuGet packages details](#aggregate-nuget-packages-details)
- [Top API Migration Challenges](#top-api-migration-challenges)
  - [Technologies and Features](#technologies-and-features)
  - [Most Frequent API Issues](#most-frequent-api-issues)
- [Projects Relationship Graph](#projects-relationship-graph)
- [Project Details](#project-details)

  - [EmployeeWeb.App\EmployeeWeb.App.csproj](#employeewebappemployeewebappcsproj)
  - [EmployeeWeb.Shared\EmployeeWeb.Shared.csproj](#employeewebsharedemployeewebsharedcsproj)


## Executive Summary

### Highlevel Metrics

| Metric | Count | Status |
| :--- | :---: | :--- |
| Total Projects | 2 | All require upgrade |
| Total NuGet Packages | 2 | All compatible |
| Total Code Files | 8 |  |
| Total Code Files with Incidents | 3 |  |
| Total Lines of Code | 289 |  |
| Total Number of Issues | 5 |  |
| Estimated LOC to modify | 3+ | at least 1.0% of codebase |

### Projects Compatibility

| Project | Target Framework | Difficulty | Package Issues | API Issues | Est. LOC Impact | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [EmployeeWeb.App\EmployeeWeb.App.csproj](#employeewebappemployeewebappcsproj) | net10.0 | 🟢 Low | 0 | 3 | 3+ | AspNetCore, Sdk Style = True |
| [EmployeeWeb.Shared\EmployeeWeb.Shared.csproj](#employeewebsharedemployeewebsharedcsproj) | net10.0 | 🟢 Low | 0 | 0 |  | ClassLibrary, Sdk Style = True |

### Package Compatibility

| Status | Count | Percentage |
| :--- | :---: | :---: |
| ✅ Compatible | 2 | 100.0% |
| ⚠️ Incompatible | 0 | 0.0% |
| 🔄 Upgrade Recommended | 0 | 0.0% |
| ***Total NuGet Packages*** | ***2*** | ***100%*** |

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 3 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 1131 |  |
| ***Total APIs Analyzed*** | ***1134*** |  |

## Aggregate NuGet packages details

| Package | Current Version | Suggested Version | Projects | Description |
| :--- | :---: | :---: | :--- | :--- |
| Microsoft.AspNetCore.Components.WebAssembly | 10.0.8 |  | [EmployeeWeb.App.csproj](#employeewebappemployeewebappcsproj) | ✅Compatible |
| Microsoft.AspNetCore.Components.WebAssembly.DevServer | 10.0.8 |  | [EmployeeWeb.App.csproj](#employeewebappemployeewebappcsproj) | ✅Compatible |

## Top API Migration Challenges

### Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |

### Most Frequent API Issues

| API | Count | Percentage | Category |
| :--- | :---: | :---: | :--- |
| T:System.Uri | 2 | 66.7% | Behavioral Change |
| M:System.Uri.#ctor(System.String) | 1 | 33.3% | Behavioral Change |

## Projects Relationship Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;EmployeeWeb.App.csproj</b><br/><small>net10.0</small>"]
    P2["<b>📦&nbsp;EmployeeWeb.Shared.csproj</b><br/><small>net10.0</small>"]
    P1 --> P2
    click P1 "#employeewebappemployeewebappcsproj"
    click P2 "#employeewebsharedemployeewebsharedcsproj"

```

## Project Details

<a id="employeewebappemployeewebappcsproj"></a>
### EmployeeWeb.App\EmployeeWeb.App.csproj

#### Project Info

- **Current Target Framework:** net10.0
- **Proposed Target Framework:** net11.0
- **SDK-style**: True
- **Project Kind:** AspNetCore
- **Dependencies**: 1
- **Dependants**: 0
- **Number of Files**: 42
- **Number of Files with Incidents**: 2
- **Lines of Code**: 221
- **Estimated LOC to modify**: 3+ (at least 1.4% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["EmployeeWeb.App.csproj"]
        MAIN["<b>📦&nbsp;EmployeeWeb.App.csproj</b><br/><small>net10.0</small>"]
        click MAIN "#employeewebappemployeewebappcsproj"
    end
    subgraph downstream["Dependencies (1"]
        P2["<b>📦&nbsp;EmployeeWeb.Shared.csproj</b><br/><small>net10.0</small>"]
        click P2 "#employeewebsharedemployeewebsharedcsproj"
    end
    MAIN --> P2

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 3 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 1043 |  |
| ***Total APIs Analyzed*** | ***1046*** |  |

<a id="employeewebsharedemployeewebsharedcsproj"></a>
### EmployeeWeb.Shared\EmployeeWeb.Shared.csproj

#### Project Info

- **Current Target Framework:** net10.0
- **Proposed Target Framework:** net11.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 0
- **Dependants**: 1
- **Number of Files**: 5
- **Number of Files with Incidents**: 1
- **Lines of Code**: 68
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P1["<b>📦&nbsp;EmployeeWeb.App.csproj</b><br/><small>net10.0</small>"]
        click P1 "#employeewebappemployeewebappcsproj"
    end
    subgraph current["EmployeeWeb.Shared.csproj"]
        MAIN["<b>📦&nbsp;EmployeeWeb.Shared.csproj</b><br/><small>net10.0</small>"]
        click MAIN "#employeewebsharedemployeewebsharedcsproj"
    end
    P1 --> MAIN

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 88 |  |
| ***Total APIs Analyzed*** | ***88*** |  |

