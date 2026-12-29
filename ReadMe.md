# Student self-study hours planner

A C# WPF coursework application for organising modules and estimating weekly study time from credits, teaching hours and semester duration.

## Features

- Enter module code, name, credits, weekly class hours and semester dates.
- Add modules to a list and clear the displayed list.
- Calculate study hours and remaining hours using the `CourseData` class library.

The coursework assumes 10 hours per credit over a semester. The current `StudyHours()` implementation uses `(credits × 10) / (semester weeks − weekly class hours)`; verify that formula and input validation against your required academic rules before relying on the estimates.

## Build and run

Requires Windows and a toolchain that supports the original `.NET 5` Windows WPF target (an older, unsupported framework). Open the solution in Visual Studio with the .NET desktop development workload:

- [`ST10102647_Lufuno_Student_Self-study_Program.sln`](ST10102647_Lufuno_Student_Self-study_Program/ST10102647_Lufuno_Student_Self-study_Program.sln)

Restore NuGet packages, select the WPF application as the startup project and press F5. Use the Add Modules screen and enter the required data.

## Layout

- `ClassLibrary2/CourseData.cs` — data and study-hour calculations.
- `ST10102647_Lufuno_Student_Self-study_Program/` — WPF application and module-entry screen.

This is a learning project. Contributions are welcome; open an issue to discuss major changes.
