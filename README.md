# flutter_application_api

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

# ☁️ Flutter Multi-Page Weather Application

This project is a comprehensive multi-page mobile application built with **Flutter** for retrieving and displaying real-time current weather data using the **OpenWeatherMap Current Weather API**.

The application demonstrates proficiency in REST API integration, state management (Provider), local storage, and responsive UI design.

---

## 1. ✨ Key Features

The application meets the following functional and design requirements:

* **Multi-Page Architecture:** Includes dedicated screens for Home/Search, Weather Details, Favorites, and Settings.
* **Real-time Search:** Users can search for current weather by city name.
* **Detailed View:** Displays comprehensive data including:
    * Temperature and "Feels Like" temperature.
    * Weather description and official OpenWeatherMap icon.
    * Humidity, Wind Speed, Sunrise, and Sunset times (using timezone offset).
* **Unit Configuration:** Allows switching the temperature display between **Metric (°C)** and **Imperial (°F)** on the Settings screen.
* **Favorites Management:** Users can save and view a list of their favorite cities using local storage (`shared_preferences`).
* **Error Handling:** Implements proper loading indicators and handles network/API errors (e.g., invalid city, 404/401 errors).
* **Modern UI:** Features a clean, minimalist design with dynamic backgrounds and a responsive layout.

---

## 2. 🚀 Getting Started

Follow these steps to set up and run the project locally.

### 2.1 Prerequisites

Ensure you have the following installed on your machine:

* **Flutter SDK**
* **Dart SDK**
* **Android Studio** / **VS Code** with Flutter and Dart extensions.

### 2.2 🔑 API Key Setup (Crucial Step)

The application requires an **API Key** from OpenWeatherMap to fetch data. **The API key must NOT be hardcoded or pushed to GitHub.**

1.  **Get Key:** Create an account and obtain your API key from the [OpenWeatherMap website](https://openweathermap.org/api).
2.  **Create Config File:** In your project root, create a file named `api_config.dart` inside the **`lib/config/`** folder.
3.  **Insert Key:** Add the following Dart code, replacing the placeholder with your actual key:

```dart
// lib/config/api_config.dart
class ApiConfig {
  static const String apiKey = 'YOUR_OPENWEATHERMAP_API_KEY'; 
}
