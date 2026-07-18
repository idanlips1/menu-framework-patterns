# Menu Framework Patterns

## Overview

A reusable console-menu exercise that implements the same nested-menu behavior through two decoupling approaches: interface-based listeners and C# event delegates.

## Problem Statement

Create an extensible console menu system where menu items can contain subitems and trigger application actions without coupling menu infrastructure to the application-specific behavior.

## Key Concepts Covered

- Interfaces and dependency inversion
- Event delegates and event-driven programming
- Observer-style listeners
- Nested menu composition
- Separation of reusable framework code from application actions

## Approach

The solution contains parallel menu implementations. The interfaces version notifies `IMenuItemListener` implementations such as date, time, version, and lowercase-letter actions. The events version uses an `ItemClickedEventHandler` delegate. A test project builds equivalent menus with both approaches and runs the same application actions through each.

## Implementation Details

- `MenuItem` supports hierarchical submenus and user navigation.
- `MainMenu` exposes creation, attachment, and display operations.
- `MenuLogic` renders choices, validates input, and controls navigation.
- The interfaces implementation attaches listener objects to menu items.
- The events implementation attaches delegate handlers to item-click events.

## Technologies and Libraries Used

- C#
- .NET Framework 4.7.2
- .NET console APIs

## Project Structure

```text
.
├── MenuFrameworkPatterns.sln
├── Ex04.Menus.Interfaces/  # Listener-based menu implementation
├── Ex04.Menus.Events/      # Event-delegate menu implementation
├── Ex04.Menus.Test/        # Example application using both versions
└── README.md
```

## How to Run the Project

Open `MenuFrameworkPatterns.sln` in Visual Studio on Windows with the .NET Framework 4.7.2 Developer Pack installed, then build and run `Ex04.Menus.Test`.

## Example Usage

The demo presents date, time, version, and lowercase-letter-count actions through both menu implementations.

## Key Takeaways

- Interfaces and events can both decouple UI infrastructure from application behavior.
- Event delegates provide lightweight subscription for notification-style interactions.
- Listener interfaces make dependencies explicit and can be easier to test and substitute.

## Project Origin

Developed collaboratively with Shahar Shvili as part of Object-Oriented Programming in C# coursework, then reorganized and documented as a portfolio project.
