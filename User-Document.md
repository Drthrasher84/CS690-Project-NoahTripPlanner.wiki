# Noah Trip Planner – User Guide (v2.0.0)

Welcome to the **Noah Trip Planner** console application. This tool helps you organize your trip by managing hotels, stops, and restaurants, all grouped by day.

---

## How to Run the Application

Follow the steps in the [Deployment Document](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/wiki/Developer-Documentation) to run the application on your local machine.

---

##  Main Menu

Upon launching the app, you will see the following main menu:

Noah's Trip Planning Assistant

1. Manage Hotels
2. Manage Trip Stops
3. Manage Restaurants
4. View Itinerary
5. Exit

Enter your choice:

---

## Features

### 1. 🏨 Manage Hotels
- Add hotel name, address, check-in/out time, and assigned day
- View, edit, or delete hotel entries

**Adding a New Hotel:**  
This screen prompts for hotel details like name, address, and day.  
![Add Hotel](https://github.com/user-attachments/assets/e4425c7a-bc91-4319-b497-6906a8c45546)

**Hotel Information Input:**  
An example of completed input with check-in and check-out times.  
![Hotel Info](https://github.com/user-attachments/assets/976eea0d-12ac-45ed-9540-4b7c479d1311)

**Deleting a Hotel Entry:**  
Choose the entry number to remove a hotel from your list.  
![Delete Hotel](https://github.com/user-attachments/assets/de3c276a-a878-43e5-94de-35c54b2ed3a0)

---

### 2. 📍 Manage Trip Stops
- Add stop name, notes, and assigned day
- View, edit, or delete stop entries

**Adding a New Stop:**
This screen prompts for stop details like name, day of visit, and an optional notes field.
![Add Stop](https://github.com/user-attachments/assets/8067b80e-fd40-48b4-b51d-64e827556aee)

`**Editing and Deleting Stops is the same as in the Hotel Entry.**`

---

### 3. 🍽️ Manage Restaurants
- Add restaurant name, location, and assigned day
- View, edit, or delete restaurant entries

**Adding a New Restaurant**
This screen prompts for details to add a restaurant such as name, location, and day of visit.
![Add Restaurant](https://github.com/user-attachments/assets/7f794a54-da30-4c9b-904f-6216c697ac0c)

`**Editing and Deleting Restaurants is the same as in the Hotel Entry.**`

---

## 📅 View Itinerary

The itinerary feature groups all entries by day and displays them in order. For each day, the following are listed:
- 🏨 **Hotel** (if available)
- 🍽️ **Restaurants**
- 📍 **Stops**

### Example Output

```plaintext
--- Trip Itinerary (Grouped by Day) ---

📅 Monday
  🏨 Hotel: Hotel, 123 Main St. Muncie, Indiana (Check-in: 4pm, Check-out: 11am)
  🍽️ Restaurants:
    - Pizza King, Muncie
  📍 Stops:
    - Ball State University (Free Campus Tour)
```
---

### Export Itinerary

The itinerary can be exported as a plain-text `.txt` file for printing or sharing.

When prompted, enter a filename (e.g., `itinerary.txt`), and the file will be created in the current directory.

---

## Notes
_This version does not save your entries between runs._
_All data is stored in memory only and is lost when the app is closed._
