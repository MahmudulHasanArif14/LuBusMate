# LU Bus Mate - Flutter Real-Time Bus Tracking App

## Project Overview

LU Bus Mate is a Flutter-based mobile application designed to provide students and staff of Leading University with real-time tracking of university buses. The app allows users to monitor bus locations, check routes, schedules, and ensures efficient transportation management.

### Key Features

* **Real-Time Bus Tracking:** Live GPS tracking for all university buses.
* **Multi-Mode Functionality:**

    * **Student Mode:** Students can track buses, view routes, estimated arrival times, and receive notifications.
    * **Driver Mode:** Drivers can update their active routes, indicate bus location, and communicate with students if needed.
* **Interactive Maps:** Integration with Google Maps API for precise route mapping and location visualization.
* **Notifications:** Push notifications for delays, route changes, or bus arrivals.
* **User Authentication:** Secure login for students and drivers using Supabase Auth.
* **Offline Fallback:** Cached data display when network is unavailable.

## Tech Stack

* **Frontend:** Flutter (Dart) with Geolocator package for location tracking
* **Backend:** Supabase (for real-time location updates)
* **Database:** Supabase PostgreSQL
* **Push Notifications:** Firebase Cloud Messaging (FCM)
* **Maps & Location:** Google Maps API / Geolocator package

## Installation and Setup

1. **Clone the Repository:**

   ```bash
   git clone [https://github.com/yourusername/lu_bus_mate.git](https://github.com/MahmudulHasanArif14/LuBusMate)
   cd lu_bus_mate
   ```

2. **Install Flutter Dependencies:**

   ```bash
   flutter pub get
   ```

3. **Run the App:**

   ```bash
   flutter run
   ```

4. **Android Setup:**

    * Configure `android/app/src/main/AndroidManifest.xml` for location permissions:

      ```xml
      <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
      <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
      ```

5. **iOS Setup:**

    * Add location permissions in `Info.plist`:

      ```xml
      <key>NSLocationWhenInUseUsageDescription</key>
      <string>App needs location access to show bus locations</string>
      ```

## Project Structure

```
lu_bus_mate/
├── android/                  # Android native files
├── ios/                      # iOS native files
├── lib/
│   ├── main.dart             # Entry point
│   ├── screens/              # All Flutter screens
│   ├── widgets/              # Reusable widgets
│   ├── models/               # Data models
│   ├── services/             # API and location services
│   ├── providers/            # State management using Provider
├── assets/                   # Images, icons, and splash assets
├── pubspec.yaml              # Flutter dependencies and project metadata
└── README.md
```

## Technical Details

### Location Tracking

* Buses send their GPS coordinates to the backend (Supabase) every few seconds.
* The app fetches the current location of buses and updates the map in real time using **Geolocator**.

### State Management

* Using **Provider** to manage app state:

    * User authentication state (via Supabase Auth)
    * Bus location updates
    * Notifications

### Notifications

* **Firebase Cloud Messaging (FCM)** for push notifications.
* **Flutter Local Notifications** for in-app alerts.

### Maps & Routes

* **Google Maps Flutter plugin** renders interactive maps.
* Polyline API shows the bus route.
* Users can tap on a bus icon to see its details (route, ETA).

### Authentication

* Students and drivers have separate login flows.
* Using **Supabase Auth** for authentication.
* Passwords are securely stored and verified via Supabase.

## How It Works

1. **Login:** User logs in as a student or driver.
2. **Driver Updates:** Driver app sends GPS location to Supabase periodically.
3. **Student Tracking:** Student app fetches bus locations from Supabase and updates the map.
4. **Notifications:** Backend triggers notifications for delays or arrivals.
5. **Offline Handling:** Cached last known locations displayed if network is unavailable.

## 📱 Screenshots

| Home Screen                  | Map & Tracking Screen         | Driver Mode                       |
| ---------------------------- | ----------------------------- | --------------------------------- |
| ![Home](assets/homepage.jpg) | ![Map](assets/map_screen.jpg) | ![Driver](assets/driver_mode.jpg) |

| Notifications Screen                       | Profile Screen                 | Routes Overview              |
| ------------------------------------------ | ------------------------------ | ---------------------------- |
| ![Notifications](assets/notifications.jpg) | ![Profile](assets/profile.jpg) | ![Routes](assets/routes.jpg) |

## Future Enhancements

* Real-time chat between students and drivers.
* Route optimization and ETA prediction.
* Multi-campus support.
* Admin dashboard for bus management.

## License


