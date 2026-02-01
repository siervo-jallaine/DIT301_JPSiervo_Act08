# Simple Location Tracker App

## About the Project
I built this **Simple Location Tracker** to explore how Android apps interact with device sensors. It’s a straightforward application that taps into your phone's GPS to show your live location on a Google Map. As you move around, the app updates in real-time, moving the marker to follow your path.

## Permissions
Since this app deals with real-world location data, it needs a few permissions to work its magic:
* **`ACCESS_FINE_LOCATION`**: This lets the app use GPS satellites to get a precise fix on where you are.
* **`ACCESS_COARSE_LOCATION`**: This acts as a backup, getting an approximate location from Wi-Fi and cell towers.

## Under the Hood: How it Works
To get the location data efficiently without draining the battery too fast, I used Google's **Fused Location Provider API**. Here is the flow:
1.  **Asking Nicely**: When you first open the app, it checks if you've granted the necessary permissions. If not, it prompts you to allow them.
2.  **Getting the Data**: Once permission is granted, the app fires up the `FusedLocationProviderClient` with high-accuracy settings.
3.  **Live Updates**: It sets up a listener (callback) that triggers every time the device detects movement.
4.  **Updating the UI**: The latitude and longitude from those updates are sent to the map screen, which instantly moves the camera and marker to your new spot.

## Screenshots
Here is what the app looks like in action:

| Permission Request | Map Location | Location Update |
|:---:|:---:|:---:|
| ![Permission Request](screenshots/permission_request.png) | ![Map Location](screenshots/map_location.png) | ![Location Update](screenshots/location_update.png) |

## Built With
* **Kotlin**: The main programming language.
* **Jetpack Compose**: For building the UI.
* **Google Maps SDK**: To render the map interface.
* **Play Services Location**: To handle the GPS logic.

## Getting Started
Want to run this on your own machine?
1.  Clone this repo.
2.  Open it up in **Android Studio**.
3.  **Important**: You'll need a Google Maps API Key. Create a `local.properties` file in the root folder and add:
    `MAPS_API_KEY=YOUR_ACTUAL_KEY`
4.  Sync the project and hit run!
