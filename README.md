# Student Management System - Mobile Application (Frontend)

A modern, feature-rich Flutter mobile application for managing student information, academic requests, news, and administrative tasks in educational institutions. This app connects to the Student Management System Backend API and provides an intuitive interface for students and staff.

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [API Integration](#api-integration)
- [State Management](#state-management)
- [Build & Deployment](#build--deployment)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### 🔐 Authentication & Authorization
- **Secure Login**: JWT-based authentication with token management
- **Role-based Access**: Different interfaces for students and administrators
- **Auto-login**: Persistent sessions using SharedPreferences
- **Token Expiration Handling**: Automatic logout on token expiry

### 👨‍🎓 Student Features
- **Profile Management**: View and update personal information
- **Request Submission**: Submit various types of academic requests
- **Request Tracking**: Monitor request status in real-time
- **Request History**: View all previous requests and their outcomes
- **Chat Support**: Communicate with staff regarding requests
- **Notifications**: Receive push notifications for request updates
- **News Feed**: Stay updated with university news and announcements
- **Class Schedule**: View class information and schedules

### 👨‍💼 Admin/Staff Features
- **Student Management**: CRUD operations for student records
- **Staff Management**: Manage staff members and their roles
- **Request Processing**: Review and process student requests
- **Request Assignment**: Assign requests to appropriate staff
- **Bulk Operations**: Handle multiple requests efficiently
- **Class Management**: Create and manage classes
- **News Publishing**: Create and publish news articles
- **Statistical Dashboard**: View analytics and reports
- **Notification Management**: Send notifications to students

### 📱 Communication
- **In-app Messaging**: Chat system for request discussions
- **Group Conversations**: Multiple participants for complex requests
- **Real-time Updates**: Instant notifications for messages
- **Message History**: Complete conversation threads

### 🎨 User Experience
- **Beautiful UI**: Modern, intuitive interface with smooth animations
- **Rive Animations**: Engaging micro-interactions
- **Dark Mode Support**: Comfortable viewing in any lighting
- **Responsive Design**: Optimized for various screen sizes
- **Offline Mode**: Basic functionality without internet
- **Search Functionality**: Quick search across all features
- **Pull to Refresh**: Easy data synchronization

## 📸 Screenshots

_Add screenshots of your application here to showcase the UI and features._

## 🛠️ Technologies

### Framework & Language
- **Flutter**: 3.5.0+
- **Dart**: SDK >=3.5.0 <4.0.0

### Key Packages

#### UI & Animations
- `flutter_svg: ^2.0.12` - SVG rendering
- `rive: ^0.13.12` - Advanced animations
- `cupertino_icons: ^1.0.8` - iOS-style icons

#### Networking & API
- `http: ^1.2.1` - HTTP requests
- `dio: ^5.4.2` - Advanced HTTP client
- `retrofit: ^4.2.0` - Type-safe REST client
- `connectivity_plus: ^5.0.2` - Network connectivity monitoring

#### State Management
- `provider: ^6.1.2` - State management solution
- `flutter_bloc: ^8.1.4` - BLoC pattern implementation

#### Data Persistence
- `shared_preferences: ^2.2.3` - Local key-value storage
- `json_annotation: ^4.8.1` - JSON serialization

#### Authentication & Security
- `jwt_decoder: ^2.0.1` - JWT token decoding

#### Utilities
- `intl: ^0.19.0` - Internationalization and date formatting
- `flutter_dotenv: ^5.1.0` - Environment variable management

#### Development Tools
- `build_runner: ^2.4.8` - Code generation
- `retrofit_generator: ^8.1.0` - Retrofit code generation
- `flutter_lints: ^4.0.0` - Linting rules

## 📦 Prerequisites

Before running this application, ensure you have:

- **Flutter SDK**: 3.5.0 or higher ([Installation Guide](https://flutter.dev/docs/get-started/install))
- **Dart SDK**: 3.5.0 or higher (included with Flutter)
- **Android Studio** or **Xcode** (for mobile development)
- **VS Code** or **Android Studio** (recommended IDEs)
- **Git**: For version control
- **Backend API**: The Student Management System Backend API must be running

### Platform-specific Requirements

#### Android
- Android SDK (API level 21 or higher)
- Android Studio with Android SDK tools

#### iOS
- macOS with Xcode 12.0 or higher
- CocoaPods installed
- iOS 12.0 or higher

#### Web
- Chrome browser for testing
- Web support enabled in Flutter

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Nhom10_QLYCSV_NopBai-main
```

### 2. Install Flutter Dependencies

```bash
flutter pub get
```

### 3. Generate Code (for Retrofit and JSON serialization)

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### 4. Configure API Endpoint

Edit `lib/constants.dart` and update the API base URL:

```dart
class AppConstants {
  static const String apiBaseUrl = 'http://your-api-url:port/api/';
}
```

Or update in `lib/services/api_login.dart`:

```dart
final String baseUrl = 'https://your-api-url.com/api/Auth';
```

**Note**: For Android Emulator, use `http://10.0.2.2:port` to access localhost.

### 5. Run the Application

```bash
# Run on connected device
flutter run

# Run on specific device
flutter devices  # List available devices
flutter run -d <device-id>

# Run in release mode
flutter run --release
```

## ⚙️ Configuration

### API Configuration

Update API endpoints in the respective service files:

- `lib/services/api_login.dart` - Authentication endpoints
- `lib/services/api_sinhvien.dart` - Student endpoints
- `lib/services/api_yeucau.dart` - Request endpoints
- `lib/services/api_news_service.dart` - News endpoints
- etc.

### Environment Variables

Create a `.env` file in the root directory:

```env
API_BASE_URL=https://your-api-url.com/api/
API_TIMEOUT=120
```

### App Constants

Modify `lib/constants.dart` for:
- Color schemes
- API endpoints
- Route names
- Error messages
- UI constants

## 📁 Project Structure

```
Nhom10_QLYCSV_NopBai-main/
│
├── android/                    # Android native code
├── ios/                        # iOS native code
├── web/                        # Web platform code
├── linux/                      # Linux platform code
├── macos/                      # macOS platform code
├── windows/                    # Windows platform code
│
├── assets/                     # Static assets
│   ├── Backgrounds/           # Background images
│   ├── Fonts/                 # Custom fonts
│   ├── icons/                 # Icon assets
│   ├── images/                # Image assets
│   └── RiveAssets/           # Rive animation files
│
├── lib/                       # Main application code
│   ├── main.dart             # App entry point
│   ├── constants.dart        # App constants
│   │
│   ├── class/                # Data models
│   │   ├── sinhvien.dart    # Student model
│   │   ├── yeucau.dart      # Request model
│   │   ├── taikhoan.dart    # Account model
│   │   ├── nhanvien.dart    # Staff model
│   │   ├── tin_tuc.dart     # News model
│   │   ├── thongbao.dart    # Notification model
│   │   ├── doanchat.dart    # Chat model
│   │   ├── lop.dart         # Class model
│   │   └── ...              # Other models
│   │
│   ├── model/                # DTOs and view models
│   │   ├── login_model.dart
│   │   ├── login_response.dart
│   │   ├── menu.dart
│   │   └── ...
│   │
│   ├── screens/              # UI screens
│   │   ├── onboding/        # Onboarding screens
│   │   ├── home/            # Home/Dashboard
│   │   ├── profile/         # User profile
│   │   ├── request/         # Request management
│   │   ├── notification/    # Notifications
│   │   ├── search/          # Search functionality
│   │   ├── admin_screens/   # Admin-only screens
│   │   └── entryPoint/      # Main navigation
│   │
│   ├── services/             # API services
│   │   ├── api_login.dart
│   │   ├── api_sinhvien.dart
│   │   ├── api_yeucau.dart
│   │   ├── api_nhanvien.dart
│   │   ├── api_news_service.dart
│   │   ├── api_thongbao.dart
│   │   └── ...              # Other API services
│   │
│   └── utils/                # Utilities
│       └── rive_utils.dart  # Rive animation helpers
│
├── pubspec.yaml              # Dependencies
├── analysis_options.yaml     # Linter configuration
└── README.md                 # This file
```

## 💻 Usage

### For Students

1. **Login**: Use your student credentials to log in
2. **Dashboard**: View important news and notifications
3. **Submit Request**: Navigate to Request section and create a new request
4. **Track Requests**: Monitor request status in real-time
5. **Chat**: Communicate with staff about your requests
6. **Profile**: View and update your personal information

### For Administrators/Staff

1. **Login**: Use admin credentials to access admin features
2. **Dashboard**: View statistics and pending requests
3. **Manage Students**: Add, edit, or remove student records
4. **Process Requests**: Review and approve/reject student requests
5. **Publish News**: Create and publish news articles
6. **Send Notifications**: Notify students about important updates
7. **Manage Staff**: Add and manage staff accounts

## 🔌 API Integration

The app integrates with the backend API using the following architecture:

### API Service Layer

Each feature has its dedicated API service:

```dart
// Example: api_sinhvien.dart
class SinhVienApiService {
  static const String baseUrl = 'http://your-api/api/';
  
  Future<List<SinhVien>> getAllSinhVien() async {
    final response = await http.get(Uri.parse('${baseUrl}SinhVien'));
    // Handle response
  }
}
```

### Authentication Flow

1. User enters credentials
2. App sends POST request to `/api/Auth/login`
3. Server responds with JWT token
4. Token is stored in SharedPreferences
5. Token is included in subsequent API requests
6. Token is decoded to check expiration

### Error Handling

- Network errors: Display user-friendly messages
- Server errors: Parse and display error details
- Token expiration: Auto-logout and redirect to login
- Timeout handling: 120-second timeout for requests

## 🎨 State Management

The app uses **Provider** and **BLoC** for state management:

### Provider Pattern

Used for simple state management and dependency injection:

```dart
ChangeNotifierProvider(
  create: (context) => UserProvider(),
  child: MyApp(),
)
```

### BLoC Pattern

Used for complex business logic and state management:

```dart
BlocProvider(
  create: (context) => RequestBloc(),
  child: RequestScreen(),
)
```

## 🏗️ Build & Deployment

### Android

#### Debug Build
```bash
flutter build apk --debug
```

#### Release Build
```bash
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
```

#### App Bundle (for Google Play)
```bash
flutter build appbundle --release
```

### iOS

#### Debug Build
```bash
flutter build ios --debug
```

#### Release Build
```bash
flutter build ios --release
# Then open in Xcode for signing and publishing
```

### Web

```bash
flutter build web --release
# Output: build/web/
```

### Desktop

#### Windows
```bash
flutter build windows --release
```

#### macOS
```bash
flutter build macos --release
```

#### Linux
```bash
flutter build linux --release
```

## 🧪 Testing

### Run Tests

```bash
# Run all tests
flutter test

# Run tests with coverage
flutter test --coverage
```

### Widget Testing

```bash
flutter test test/widget_test.dart
```

## 🐛 Debugging

### Enable Logging

Add debug prints in service files to track API calls:

```dart
print('API Request: $url');
print('Response: ${response.body}');
```

### Flutter DevTools

```bash
flutter pub global activate devtools
flutter pub global run devtools
```

## 📱 Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| Android  | ✅ Full Support | API 21+ |
| iOS      | ✅ Full Support | iOS 12.0+ |
| Web      | ✅ Full Support | Modern browsers |
| Windows  | ✅ Full Support | Windows 10+ |
| macOS    | ✅ Full Support | macOS 10.14+ |
| Linux    | ✅ Full Support | Ubuntu 18.04+ |

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow Flutter/Dart style guidelines
- Use meaningful widget and variable names
- Add comments for complex logic
- Write unit tests for new features
- Update documentation for API changes
- Test on multiple devices before submitting PR

## 🔮 Upcoming Features

- [ ] Biometric authentication (fingerprint/face ID)
- [ ] Dark mode toggle in settings
- [ ] Offline mode with local database (SQLite)
- [ ] Push notifications (FCM)
- [ ] File attachment support for requests
- [ ] Export data to PDF
- [ ] Multi-language support (i18n)
- [ ] Voice input for messages
- [ ] Calendar integration for events
- [ ] QR code scanning for quick login
- [ ] Advanced filtering and sorting
- [ ] Real-time chat using WebSocket

## 🐛 Known Issues

- API timeout may occur on slow networks (configured to 120s)
- First launch may be slow due to asset loading
- Some animations may lag on older devices

## 🔒 Security Considerations

- JWT tokens are stored securely in SharedPreferences
- Sensitive data is not logged in production builds
- HTTPS is enforced for all API communications
- Token expiration is handled gracefully
- Input validation on all forms

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- Nhom 10 - Initial work

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Rive for beautiful animations
- Backend API team for robust API endpoints
- All contributors and testers

## 📞 Support & Contact

For questions or issues:
- Open an issue in the repository
- Contact the development team
- Email: support@studentmanagement.com

---

## 🔗 Related Projects

- **Backend API**: [Student Management System - Backend API](https://github.com/HuynhAnhTuan0705/Student-Management-System---Backend-API)

## 📚 Documentation

For more detailed documentation:
- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Documentation](https://dart.dev/guides)
- [API Documentation](../backend-api/README.md)

---

**Note**: This is the mobile application frontend. Make sure the backend API is running and accessible before using this app. Update the API endpoint in `constants.dart` to match your backend URL.

## 🚦 Getting Started Checklist

- [ ] Install Flutter SDK
- [ ] Clone the repository
- [ ] Run `flutter pub get`
- [ ] Configure API endpoint in `constants.dart`
- [ ] Run code generation if needed
- [ ] Connect a device or start an emulator
- [ ] Run `flutter run`
- [ ] Test login with provided credentials
- [ ] Explore the features!

Happy coding! 🎉
