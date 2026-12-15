
<p align="center">
  <img src="src/main/resources/FitnessLogo.png" alt="FitBuddy Logo" width="220"/>
</p>

<h1 align="center">FitBuddy</h1>

<p align="center">
  <strong>A Java-based fitness activity analysis application.</strong>
  <br/>
  Import, analyze, and evaluate your workouts with detailed performance metrics.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Apache%20Maven-Build%20Tool-C71A36?logo=apachemaven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/Java%20Swing-GUI-blue?logo=java&logoColor=white" alt="Java Swing"/>
  <img src="https://img.shields.io/badge/XML-TCX%20Parsing-006699?logo=xml&logoColor=white" alt="XML"/>
</p>

---

## Overview

**FitBuddy** is a Java application designed to process, analyze, and evaluate physical fitness activities using data exported in the **Training Center XML (TCX)** format.

The application extracts workout information, processes activity metrics, and generates meaningful performance statistics. It supports both a Command-Line Interface (CLI) and a Graphical User Interface (GUI), allowing users to interact with their fitness data through different execution modes.

In addition to analyzing imported activities, FitBuddy allows users to manually register workouts, calculate calories burned, evaluate cardiovascular performance, and monitor daily calorie-burning goals.

## Key Features

- **TCX File Processing:** Import and parse fitness activities from TCX files using XML processing.
- **Activity Management:** Load multiple activities and manually register new workouts.
- **Performance Metrics:** Calculate total distance, duration, average heart rate, speed, and pace.
- **Calorie Estimation:** Estimate calories burned using heart-rate-based and MET-based calculation methods.
- **VO₂ Max Evaluation:** Calculate and evaluate estimated cardiovascular fitness using age and resting heart rate.
- **Heart Rate Zone Analysis:** Analyze workout intensity through heart rate zones.
- **Daily Goals:** Set daily calorie-burning targets and track goal achievements.
- **Multiple Interfaces:** Execute the application through either CLI or GUI.
- **Input Validation:** Validate user information, activity metrics, and date formats.

## Technology Stack

<p align="center">
  <a href="https://www.java.com/">
    <img src="https://skillicons.dev/icons?i=java" width="48" alt="Java"/>
  </a>
  <a href="https://maven.apache.org/">
    <img src="https://skillicons.dev/icons?i=maven" width="48" alt="Maven"/>
  </a>
  <a href="https://www.w3.org/XML/">
    <img src="https://skillicons.dev/icons?i=xml" width="48" alt="XML"/>
  </a>
  <a href="https://git-scm.com/">
    <img src="https://skillicons.dev/icons?i=git" width="48" alt="Git"/>
  </a>
</p>

| Technology | Purpose |
|---|---|
| Java 21 | Core application development and business logic |
| Java Swing | Graphical user interface |
| Apache Maven | Project configuration and build automation |
| XML DOM | Parsing and processing TCX activity files |
| Java Collections | Managing activities, laps, and trackpoints |
| Git | Version control |

## Application Architecture

FitBuddy follows a layered object-oriented structure that separates data processing, business logic, user interface, and interaction management.

### 1. Application Entry Point

**`Main`**

The main entry point of the application.

- Determines the execution mode based on the provided command-line arguments.
- Launches the CLI when arguments are supplied.
- Initializes the GUI when no arguments are provided.

### 2. Application Model

Responsible for representing fitness activities and processing imported TCX data.

| Class | Responsibility |
|---|---|
| `Activities` | Maintains a collection of fitness activities. |
| `Activity` | Represents an individual workout and provides access to its metrics. |
| `Laps` | Represents individual laps within an activity. |
| `Tracks` | Groups trackpoints belonging to a lap. |
| `Trackpoints` | Stores individual measurements such as time, distance, altitude, speed, and heart rate. |

### 3. XML File Processing

The XML processing component handles the extraction and conversion of fitness data.

| Class | Responsibility |
|---|---|
| `ArgumentReader` | Parses CLI arguments and extracts user information and TCX file paths. |
| `XMLFileReader` | Reads TCX files and converts XML activity nodes into application objects. |
| `ArrayListConverter` | Generic utility for converting XML `NodeList` elements into Java collections. |

The processing workflow follows this sequence:

1. Read the supplied TCX file.
2. Parse its XML structure.
3. Extract activity information.
4. Convert XML elements into Java objects.
5. Organize activities into laps and trackpoints.
6. Make the resulting data available for calculations.

### 4. Calculation Engine

The calculation engine provides reusable components for computing fitness metrics.

**Calculator Interface**

Defines a generic contract for calculation classes operating on an `Activity`.

Implementations include:

| Class | Description |
|---|---|
| `TotalDistanceCalculator` | Calculates the total distance covered. |
| `TotalTimeCalculator` | Calculates the total activity duration. |
| `AvgHeartRateBpmCalculator` | Computes average heart rate. |
| `MinPaceCalculator` | Calculates the minimum pace. |
| `MaxPaceCalculator` | Calculates the maximum pace. |
| `CompositeCalculator` | Combines calculation operations. |

### 5. Calorie Calculation

**`CalorieCalculator`**

Estimates the energy expenditure of a fitness activity using two different approaches.

**Heart-rate-based calculation**

Uses:
- User's biological sex.
- Age.
- Weight.
- Average heart rate.
- Activity duration.

The implementation uses sex-specific equations to estimate calorie expenditure.

**MET-based calculation**

Uses the Metabolic Equivalent of Task (MET) approach:

