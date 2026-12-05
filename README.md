# OceanFleet

OceanFleet is a console-based Java application for managing cargo vessel performance records. It lets a user enter vessel details, look up a vessel by its unique ID, and identify the vessel(s) with the highest average speed.

## Why This Project

Tracking vessel performance is a common operational need in fleet and logistics systems. OceanFleet provides a small, focused implementation of that workflow as a clean Java/Maven project. The goal of the project is to model vessel data clearly, apply core Java and object-oriented programming concepts, and build the solution incrementally through well-defined use cases with unit test coverage.

## What the Application Does

- Accepts multiple vessel records from the console.
- Stores vessel records in memory during a program run.
- Searches for a vessel by its vessel ID.
- Displays the matching vessel's details in a readable format.
- Finds and displays the high-performance vessel(s) based on the maximum average speed.
- Handles the "vessel not found" case gracefully.

## Use Cases and Implementation

The project was developed using a use-case-driven workflow. Each use case was implemented and tested in a dedicated feature branch and then merged into `develop`.

### UC1 - Create Vessel Model

**Purpose:** Represent a vessel as a domain object.

**Implementation:**
- Added the `Vessel` class in `com.oceanfleet.model`.
- Fields:
  - `vesselId` (`String`) - unique identifier for the vessel
  - `vesselName` (`String`) - display name of the vessel
  - `averageSpeed` (`double`) - average speed in knots
  - `vesselType` (`String`) - category/type such as Cargo, Tanker, Cruise
- Provided:
  - a no-argument constructor
  - a parameterized constructor
  - getters and setters for all fields

**Why it matters:** This separates data representation from business logic and UI, making the rest of the application easier to build and test.

### UC2 - Store Vessel Records

**Purpose:** Maintain a collection of vessel performance records.

**Implementation:**
- Added `VesselUtil` in `com.oceanfleet.util`.
- Internally stores records in a `List<Vessel>` backed by an `ArrayList`.
- Key methods:
  - `addVesselPerformance(Vessel vessel)` - adds a vessel record
  - `getVesselList()` - returns a defensive copy of the internal list
  - `setVesselList(List<Vessel> vesselList)` - replaces the internal list using a defensive copy

**Why it matters:** Using the Java Collections Framework keeps record management simple and flexible. Defensive copying protects the internal state from unintended external modification.

### UC3 - Search Vessel by ID

**Purpose:** Retrieve a vessel record using its unique ID.

**Implementation:**
- Added `getVesselById(String vesselId)` in `VesselUtil`.
- Uses a linear search over the vessel list.
- Compares IDs with exact string matching (`equals`), so the search is case-sensitive.
- Returns:
  - the matching `Vessel` object when found
  - `null` when no vessel matches

**Why it matters:** This provides a direct lookup flow for the console user and demonstrates collection traversal and object comparison.

### UC4 - Identify High-Performance Vessels

**Purpose:** Find the vessel(s) with the highest average speed.

**Implementation:**
- Added `getHighPerformanceVessels()` in `VesselUtil`.
- Handles the empty-list case by returning an empty list.
- Uses a two-pass approach:
  1. Scan all vessels to determine the maximum average speed.
  2. Collect all vessels whose speed matches that maximum.
- Uses `Double.compare(...)` when matching the maximum speed.
- Returns a list, so ties are supported (multiple vessels can share the top speed).

**Why it matters:** Real data can contain ties. Returning all top performers makes the result accurate instead of arbitrarily picking one vessel.

### UC5 - Console User Interface

**Purpose:** Provide an interactive command-line workflow for the application.

**Implementation:**
- Added `UserInterface` in `com.oceanfleet.ui`.
- `main` creates the UI and starts the application.
- The `run()` method coordinates the flow:
  1. Read the number of vessels.
  2. Read vessel details and store them.
  3. Prompt for a vessel ID and display the search result.
  4. Display high-performance vessel(s).
- Input format for vessel details:

  ```text
  vesselId:vesselName:averageSpeed:vesselType
  ```

- Output format for a vessel:

  ```text
  <vesselId> | <vesselName> | <vesselType> | <averageSpeed> knots
  ```

**Why it matters:** This connects the model and utility logic into a complete, runnable application with a clear user flow.

