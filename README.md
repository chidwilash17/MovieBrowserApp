# 🎬 Movie Database Pro

![Banner](assets/readme_banner.png)

## 🌟 Overview
**Movie Database Pro** is a premium, feature-rich Flutter application designed for cinephiles. It offers a seamless experience for discovering movies, watching trailers, managing favorites, and even interacting with an AI-powered movie chatbot. Built with a stunning dark-themed UI, it combines the power of the OMDB API, YouTube, and Firebase to provide a professional-grade media companion.

---

## ✨ Key Features

- **🔍 Smart Search**: Instant movie discovery powered by the OMDB API with advanced language filtering.
- **📽️ Integrated Player**: Watch trailers, songs, and full movies directly within the app using the high-performance `youtube_player_flutter`.
- **🤖 AI Movie Chatbot**: A dedicated AI assistant to help you find movie recommendations and trivia.
- **🔐 Secure Authentication**: Firebase-powered user accounts with robust login and registration flows.
- **📂 Personal Library**: 
    - **Favorites**: Save your must-watch movies for quick access.
    - **Download Manager**: Native management for offline viewing simulation.
- **📊 Director Insights**: Deep-dive into director portfolios using local CSV data mapping.
- **🌎 Multilingual Support**: Filter content across 10+ languages including Telugu, Hindi, English, and more.
- **🌓 Premium Dark Mode**: A sleek, high-contrast UI following modern design principles.

---

## 🛠️ Tech Stack

- **Framework**: [Flutter](https://flutter.dev/) (Cross-platform)
- **Backend**: [Firebase](https://firebase.google.com/) (Auth, Firestore)
- **Data APIs**: 
    - [OMDB API](http://www.omdbapi.com/) (Movie Metadata)
    - [YouTube Data API v3](https://developers.google.com/youtube/v3) (Trailers & Sync)
- **AI Engine**: [Google Gemini](https://ai.google.dev/) (Chatbot Logic)
- **State Management**: StatefulWidgets & Streams
- **Local Data**: CSV-based mapping for directors and movies.

---

## 📸 Screenshots

| Home Screen | Movie Details | AI Chatbot |
| :---: | :---: | :---: |
| ![Home](https://via.placeholder.com/300x600/0D0D0D/E50914?text=Home+Screen) | ![Details](https://via.placeholder.com/300x600/0D0D0D/E50914?text=Movie+Details) | ![Chatbot](https://via.placeholder.com/300x600/0D0D0D/E50914?text=AI+Chatbot) |

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (Latest Stable)
- Android Studio / VS Code
- Firebase Project Setup

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/chidwilash17/flutter.git
   cd movie
   ```

2. **Setup Dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure API Keys**
   Update `lib/constants.dart` with your respective keys:
   ```dart
   static const String omdbApiKey = 'YOUR_OMDB_KEY';
   static const String youtubeApiKey = 'YOUR_YOUTUBE_KEY';
   static const String geminiApiKey = 'YOUR_GEMINI_KEY';
   ```

4. **Run the App**
   ```bash
   flutter run
   ```

---

## 📱 Platform Support
- ✅ **Android** (Min SDK 23)
- ✅ **Web** (Stable support)
- 🚧 **iOS** (Coming Soon)
- 🚧 **Windows/Desktop** (In Development)

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

---
**Crafted with ❤️ by [Chidwilash](https://github.com/chidwilash17)**