\[
Calories = MET \times Weight \times Duration_{hours}
\]

The `METValuesHashMap` class maintains MET values for different physical activities and provides a default MET value of 3.5 for activities without a predefined value.

### 6. Cardiovascular Performance Analysis

**`VO2max`**

Provides functionality for estimating VO₂ Max using age and resting heart rate, estimating calories based on the calculated value, and evaluating cardiovascular performance.

**`ZoneEvaluation`**

Provides functionality for analyzing heart rate zones and evaluating workout intensity.

### 7. Daily Goal Management

**`DailyGoalAchievementLogic`**

Aggregates calorie expenditure from multiple activities and organizes the results by date.

- Groups activities using the `yyyy-MM-dd` date format.
- Calculates total daily calories burned.
- Compares daily calorie expenditure against the user's target.
- Identifies days on which the daily goal was achieved.

### 8. Graphical User Interface

The GUI is implemented using Java Swing and uses `CardLayout` to organize the application workflow into separate screens.

| Component | Responsibility |
|---|---|
| `ViewUI` | Main GUI container and navigation management. |
| `WelcomeCard` | Initial application screen. |
| `InputCard` | Collects user information and daily goals. |
| `FormulaCard` | Provides calculation options. |
| `OutputCard` | Displays activity analysis and calculated results. |
| `LogoPanel` | Provides reusable logo and visual layout functionality. |
| `ControllerUI` | Handles user interactions and connects the interface with application logic. |

**ControllerUI** coordinates:
- Navigation between interface screens.
- TCX file selection and loading.
- Manual activity registration.
- User input validation.
- Fitness metric calculations.
- Dynamic updates of activity results.
- Daily goal evaluation.

## Project Structure

```text
Fit-Buddy/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── org/example/
│       │       ├── Main.java
│       │       │
│       │       ├── Activities.java
│       │       ├── Activity.java
│       │       ├── Laps.java
│       │       ├── Tracks.java
│       │       ├── Trackpoints.java
│       │       │
│       │       ├── ArgumentReader.java
│       │       ├── XMLFileReader.java
│       │       ├── ArrayListConverter.java
│       │       │
│       │       ├── Calculator.java
│       │       ├── CompositeCalculator.java
│       │       ├── TotalDistanceCalculator.java
│       │       ├── TotalTimeCalculator.java
│       │       ├── AvgHeartRateBpmCalculator.java
│       │       ├── MinPaceCalculator.java
│       │       ├── MaxPaceCalculator.java
│       │       │
│       │       ├── CalorieCalculator.java
│       │       ├── METValuesHashMap.java
│       │       ├── VO2max.java
│       │       ├── ZoneEvaluation.java
│       │       ├── DailyGoalAchievementLogic.java
│       │       │
│       │       ├── ControllerUI.java
│       │       ├── ViewUI.java
│       │       ├── WelcomeCard.java
│       │       ├── InputCard.java
│       │       ├── FormulaCard.java
│       │       ├── OutputCard.java
│       │       ├── LogoPanel.java
│       │       └── ConsoleOutputStream.java
│       │
│       └── resources/
│           ├── FitnessLogo.png
│           └── logo.png
│
├── cycling_activity_1.tcx
├── walking_activity_1.tcx
├── pom.xml
└── README.md
```

## Prerequisites

Before running FitBuddy, make sure you have installed:

- **Java Development Kit (JDK) 21** or later.
- **Apache Maven** 3.x.
- Git (optional, for cloning the repository).

Verify your installations:

```bash
java -version
mvn -version
```

## Installation

Clone the repository:

```bash
git clone https://github.com/AnastasisDrougas/Fit-Buddy.git
```

Navigate to the project directory:

```bash
cd Fit-Buddy
```

Build the application using Maven:

```bash
mvn clean package
```

This generates the executable JAR file inside the `target/` directory.

## Running the Application

### Graphical User Interface (GUI)

To launch the graphical interface:

```bash
java -jar target/CoachFitness-1.0-SNAPSHOT.jar
```

The GUI provides a guided workflow for entering user information, importing activities, selecting calculation methods, and viewing the resulting analysis.

### Command-Line Interface (CLI)

The CLI supports processing TCX files directly through command-line arguments.

```bash
java -jar target/CoachFitness-1.0-SNAPSHOT.jar \
  -w 71 \
  -s m \
  -a 20 \
  cycling_activity_1.tcx
```

**Arguments:**

| Argument | Description |
|---|---|
| `-w` | User weight in kilograms. |
| `-s` | User sex (`m` or `f`). |
| `-a` | User age in years. |
| `*.tcx` | One or more TCX activity files. |

Example with multiple activities:

```bash
java -jar target/CoachFitness-1.0-SNAPSHOT.jar \
  -w 71 -s m -a 20 \
  cycling_activity_1.tcx walking_activity_1.tcx
```

## Supported Activity Data

FitBuddy processes fitness information available in TCX files, including:

- Activity information.
- Lap information.
- Trackpoint timestamps.
- Geographic position.
- Altitude.
- Distance.
- Speed.
- Heart rate.
- Cadence.
- Activity duration.

The available metrics depend on the information provided by the imported TCX file.

## Future Improvements

Potential improvements include:

- Additional fitness activity formats (GPX, FIT).
- Historical performance visualization.
- Advanced workout statistics.
- Exportable activity reports.
- More comprehensive fitness evaluation.
- Automated testing and expanded test coverage.

---

<p align="center">
  <strong>FitBuddy — Track your activity. Understand your performance.</strong>
</p>