### UC6 - OOP Refactoring and Encapsulation Improvements

**Purpose:** Improve code structure, readability, and safety.

**Implementation:**
- Refactored the UI into smaller methods (`addVessels`, `searchVessel`, `displayHighPerformanceVessels`, `displayVessel`).
- Kept responsibilities separated across packages:
  - `model` for data
  - `util` for business logic / collection operations
  - `ui` for console interaction
- Strengthened encapsulation in `VesselUtil` by using defensive copies in `getVesselList()` and `setVesselList()`.
- Preserved behavior while making the code easier to maintain and test.

**Why it matters:** The refactor makes the design cleaner without changing the user-facing behavior.

## Project Structure

```text
OceanFleet/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── oceanfleet/
    │               ├── model/
    │               │   └── Vessel.java
    │               ├── ui/
    │               │   └── UserInterface.java
    │               └── util/
    │                   └── VesselUtil.java
    └── test/
        └── java/
            └── com/
                └── oceanfleet/
                    ├── model/
                    │   └── VesselTest.java
                    ├── ui/
                    │   └── UserInterfaceTest.java
                    └── util/
                        ├── VesselUtilTest.java
                        └── VesselUtilHighPerformanceTest.java
```

## Technology Stack

- **Java 17** - core language
- **Maven** - build and dependency management
- **JUnit 5 (Jupiter)** - unit testing
- **Java Collections Framework (`List`, `ArrayList`)** - in-memory record storage
- **Git & GitHub** - version control and collaboration

## Concepts Demonstrated

- Object-Oriented Programming (OOP)
- Encapsulation and defensive copying
- Separation of concerns (model / utility / UI)
- Java Collections and list traversal
- Linear search
- Maximum value identification
- Handling tie cases in result selection
- Console I/O with `Scanner`
- Unit testing with JUnit 5
- Use-case-driven, branch-based development

## How to Run

### Prerequisites

- Java 17 or later installed
- Maven installed

### Compile

```bash
mvn clean compile
```

### Run Tests

```bash
mvn test
```

### Run the Application

Run the `UserInterface` main class from your IDE, or use Maven exec if configured. A simple way from the command line after compilation is:

```bash
mvn -q -DskipTests compile exec:java -Dexec.mainClass="com.oceanfleet.ui.UserInterface"
```

> Note: The `exec-maven-plugin` is not declared in `pom.xml`. If you prefer not to add it, run the main class directly from your IDE (IntelliJ IDEA / Eclipse / VS Code).

## Sample Console Flow

**Input:**

```text
Enter the number of vessels to be added
3
Enter vessel details
V001:Sea King:25.5:Cargo
Enter vessel details
V002:Ocean Star:18.0:Tanker
Enter vessel details
V003:Wave Rider:25.5:Cruise
Enter the Vessel Id to check speed
V002
```

**Output:**

```text
V002 | Ocean Star | Tanker | 18.0 knots
High performance vessels are
V001 | Sea King | Cargo | 25.5 knots
V003 | Wave Rider | Cruise | 25.5 knots
```

**If the vessel ID is not found:**

```text
Vessel Id V999 not found.
```

## Testing Coverage

The project includes JUnit 5 tests for the main behaviors:

- **`VesselTest`** - constructors, getters/setters, and updating vessel details.
- **`VesselUtilTest`** - list initialization, adding vessels, insertion order, defensive copy behavior, and vessel lookup by ID (including case sensitivity and empty-list search).
- **`VesselUtilHighPerformanceTest`** - highest-speed selection, tie handling, empty-list behavior, and result correctness.
- **`UserInterfaceTest`** - end-to-end console flow for existing/non-existing IDs and high-performance output formatting.

## Development Workflow

- `main` contains the stable baseline.
- `develop` is used for integration.
- Each use case was implemented on a `feature/UCx-*` branch.
- Feature branches were merged after implementation/testing, producing a traceable, incremental history.

## Possible Future Improvements

- Validate input format and handle invalid numeric values gracefully.
- Replace `null` return for missing vessels with `Optional<Vessel>`.
- Add persistence (file/database) so records survive after the program exits.
- Add sorting/filtering options (by type, speed range, name).
- Package the app as an executable JAR with a configured main class.

## Author

Developed by Dheeraj as a use-case-driven Java console application project.
