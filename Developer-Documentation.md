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
* Or you may click the [link](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/releases/tag/v1.0.0) to access it from the Deployment Documentation.

### Extract the file
* Locate the TripPlannerProject.zip in your downloads folder
     * Extra the file by right clicking the zip file and selecting `Extract All...`
* Run the Program
     * Open your terminal of choice (e.g. Windows PowerShell)
     * Navigate to file where the application was saved (Example: `C:\Users\drthr\Downloads\TripPlannerProject`)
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

