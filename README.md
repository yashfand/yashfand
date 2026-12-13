![Yash Fand — Industrial and Logistics Engineer | Storage → Kitting → Assembly](https://raw.githubusercontent.com/yashfand/yashfand/main/assets/material-flow.svg)

I design material flow for manufacturing and build the software that supports it. My work connects engineering bills of materials, production routings and warehouse records to the decisions made on the floor — where to deliver a part, how many to pick and how to fit it at the line.

[Material planning](#material-planning)　·　[Kitting automation](#kitting-automation)　·　[Warehouse design](#warehouse-design)　·　[Engineering tools](#engineering-tools)　·　[Research](#research)

## Material planning

### 01　PFEP Analyzer & Readiness Dashboard

`Python`  `SQLite`  `Microsoft Access`  `JD Edwards`  `SAP EWM`  `Power BI`  `DAX`

A part can have a warehouse location and still be missing a delivery plan at one of the stations that uses it. I built my **Plan for Every Part** workflow around the part–station pair so that a valid setup at one station cannot hide a gap elsewhere.

| Stage | What I built |
| :--- | :--- |
| **Trace demand** | Connect components in the bill of materials to manufacturing routings to identify where each part is consumed. |
| **Reconcile setup** | Compare each required part–station pair with the delivery methods and storage locations in warehouse records. |
| **Investigate gaps** | Use Power Query and DAX to compare coverage across production areas, drill into individual parts and isolate records missing a station assignment. |

> **Example**　Part A17 has Kanban delivery at Assembly and no setup at Finishing. A part-number lookup finds a match. The station-level check shows **1 of 2 locations configured** and directs the planner to Finishing.

## Kitting automation

### 02　Kitting Sign Sheet Control Center

`Python`  `SQLite`  `Proplanner`  `Excel`  `ReportLab`

I built a desktop application that converts product configurations and kit assignments into **illustrated picking sheets**. The challenge is that different options can change the quantity of a single component, while different builds can also require exactly the same cart.

**Configuration processing** → Match product options to kit assignments, apply quantity exceptions and flag unexpected zero quantities for review.

**Cart consolidation** → Compare the resulting kit contents and group configurations that share the same parts and quantities.

**Document generation** → Generate illustrated PDFs with the applicable quantities and highlight overrides so the picker can identify what changed.

#### Maintaining the rules as products change

| Companion tool | Engineering logic |
| :--- | :--- |
| **Product Option Transition Tracker** | Compare descriptions and effective dates within the same product branch. Separate uncertain replacement candidates for review. |
| **Kitting Exception Updater** | Carry reviewed replacements into proposed exception rows, skip duplicates and keep additions separate for validation. |

## Warehouse design

### 03　Container capacity & rack space

`JavaScript`  `HTML`  `Offline browser applications`

**Tote Capacity Optimizer**　I compare part orientations across container sizes and calculate which constraint limits the load. For example, if the geometry allows 24 pieces but the weight limit allows 18, the working capacity is **18 pieces per tote**.

**Rack Space Optimizer**　I built a search that compares combinations of tote lanes within a fixed shelf width. It accounts for clearance and lane count so a planner can compare feasible arrangements by unused width.

**Warehouse Layout Improvement**　I reviewed storage assignments and consolidated racks to free floor space while maintaining access to materials.

## Engineering tools

### 04　BOM analysis & daily operations

| Application | Implementation |
| :--- | :--- |
| **Forward & Reverse BOM Explorer** · VBA | Select an effective date, expand an assembly into components or trace a component back through its parent assemblies. |
| **BOM Quantity Analyzer** · Python | Compare component quantities across engineering variations to locate configuration-specific differences. |
| **Daily Logistics KPI Dashboard** · Python | Launch six reports individually or in a batch, monitor progress, review run history and export a combined PDF for daily management meetings. |

## Research

**Building energy modeling**　As a graduate research assistant, I used BEopt and EnergyPlus to study building energy performance.

**NBA scoring analysis**　I used multiple linear regression to explore how game performance measures relate to points scored.

---

*Examples use fictional data. Workplace source code, internal documents and production records remain private.*
