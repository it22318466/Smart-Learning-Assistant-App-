# Smart Learning Assistant App

Smart Learning Assistant is an AI-powered mobile learning platform built with Flutter and powered by Google Gemini AI. This application provides a comprehensive learning experience with courses, interactive quizzes, personalized notes, real-time progress tracking, and an intelligent AI chatbot assistant.

## Features

- ✨ **AI-Powered Chatbot** - Google Gemini AI integration for intelligent learning assistance
- 📚 **Course Management** - Comprehensive course catalog with structured learning paths
- 🎯 **Interactive Quizzes** - Test knowledge with dynamic quiz modules
- 📝 **Personal Notes** - Create, organize, and manage study notes
- 📊 **Progress Tracking** - Real-time analytics and progress monitoring
- 🔔 **Push Notifications** - Stay updated with learning reminders
- 🔐 **Secure Authentication** - Firebase authentication with Google Sign-In
- ☁️ **Cloud Sync** - Firestore database for seamless data synchronization
- 📱 **Cross-Platform** - Available on iOS, Android, Web, Linux, macOS, and Windows

## Tech Stack

**Framework & Language:**
- Dart
- Flutter

**Backend & Database:**
- Firebase Core
- Firebase Authentication
- Cloud Firestore
- Firebase Messaging

**AI & API:**
- Google Generative AI (Gemini API)
- Dio (HTTP client)

**State Management:**
- Provider

**UI Components:**
- Material Design
- Google Fonts
- Flutter SVG
- Cached Network Image
- FL Chart (for analytics visualization)
- Cupertino Icons

**Additional Libraries:**
- Google Sign-In
- Shared Preferences (local storage)
- Flutter Local Notifications
- Connectivity Plus
- UUID (unique identifiers)
- Intl (internationalization)

## Project Structure

```
├── lib/                      # Main application code
├── android/                  # Android-specific files
├── ios/                      # iOS-specific files
├── web/                      # Web platform files
├── linux/                    # Linux platform files
├── macos/                    # macOS platform files
├── windows/                  # Windows platform files
├── test/                     # Test files
├── pubspec.yaml             # Dependencies configuration
├── pubspec.lock             # Locked dependency versions
├── firestore.indexes.json   # Firestore database indexes
├── analysis_options.yaml    # Dart linting rules
└── README.md                # Project documentation
```

## Prerequisites

- Flutter SDK ^3.9.2
- Dart SDK (included with Flutter)
- Android Studio or Xcode (for mobile development)
- Firebase project setup
- Google Generative AI API key

## Installation & Setup

**Clone the repository:**
```bash
git clone https://github.com/it22318466/Smart-Learning-Assistant-App-.git
cd Smart-Learning-Assistant-App-
```

**Install dependencies:**
```bash
flutter pub get
```

**Setup Firebase:**
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
2. Download the configuration files (google-services.json for Android, GoogleService-Info.plist for iOS)
3. Place them in the respective platform directories

**Setup Google Gemini API:**
1. Obtain an API key from [Google AI Studio](https://aistudio.google.com)
2. Add the API key to your environment configuration

**Run the app:**
```bash
flutter run
```

## Project Details

- **Language:** Dart
- **Platform:** Flutter (Multi-platform)
- **Repository:** [GitHub](https://github.com/it22318466/Smart-Learning-Assistant-App-)
- **Created:** December 21, 2025
- **Last Updated:** December 26, 2025
- **Version:** 1.0.0

## License

[Add appropriate license information]

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Contact & Support

For questions and support, please open an issue in the [GitHub repository](https://github.com/it22318466/Smart-Learning-Assistant-App-/issues) or contact the project maintainer.