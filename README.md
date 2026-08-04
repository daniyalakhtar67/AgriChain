# AgriChain 

AgriChain is a cross-platform mobile application built with Flutter to simplify the connection between farmers, buyers, and shopkeepers. It aims to close the communication gap in the agricultural market by letting farmers sell their crops directly — making the process faster, more transparent, and more efficient.

## Features

- Multi-role support: **Farmer**, **Buyer**, **Shopkeeper**, and **Admin**
- Secure login and registration per role
- Add products to cart and place crop orders
- Cloud-based backend with **Supabase** (auth, database, storage)
- Cached network images for smooth product browsing
- SMS and URL-launching integrations
- Clean, responsive UI with Google Fonts
- Cross-platform: Android, iOS, macOS, Windows, Linux

## Why AgriChain?

Many farmers struggle to connect directly with buyers and often rely on middlemen, which reduces their profits. AgriChain gives farmers a simple platform to showcase their products, lets buyers place orders easily, and gives shopkeepers a way to interact with both, all in one app.

## Built With

- [Flutter](https://flutter.dev) / Dart
- [Supabase](https://supabase.com) — auth, database & storage
- [`google_fonts`](https://pub.dev/packages/google_fonts)
- [`cached_network_image`](https://pub.dev/packages/cached_network_image)
- [`flutter_sms`](https://pub.dev/packages/flutter_sms)
- [`url_launcher`](https://pub.dev/packages/url_launcher)

## Project Structure

```
lib/
├── main.dart               # App entry point & routes
├── reuseable/               # Shared login/register widgets
├── services/
│   └── user_session.dart    # Session/user state handling
├── utils/
│   └── payment_methods.dart
└── screens/
    ├── splash_screen.dart
    ├── welcome.dart
    ├── farmer/               # Farmer dashboard, login, listings
    ├── buyer/                # Buyer dashboard, registration, orders
    ├── shopkeeper/           # Shopkeeper dashboard
    └── admin/                # Admin screens
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed
- A [Supabase](https://supabase.com) project (URL + anon key)

### Installation

```bash
# Clone the repo
git clone https://github.com/daniyalakhtar67/AgriChain.git
cd AgriChain

# Install dependencies
flutter pub get

# Run the app
flutter run
```

### Supabase Configuration

The app initializes Supabase in `lib/main.dart`. For your own deployment, replace the `url` and `anonKey` with your own project's credentials, ideally loaded from environment variables or a config file instead of being hardcoded, so you don't commit them to source control.

## Roadmap Ideas

- Order tracking & notifications
- In-app chat between farmers and buyers
- Ratings & reviews for shopkeepers/buyers
- Multi-language support

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

## License

This project is open source and available for learning and personal use.

---

If you like this project, consider giving it a Star!


<img width="720" height="1472" alt="WhatsApp Image 2026-08-04 at 6 22 52 PM" src="https://github.com/user-attachments/assets/930e46ef-7f71-4c69-bfc8-d582742deff5" />

<img width="716" height="1496" alt="WhatsApp Image 2026-08-04 at 6 22 53 PM" src="https://github.com/user-attachments/assets/564bdf7c-4afb-4687-a695-16e2595470e4" />

<img width="720" height="1500" alt="WhatsApp Image 2026-08-04 at 6 22 54 PM" src="https://github.com/user-attachments/assets/940a125e-f5b7-438f-aa05-e5093187b380" />
