## Developer Guide

### Project Structure

```
TripPlannerApp/
├── Models/             // Hotel.cs, Stop.cs, Restaurant.cs
├── Services/           // TripPlanner.cs (core app logic)
├── Program.cs          // Console menu

TripPlanner.Tests/
├── TripPlannerTests.cs        // xUnit test suite
├── ItineraryFormatterTests.cs // Format Output test
```

---
### Get Started
- Run the following command to clone it in your local
   - `git clone https://github.com/YourRepo/TripPlannerProject.git` 

---

### Modules Explained

- `Program.cs` – Entry point; displays menu and calls logic
- `TripPlanner.cs` – Handles all business logic for managing and displaying data
- `Models/` – Simple data models with overridden `ToString()` for clean output
- `TripPlannerTests.cs` – Contains xUnit unit tests for core features

---

### Testing Details

You can run the test suite like this:
```bash
cd TripPlanner.Tests
dotnet test
```

Tests included:
- AddHotel increases count
- AddStop increases count

Test support functions:
- `TestAddHotel(Hotel h)`
- `TestAddStop(Stop s)`

---

### Development

The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:
* Create a branch
* Do your changes
* Test Locally and make sure they pass
* Commit/push your branch
* Create a pull request

---

### Build for Release

Use this to generate distributable files:
```bash
cd TripPlannerProject
dotnet publish
```
Then to zip for GitHub release:
```bash
zip -r TripPlannerApp-vX.X.X.zip *
```

---
