# AutoClicker

A simple prototype AutoClicker application built with .NET 10.0 and WPF.

## Features
- Automatic clicking at configurable intervals
- Toggle the AutoClicker on/off with the F8 key
- Lightweight and portable single-file executable

## Requirements
- Windows 10 or later
- .NET 10.0 runtime (included when published as single file)

## Usage
1. Run the AutoClicker application
2. Configure the desired click delay (in milliseconds)
3. Press **F8** to toggle the AutoClicker on/off
4. The application will continue running in the background while active

## Controls
- **F8**: Toggle AutoClicker on/off

## Building
1. Clone the repository
2. Ensure you have .NET 10.0 SDK installed
3. Run `dotnet build` to build the project
4. Run `dotnet publish -c Release -p:PublishSingleFile=true` to create a portable executable

## Release
The application is published as a single self-contained executable for easy distribution.

## Notes
- The application runs in the background after pressing F8
- Click delay can be adjusted in the application interface
- Exit the application from the system tray or taskbar