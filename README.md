# 🎭 CharacterBook

<p align="center">
  <img src="assets/iconapp.png" alt="CharacterBook icon" width="160">
</p>

<h1 align="center">CharacterBook</h1>

<p align="center">
  <strong>A cross-platform character management application for tabletop RPGs.</strong>
</p>

<p align="center">
  Create, customise, organise, and share your characters — all in one place.
</p>

CharacterBook is an application designed for tabletop RPG players and worldbuilders. It allows you to create detailed character profiles using flexible templates, organise characters into collections, manage races and notes, and export your creations into PDF and DOCX documents.

<p align="center">
&#x20; <a href="[https://play.google.com/store/apps/details?id=ru.maxgog.listcharacters](https://play.google.com/store/apps/details?id=ru.maxgog.listcharacters)">
&#x20;   <img src="[https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge\&logo=google-play\&logoColor=white)" alt="Google Play">
&#x20; </a>
&#x20; <a href="[https://www.rustore.ru/catalog/app/ru.maxgog.listcharacters](https://www.rustore.ru/catalog/app/ru.maxgog.listcharacters)">
&#x20;   <img src="[https://img.shields.io/badge/RuStore-0078D6?style=for-the-badge&logo=android&logoColor=white](https://img.shields.io/badge/RuStore-0078D6?style=for-the-badge\&logo=android\&logoColor=white)" alt="RuStore">
&#x20; </a>
&#x20; <a href="[https://apps.microsoft.com/detail/9NKV4DBQJW0S](https://apps.microsoft.com/detail/9NKV4DBQJW0S)">
&#x20;   <img src="[https://img.shields.io/badge/Microsoft_Store-0078D6?style=for-the-badge&logo=microsoft&logoColor=white](https://img.shields.io/badge/Microsoft_Store-0078D6?style=for-the-badge\&logo=microsoft\&logoColor=white)" alt="Microsoft Store">
&#x20; </a>
&#x20; <a href="[https://github.com/MaxGog/characterbook/releases](https://github.com/MaxGog/characterbook/releases)">
&#x20;   <img src="[https://img.shields.io/badge/GitHub_Releases-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub_Releases-181717?style=for-the-badge\&logo=github\&logoColor=white)" alt="GitHub Releases">
&#x20; </a>
</p>

<p align="center">
&#x20; <img src="[https://img.shields.io/badge/Flutter-3.50.0-02569B?style=flat&logo=flutter&logoColor=white](https://img.shields.io/badge/Flutter-3.50.0-02569B?style=flat\&logo=flutter\&logoColor=white)" alt="Flutter">
&#x20; <img src="[https://img.shields.io/badge/Dart-3.12+-0175C2?style=flat&logo=dart&logoColor=white](https://img.shields.io/badge/Dart-3.12+-0175C2?style=flat\&logo=dart\&logoColor=white)" alt="Dart">
&#x20; <img src="[https://img.shields.io/badge/Platforms-Android%20%7C%20Windows%20%7C%20macOS-success?style=flat](https://img.shields.io/badge/Platforms-Android%20%7C%20Windows%20%7C%20macOS-success?style=flat)" alt="Platforms">
&#x20; <img src="[https://img.shields.io/badge/License-GPL--3.0-blue?style=flat](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat)" alt="License">
</p>

---

## ✨ Features

### 🎲 Character Creation

- Create characters using built-in templates, including D&D 5e and universal templates.
- Design custom templates using the built-in template constructor.
- Customise character attributes and profile information.

### 🗂️ Organisation & Management

- Organise characters, races, and notes using folders and tags.
- Quickly find content using search.
- Keep your worldbuilding materials organised in one place.

### 📄 Export & Sharing

- Export characters and races to PDF.
- Generate editable DOCX documents.
- Share characters, races, notes, and templates as files.
- Copy content directly from the application.

### 💾 Backup & Synchronisation

- Export and restore application data.
- Store backups locally or in Google Drive.
- Configure automatic cloud backups.

### 📱 Cross-platform

- Android
- Windows
- macOS (Beta)
- iOS and Web (in development)

### 💯 Free & Ad-free

All features are available free of charge, without advertisements or hidden limitations.

---

## 📥 Download

