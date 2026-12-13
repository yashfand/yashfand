# Yash Fand

**Industrial & Logistics Engineer · Material Flow · Manufacturing Analytics**

I plan how parts move from the warehouse to the assembly line. I build tools that help teams spot missing deliveries before launch, pick the right kit for each build and fit more material into limited rack space.

[Material flow](#material-flow) · [Kitting](#kitting) · [Warehouse design](#warehouse-design) · [Engineering changes](#engineering-changes) · [Reporting](#reporting) · [Research](#research)

## Material flow

### Plan for Every Part (PFEP) Analyzer

I built a Python workflow that connects bills of materials, manufacturing routings and warehouse records. It identifies where each component is needed and compares that demand with the delivery methods and storage locations on record.

**Tools** · Python, SQLite, Microsoft Access, SAP EWM, JD Edwards

<details>
<summary>Why I check each part at each station</summary>

In this fictional example, one component goes to two stations. A lookup by part number alone would make the component look ready.

| Part | Station | Delivery method | Review |
| --- | --- | --- | --- |
| A17 | Assembly | Kanban | Configured |
| A17 | Finishing | — | Needs setup |

The planner can follow up on Finishing without disturbing the existing Assembly setup.

</details>

### PFEP Readiness Dashboard

I built a Power BI view that lets planners compare setup coverage across production areas and drill into individual parts. It separates parts with missing station assignments so planners can investigate those records independently.

**Tools** · Power BI, Power Query, DAX

## Kitting

### Kitting Sign Sheet Control Center

I built a desktop application that turns product options and kit assignments into illustrated picking sheets. It checks quantity exceptions, flags unexpected zero quantities and groups configurations that need identical kit contents.

**Tools** · Python, SQLite, ReportLab, Excel, Proplanner

<details>
<summary>How a configuration changes the picking sheet</summary>

Imagine a standard kit needs two clips and a heavy-duty option needs four. A picker needs one clear quantity for the build in front of them. The application resolves the applicable quantity before generating the sheet and highlights overrides for review.

</details>

### Product Option Transition Tracker

I developed a tool to identify candidate replacements when engineering options change. It compares descriptions and effective dates within the same product branch, then separates uncertain matches for review.

### Kitting Exception Updater

I built a companion workflow that takes reviewed replacements and prepares new exception rows. It skips duplicates and separates proposed additions so a planner can check them before adoption.

## Warehouse design

| Project | Engineering decision |
| --- | --- |
| **Tote Capacity Optimizer** | Compare part orientations and container sizes, then check whether dimensions or allowable weight limit the quantity. Built with HTML and JavaScript. |
| **Rack Space Optimizer** | Compare combinations of tote lanes within a fixed shelf width while accounting for clearance and lane count. Runs offline in a browser. |
| **Warehouse Layout Improvement** | Review storage assignments and consolidate racks to free floor space while maintaining material access. |

## Engineering changes

| Project | What it helps an engineer do |
| --- | --- |
| **Forward & Reverse BOM Explorer** · Excel VBA | Expand an assembly into components or trace a component back to its parent assemblies for a selected date. |
| **BOM Quantity Analyzer** · Python | Review component quantities across engineering variations and investigate differences between configurations. |

## Reporting

### Daily Logistics KPI Dashboard

I built a Python desktop dashboard that runs six daily reports individually or together. The team can monitor progress, review recent runs and export a combined PDF for daily management meetings.

## Research

**NBA scoring analysis** · I explored how to estimate NBA points using multiple linear regression.

**Building energy modeling** · As a graduate research assistant, I worked with BEopt and EnergyPlus to study building energy performance.

---

*This portfolio describes my engineering work at a high level. Examples are fictional. Workplace source code, production records and internal documents are excluded.*
