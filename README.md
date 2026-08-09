Weather App ☁️

Just a simple Flutter app I built to check the weather without opening a browser tab. Type in a city, hit the button, and it tells you what's going on outside, temperature, humidity, wind, sunrise/sunset, with a little animated icon that changes depending on the weather (sun, rain, clouds, snow).

Nothing fancy, no forecasts or extra screens. Just a quick, clean way to check the weather.

What it does
Search any city and get live weather
Pulls real data from the OpenWeatherMap API
Shows temp, description, humidity, and wind speed
Sunrise/sunset times
Animated Lottie icons that match the weather
Background color shifts a bit depending on conditions (rainy = grey, clear = warm gradient, etc.)
Works on Android, iOS, Windows, and Web
Why I made this

Honestly, I just wanted something fast — most weather apps have too much going on. I wanted to open an app, type a city, and immediately see what I need without scrolling past ads or a 10-day forecast I didn't ask for.

Built with
Flutter / Dart
OpenWeatherMap API for the actual weather data
http for API calls
lottie + weather_animation for the little animations
intl to format sunrise/sunset times
Project structure
lib/
├── main.dart                    # entry point
├── models/
│   └── weather_model.dart       # weather data model
├── services/
│   └── weather_services.dart    # talks to the OpenWeatherMap API
├── screens/
│   └── home_screen.dart         # search bar + main UI
└── widgets/
    └── weather_card.dart        # the card that shows everything
Running it yourself

You'll need Flutter installed and an OpenWeatherMap API key (they're free, just sign up).

bash
git clone https://github.com/daniyalakhtar67/Weather-App.git
cd Weather-App
flutter pub get
flutter run

Then swap the API key in lib/services/weather_services.dart with your own. Ideally don't hardcode it like I did — pull it from an env variable or a config file so it's not sitting in your repo for anyone to grab.
