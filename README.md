# Moodinger

An Instagram-style mobile UI concept built with Flutter. Moodinger recreates the look and flow of a photo-sharing app as a **static UI showcase**: sample images, sample captions and custom styling, with no backend.

> The Flutter package inside is named `instagram`. The app title shown in the README and assets is Moodinger.

## Screenshots

<p>
  <img src="https://melika2082.github.io/images/moodinger/explore-0.jpg" width="200" alt="Moodinger explore screenshot 1" />
  <img src="https://melika2082.github.io/images/moodinger/explore-1.jpg" width="200" alt="Moodinger explore screenshot 2" />
  <img src="https://melika2082.github.io/images/moodinger/explore-2.jpg" width="200" alt="Moodinger explore screenshot 3" />
  <img src="https://melika2082.github.io/images/moodinger/explore-3.jpg" width="200" alt="Moodinger explore screenshot 4" />
  <img src="https://melika2082.github.io/images/moodinger/explore-4.jpg" width="200" alt="Moodinger explore screenshot 5" />
  <img src="https://melika2082.github.io/images/moodinger/explore-5.jpg" width="200" alt="Moodinger explore screenshot 6" />
</p>

## Screens

| Screen | What it shows |
|---|---|
| Main shell | White rounded bottom navigation bar switching between Home, Search, Add content, Activity and Profile through an `IndexedStack` |
| Home feed | Stories row with dotted borders and circular avatars, followed by a posts list with images, captions and like counts |
| Search | A search field with a scan icon and a staggered grid of sample images (`item0.png` to `item9.png`); no live filtering |
| Add content | Static creation screen with gallery thumbnails and sharing options |
| Activity | Notification list with sample follow and like entries; action buttons are unwired |
| Profile | Dark profile header (`#1C1F2E`), follower stats, tab bar and a staggered posts grid |
| Share bottom sheet | Bottom sheet with sample accounts, opened from the share icon on feed posts |
| Splash and Login | A static splash screen and a gradient login form; neither is part of the default navigation flow |
| Switch account | Account list with sample profiles and a Confirm button that has no action yet |

## Status and Notes

- **Static showcase only:** there is no API, authentication, database or saved state. Images, names, captions and counts are hardcoded sample content from the repository assets.
- The app starts directly at `MainScreen`; `SplashScreen` and `LoginScreen` exist as UI files but are not routed to.
- Most buttons have empty handlers. The main interactions that work are the bottom navigation tabs and opening the share bottom sheet from a post's share icon.
- Text uses the Gilroy and Shabnam fonts bundled under `assets/fonts/`, with a pink accent color (`#F35383`).

## Technologies

- Flutter and Dart
- `flutter_staggered_grid_view` for the masonry grids
- `dotted_border` for the story ring borders
- `cupertino_icons`

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone the repository and run:

```bash
git clone https://github.com/Melika2082/MoodingerApp.git
cd MoodingerApp
flutter pub get
flutter run
```

## Project Structure

```text
lib/
├── main.dart                  # MaterialApp, pink theme, home: MainScreen
├── model/
│   └── enums/
│       └── activity_type_enums.dart
└── screens/
    ├── main_screen.dart       # Bottom navigation + IndexedStack
    ├── home_screen.dart       # Stories row and posts feed
    ├── search_screen.dart     # Search box and staggered image grid
    ├── add_content_screen.dart
    ├── activity_screen.dart
    ├── user_profile_screen.dart
    ├── shareIconButtonWidget.dart  # Share icon that opens the bottom sheet
    ├── share_buttonsheet.dart
    ├── switch_account_screen.dart
    ├── login_screen.dart      # Static, not routed
    └── splash_screen.dart     # Static, not routed
assets/
└── fonts/                     # Gilroy and Shabnam families
images/                        # Sample avatars, posts, icons and logos
```
