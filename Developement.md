## Developer Guide

### Project Structure

```
TripPlannerApp/
├── Models/             // Hotel.cs, Stop.cs, Restaurant.cs
├── Services/           // TripPlanner.cs (core app logic)
├── Program.cs          // Console menu

TripPlanner.Tests/
├── TripPlannerTests.cs // xUnit test suite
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

### Build for Release

Use this to generate distributable files:
```bash
cd TripPlannerProject
dotnet publish
```
Then to zip for GitHub release:
```bash
zip -r TripPlannerApp-v2.0.0.zip *
```

---

## Final Notes

- For best results, use the **release ZIP** to run the app.
- The "Source Code (zip)" on GitHub is auto-generated and does **not** include compiled output.
- Use the GitHub Issues tab to provide feedback or report bugs.

---
