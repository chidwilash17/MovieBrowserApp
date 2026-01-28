<div align="center">

  <img src="assets/readme_banner.png" alt="Movie Database Pro Banner" width="100%" style="border-radius: 10px;" />

  <br />
  <br />

  <h1>🎬 Movie Database Pro</h1>
  <p>
    <b>The Ultimate Cinematic Experience | AI-Powered | Cross-Platform</b>
  </p>

  <p>
    <a href="https://flutter.dev">
      <img src="https://img.shields.io/badge/Flutter-3.7+-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
    </a>
    <a href="https://firebase.google.com">
      <img src="https://img.shields.io/badge/Firebase-Verified-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
    </a>
    <a href="https://dart.dev">
      <img src="https://img.shields.io/badge/Dart-3.0+-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
    </a>
    <a href="https://ai.google.dev/">
      <img src="https://img.shields.io/badge/AI-Gemini_Pro-8E44AD?style=for-the-badge&logo=google-bard&logoColor=white" alt="Gemini AI" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Android_%7C_Web-success?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License" />
    <img src="https://img.shields.io/badge/PRs-Welcome-orange?style=flat-square" alt="PRs Welcome" />
  </p>
</div>

<br />

---

## 🚀 Vision
**Movie Database Pro** isn't just another movie app—it's a **cinephile's digital sanctuary**. By harmonizing the raw power of the **OMDB API**, the vast visual library of **YouTube**, and the intelligence of **Google Gemini AI**, we've crafted an experience that feels alive. Whether you're hunting for a 90s classic, analyzing a director's filmography, or debating plot holes with our AI, this app is your premium companion.

---

## ✨ Features at a Glance

<table>
  <tr>
    <td width="50%">
      <h3>🌍 Global Discovery</h3>
      <p>Instantly search millions of movies using the OMDB API. Filter by <b>10+ languages</b> (Telugu, Hindi, English, Korean, etc.) to find exactly what fits your mood.</p>
    </td>
    <td width="50%">
      <h3>🤖 AI-Powered Chatbot</h3>
      <p>Meet your new movie buff friend. Powered by <b>Google Gemini</b>, this chatbot offers personalized recommendations, trivia, and deep plot analysis.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📽️ Immersive Playback</h3>
      <p>Seamlessly watch <b>Trailers, Full Movies, and Songs</b> directly within the app. Built with the high-performance <code>youtube_player_flutter</code> for a native, lag-free experience.</p>
    </td>
    <td width="50%">
      <h3>🔐 Robust Account System</h3>
      <p>Secure authentication via <b>Firebase Auth</b>. Create a profile, sync your preferences, and keep your data safe in the cloud.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>💾 Personal Library</h3>
      <p><b>Favorites:</b> Curate your watchlist.<br><b>Downloads:</b> Simulate offline viewing with a built-in download manager.</p>
    </td>
    <td width="50%">
      <h3>🎬 Director's Cut</h3>
      <p>Exclusive <b>Director Insights</b> feature mapping thousands of movies to their creators using advanced local CSV data processing.</p>
    </td>
  </tr>
</table>

---

## 🎨 UI & UX Gallery

<div align="center">
  <table>
    <tr>
      <td align="center"><b>🏠 Home & Trending</b></td>
      <td align="center"><b>📄 Movie Details</b></td>
      <td align="center"><b>💬 AI Assistant</b></td>
    </tr>
    <tr>
      <td><img src="https://via.placeholder.com/280x600/0D0D0D/E50914?text=Home+UI" alt="Home Screen" width="280"/></td>
      <td><img src="https://via.placeholder.com/280x600/0D0D0D/00D9FF?text=Deep+Details" alt="Details Screen" width="280"/></td>
      <td><img src="https://via.placeholder.com/280x600/0D0D0D/4CAF50?text=AI+Chat" alt="Chat Interface" width="280"/></td>
    </tr>
  </table>
</div>

---

## 📂 Architecture & Structure

We follow a clean, scalable architecture to ensure maintainability and performance.

```mermaid
graph TD;
    A[Main Entry] --> B[Auth Wrapper];
    B -->|Unauthenticated| C[Login/Register];
    B -->|Authenticated| D[Home Dashboard];
    D --> E[Movie List];
    D --> F[Director Search];
    D --> G[AI Chatbot];
    E --> H[Movie Details];
    H --> I[Video Player];
```

### 📁 Directory Breakdown
```bash
lib/
├── 🔐 auth_service.dart       # Firebase Authentication Handler
├── 🧱 widgets/                # Reusable UI Components
│   ├── common_widgets.dart    # Custom Buttons, Fields
│   └── language_filter.dart   # Horizontal Language Selector
├── 📄 screens/
│   ├── login_screen.dart      # User Onboarding
│   ├── movie_chatbot.dart     # AI Interface
│   └── favorites_screen.dart  # User Collections
├── ⚙️ services/               # API & Data Logic
└── 🎬 main.dart               # App Enty Point & Routing
```

---

## 🛠️ Installation & Setup

Before you begin, ensure you have **Flutter SDK** and **Android Studio** installed.

1.  **Clone the Repository**
    ```colab
    git clone https://github.com/chidwilash17/flutter.git
    cd movie
    ```

2.  **Install Dependencies**
    ```colab
    flutter pub get
    ```

3.  **Environment Setup**
    Create a `lib/constants.dart` file (if not present) and add your API keys:
    ```dart
    class AppConstants {
      static const String omdbApiKey = "YOUR_OMDB_KEY";
      static const String youtubeApiKey = "YOUR_YOUTUBE_KEY";
      static const String geminiApiKey = "YOUR_GEMINI_KEY";
    }
    ```

4.  **Run the Application**
    ```colab
    flutter run
    ```

---

## 🛣️ Roadmap

- [x] **v1.0**: Core Search, Playback, and Auth
- [x] **v1.1**: AI Chatbot Integration
- [x] **v1.2**: Migration to `youtube_player_flutter`
- [ ] **v2.0**: Offline Caching Implementation
- [ ] **v2.1**: Social Features (Share Watchlist)
- [ ] **v3.0**: Desktop & MacOS Generic Support

---

## 🤝 Contributing

We welcome contributions from the community!
1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

<div align="center">
  <p>
    Built with ❤️, ☕, and 🎬 by <b>Chidwilash</b>
  </p>
  <p>
    <a href="https://github.com/chidwilash17">GitHub Profile</a> • 
    <a href="mailto:contact@example.com">Contact</a>
  </p>
  <img src="https://img.shields.io/github/stars/chidwilash17/flutter?style=social" alt="GitHub stars" />
</div>