Choose your preferred platform:

| Platform | Distribution                                                                                                                                                   | Availability   |
| :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------- |
| Android  | [Google Play](https://play.google.com/store/apps/details?id=ru.maxgog.listcharacters) · [RuStore](https://www.rustore.ru/catalog/app/ru.maxgog.listcharacters) | Available      |
| Windows  | [Microsoft Store](https://apps.microsoft.com/detail/9NKV4DBQJW0S) · [GitHub Releases](https://github.com/MaxGog/characterbook/releases)                        | Available      |
| macOS    | [GitHub Releases](https://github.com/MaxGog/characterbook/releases)                                                                                            | Beta           |
| iOS      | —                                                                                                                                                              | In development |
| Web      | —                                                                                                                                                              | In development |

---

## 🛠️ Getting Started

### Prerequisites

Before building CharacterBook, make sure you have:

- [Flutter](https://flutter.dev/) 3.50.0
- [Dart](https://dart.dev/) SDK (included with Flutter)
- [FVM](https://fvm.app/) — Flutter Version Management
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/MaxGog/characterbook.git
cd characterbook
```

**2. Install the required Flutter version**

```bash
fvm install
```

**3. Install dependencies**

```bash
fvm flutter pub get
```

**4. Run the application**

```bash
fvm flutter run
```

For platform-specific setup instructions, see the [Installation Guide](docs/INSTALLATION.md).

---

## 🧱 Tech Stack

| Category             | Technology                       |
| :------------------- | :------------------------------- |
| Framework            | [Flutter](https://flutter.dev/)  |
| Programming Language | [Dart](https://dart.dev/)        |
| Local Database       | [Hive](https://docs.hivedb.dev/) |
| State Management     | Provider, flutter_bloc           |
| Navigation           | go_router                        |
| PDF Generation       | pdf, printing                    |
| DOCX Generation      | docs_gee                         |
| Cloud Integration    | Google Drive API                 |
| Version Management   | FVM                              |

Flutter version is pinned in `.fvmrc`.

For more information about the project structure, dependencies, and architectural decisions, see [ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## 📚 Documentation

Additional documentation is available in the `docs/` directory.

| Document                                   | Description                                      |
| :----------------------------------------- | :----------------------------------------------- |
| [Installation Guide](docs/INSTALLATION.md) | Detailed setup and installation instructions     |
| [Architecture](docs/ARCHITECTURE.md)       | Application architecture and technical overview  |
| [Contributing](docs/CONTRIBUTING.md)       | Contribution guidelines and development workflow |

---

## 👥 Contributing

Contributions are welcome!

Whether you want to report a bug, suggest a feature, improve documentation, or contribute code, your help is appreciated.

Before submitting a contribution, please read our [Contributing Guidelines](docs/CONTRIBUTING.md).

You can also use [GitHub Issues](https://github.com/MaxGog/characterbook/issues) to report bugs or suggest improvements.

---

## ⚖️ License

CharacterBook is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

You are free to use, study, modify, and distribute the software under the terms of this license.

See the [LICENSE](LICENSE) file for the full license text.

---

## 💖 Support the Project

If you find CharacterBook useful and would like to support its continued development, consider supporting the developer.

<p align="center">   <a href="[https://boosty.to/maxupshur/donate](https://boosty.to/maxupshur/donate)">     <img src="[https://img.shields.io/badge/Support_on_Boosty-FF6B6B?style=for-the-badge&logo=heart&logoColor=white](https://img.shields.io/badge/Support_on_Boosty-FF6B6B?style=for-the-badge\&logo=heart\&logoColor=white)" alt="Support on Boosty">   </a> </p>

Every contribution helps improve the project and bring new features to life.

---

## 📬 Contact

**Developer:** Max Upshur (Maxim Goglov)

- **GitHub:** [@MaxGog](https://github.com/MaxGog)
- **Email:** [max.gog2005@outlook.com](mailto\:max.gog2005@outlook.com)
- **Support:** [Boosty](https://boosty.to/maxupshur)

---

<p align="center">
&#x20; Made with ❤️ and Flutter by <a href="[https://github.com/MaxGog](https://github.com/MaxGog)">Max Upshur</a>
</p>
