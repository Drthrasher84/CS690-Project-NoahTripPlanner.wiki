# Deployment – v1.0.0

This document explains how to download and run the Noah Trip Planner console application.

---

### SDKs & Tools
- You need to have [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download)
- Terminal access (Windows Command Prompt, PowerShell, or macOS/Linux terminal)
- Must have internet access

---

### Download the Program
* Open the latest release on CS690-Final Project
* Or you may click the [link](https://github.com/Drthrasher84/CS690-NoahTripPlanner/releases/tag/v1.0.0) to access it from the Deployment Documentation.

### Testing
* CD into the solution folder
     * `cd CS690-NoahTripPlanner/TripPlannerApp`
* Run the test command
     * `dotnet test`
If you can see the test passing, you successfully have the development enviroment

### Running 
* Go Inside the project directory
    * `cd TripPlannerProject` CD into solution
    * `cd TripPlannerApp` CD into project
    * `dotnet run`

### Development
The repository is protected so you can not directly commit to the main branch.  Please follow the steps to contribute to the project:
* Create a branch
* Do you changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
     * dotnet publish
     * `zip -r TripPlannerProject *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes

