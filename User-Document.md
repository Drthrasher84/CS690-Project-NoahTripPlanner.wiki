# Noah Trip Planner – User Guide (v1.0.0)

This guide explains how to run and use the Noah Trip Planner console application to organize stops, hotels, and restaurants by day.

## How to Run the Application

Follow the steps in the [Deployment Document](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/wiki/Developer-Documentation) to you in your local.

## Main Menu

```
Noah's Trip Planning Assistant

1. Manage Hotels
2. Manage Trip Stops
3. Manage Restaurants
4. View Itinerary
5. Exit

Enter your choice:
```

## Features

### 1. Manage Hotels
- Add hotel name, address, check-in/out time, and assigned day
- View, edit, or delete hotel entries

Example of Adding New Hotel: <img width="160" alt="image" src="https://github.com/user-attachments/assets/e4425c7a-bc91-4319-b497-6906a8c45546" />

Example of Information for New Hotel: <img width="296" alt="image" src="https://github.com/user-attachments/assets/976eea0d-12ac-45ed-9540-4b7c479d1311" />

Example of how to delete an entry: <img width="513" alt="image" src="https://github.com/user-attachments/assets/de3c276a-a878-43e5-94de-35c54b2ed3a0" />


### 2. Manage Trip Stops
- Add stop name, notes, and assigned day
- View, edit, or delete stop entries

### 3. Manage Restaurants
- Add restaurant name, location, and assigned day
- View, edit, or delete restaurant entries

## View Itinerary

The itinerary groups all entries by day. For each day, it lists:
- 🏨 Hotel (if available)
- 🍽️ Restaurants
- 📍 Stops

### Example Output:
```
--- Trip Itinerary (Grouped by Day) ---

📅 Monday
  🏨 Hotel: Hotel, 123 Main St. Muncie, Indiana (Check-in: 4pm, Check-out: 11am)
  🍽️ Restaurants:
    - Pizza King, Muncie
  📍 Stops:
    - Ball State University (Free Campus Tour)
```

## Notes

- This version does **not** save your entries between runs.
- All information is in-memory only and resets after closing the app.
- A future version will support saving and exporting your trip.
