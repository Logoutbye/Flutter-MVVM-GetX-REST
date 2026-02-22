# Flutter MVVM + GetX Demo Project

**Implements MVVM architecture using GetX for state management with REST API integration.**  
This is a demo project showcasing best practices for structuring Flutter apps following feature-based MVVM principles.

---

## Features

- **MVVM Architecture** using GetX controllers for reactive state management
- **REST API Integration** with network services and repository pattern
- **Feature-based Folder Structure** for scalable and maintainable code
- **Reusable Widgets & Components** for consistent UI
- **Localization Support** using GetX
- **Exception Handling** for network and API responses
- **Separation of Concerns**: Views, ViewModels, Models, Data, Repository, Resources

---

## Tech Stack

- **Frontend:** Flutter (MVVM + GetX)
- **State Management:** GetX
- **Networking:** HTTP, REST API services
- **Architecture:** Feature-based MVVM
- **Storage:** Local storage using services
- **Routing:** Named routes via GetX
- **Languages:** Dart
- **Testing:** Optional (can integrate unit & widget tests)

---

## Folder Structure
```
lib/
├── data/                       # Network and API handling
│   ├── network/
│   ├── response/
│   └── app_exceptions.dart
├── repository/                 # Feature-specific repositories
│   ├── login_repository/
│   └── home_repository/
├── models/                     # Feature models
│   ├── login/
│   └── home/
├── view_models/                # GetX controllers / view models
│   ├── controller/
│   │   ├── login/
│   │   ├── home/
│   │   └── user_preference/
│   └── services/               # Global services like Splash
├── views/                      # UI per feature
│   ├── login/
│   ├── home/
│   └── splash_screen.dart
├── res/                        # Assets, Fonts, Colors, Routes, Localization
│   ├── colors/
│   ├── fonts/
│   ├── assets/
│   ├── routes/
│   └── getx_localization/
├── utils/                      # Helper functions
└── main.dart                   # App entry point
```

---

## Getting Started

1. Clone the repository:
```bash
   git clone <repo-url>
```

2. Install dependencies:
```bash
   flutter pub get
```

3. Run the app:
```bash
   flutter run
```

4. Structure allows easy extension for new features or modules.

---

## Notes

- This is a demo project to showcase MVVM + GetX architecture, not a full production app.
- Code is organized to follow feature-based MVVM principles for scalability.
- Can be extended with tests, CI/CD integration, and production-ready features.

---

## Improvements for Production

- Add unit and widget tests
- Add environment separation (`main_dev.dart`, `main_prod.dart`)
- Implement secure storage and authentication tokens
- Add CI/CD and GitHub Actions for automated builds

---

## Contact / Showcase

This project demonstrates Flutter MVVM + GetX architecture for professional portfolio purposes.