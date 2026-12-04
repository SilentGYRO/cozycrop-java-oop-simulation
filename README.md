# CozyCrop: Virtual Farming & Economy Simulator

A text-based Java simulation sandbox modeling biological crop growth cycles, livestock care routines, and a dynamic marketplace economy for **OOP101 – Object-Oriented Programming** (Information Technology Department, College of Informatics and Computing Sciences, Batangas State University – The National Engineering University, Alangilan Campus, First Semester, AY 2026–2027).

## Project Background & Objectives

Simulation games are useful for learning resource management when backed by a clear structure that prevents chaotic code and conflicting system states. **CozyCrop** addresses the challenge of building a static event-based simulation sandbox with coordinated processes so issues like harvesting unripe crops or negative animal stats do not occur.

### General Objective
Develop a Java-based application that simulates a virtual farming ecosystem covering biological crop growth cycles, livestock care routines, and a dynamic marketplace economy.

### Specific Objectives
* Model discrete time steps (days) that influence physical environment states such as soil moisture and weather
* Automate state changes for individual crops from seeds to mature, harvestable items
* Implement a dynamic market pricing module where buying and selling rates shift based on item rarity and supply
* Establish validation layers that prevent illegal actions, such as planting crops without tilling soil or overdrawing player funds

## Target Users
* **The Player (Farmer):** Uses text menus to till plots, plant seeds, irrigate crops, feed animals, check market prices, and advance the day cycle.
* **Game Designer (Admin Mode):** Uses administrative access keys to override game settings, manipulate crop growth speed, simulate extreme weather events, or adjust baseline market values.

## Proposed Features

| Feature | Description |
| :--- | :--- |
| Grid-Based Plot Tracker | Manages a collection of land plots, maintaining independent attributes for soil readiness, moisture saturation, and occupying vegetation. |
| Biological Growth Engine | Advances crop maturities sequentially each day, factoring in environmental inputs like sunlight or drought conditions. |
| Dynamic Marketplace Hub | A merchant terminal where players spend funds on seeds and feed, or sell harvested crops at fluctuating prices. |
| Livestock Care Monitor | Tracks animal metrics (hunger, happiness, productivity) and generates animal products (milk, eggs) if structural needs are met. |
| Day & Weather Cycle Manager | Simulates random weather patterns (Sunny, Rainy, Drought) that directly modify crop hydration levels across days. |

## OOP101 Concepts Applied

| OOP Concept | How It Will Be Used |
| :--- | :--- |
| Classes and Objects | Blueprints such as `FarmPlot`, `Crop`, and `Animal` are instantiated dynamically in memory (e.g., `plot_A1`, `TomatoCrop`, `Cow`). |
| Methods | Functional actions like `tillSoil()`, `waterPlot()`, `harvest()`, and `calculateMarketPrice()` handle internal state calculations and parameter adjustments. |
| Encapsulation | Sensitive parameters (`hydrationLevel`, `daysToMature`, `playerWallet`) are labeled `private`, with access and validation logic routed through getters and public setters. |
| Inheritance | A general parent class `Crop` establishes core characteristics, while subclasses like `Tomato` and `Corn` inherit those components and add unique variables such as heat tolerance or multi-harvest flags. |
| Polymorphism | The main game loop holds an array of base `Crop` references and calls an overridden `grow()` method to execute distinct botanical growth rules depending on whether the object is a Root Crop or a Vine Crop. |
| Abstraction | An abstract class or interface called `Marketable` defines standard transaction rules so items intended for sale standardize their return values. |
| Exception Handling | `try-catch` structures isolate errors, such as throwing `SoilNotPreparedException` when planting on un-tilled soil or `InsufficientResourcesException` when running out of water. |
| Arrays/Data Handling | A two-dimensional array of `FarmPlot` objects represents the physical farm grid layout, while an `ArrayList<Animal>` tracks livestock population growth. |

## Proposed Classes

| Class | Purpose | Main Attributes | Main Methods |
| :--- | :--- | :--- | :--- |
| `Crop` (Base) | Blueprint for all vegetation items | `name`, `daysToMature`, `hydrationLevel`, `baseValue` | `grow()`, `isHarvestable()` |
| `Tomato` (Child) | Specialized crop with vine-based attributes | `isTrellised`, `regrowCycles` | `grow()` (Overridden), `supportVine()` |
| `FarmPlot` | Tracks individual grid coordinates on the farm | `isTilled`, `moistureScore`, `currentCrop` | `till()`, `irrigate()`, `clearPlot()` |
| `Livestock` | Manages farm animal state tracking | `species`, `hungerLevel`, `isProductive` | `feed()`, `collectProduct()` |
| `Marketplace` | Evaluates and handles financial trading | `seedInventory`, `marketDemandMultiplier` | `buySeeds()`, `sellHarvest()` |
| `GameEngine` | Orchestrates time progression and system inputs | `currentDay`, `currentWeather`, `playerWallet` | `advanceDay()`, `displayFarmStatus()` |

## Program Flow
1. **Launch & Initialization:** `GameEngine` runs, instantiating the grid array of `FarmPlot` objects and setting the player's starter wallet balance.
2. **Main Game Loop:** The player is presented with a terminal menu showing the current day, weather status, and global farm layout overview.
3. **Player Operations:** The player selects an action (such as Manage Plots), picks a specific plot, and tries to till, water, or plant seeds from inventory. Attempting an invalid action (such as watering an empty plot or planting on untilled dirt) throws an input exception, returns a descriptive error message, and safely loops back to the menu.
4. **Market Transactions:** The player switches to the Marketplace view to sell accumulated inventory items or buy higher-tier seeds.
5. **Day Progression:** Selecting Sleep/End Day calls `advanceDay()`, rolling a new random weather state, updating moisture scores of all plots, ticking growth updates on all living crops, checking animal hunger, and refreshing market price indexes.

## Expected Output & Limitations

### Expected Output
A functional Java application acting as an interactive text-based farming simulation sandbox that demonstrates Java and OOP concepts through dynamic datasets, biological growth tracking with custom validation pathways, financial calculations via abstract mechanics, and formatted status dashboards.

### Project Limitations
* **No Long-Term File Saves:** Game states are stored dynamically in-memory; closing the application resets progress to Day 1.
* **Text-Only Terminal Interface:** The grid map and menu selection screens are rendered completely through ASCII/Unicode characters in the terminal console with no graphics windows.
* **Closed Economy System:** The marketplace reacts exclusively to internal randomized demand modifiers rather than connected online user databases.

## Team & Course Details
* **Team Name:** Ga Ey Ro
* **Team Number:** N/A
* **Section:** BSIT-2113
* **Prepared By:** Reyes, Josef Angelo M. (SR Code: `25-05644`, GitHub: `SilentGYRO`)
* **Instructor:** Mr. Juriel U. Comia (OOP101)
