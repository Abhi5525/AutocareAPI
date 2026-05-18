# Flutter Mobile App - Complete Architecture Guide

## 📋 Table of Contents
1. [Project Structure](#project-structure)
2. [Architecture Pattern](#architecture-pattern)
3. [State Management](#state-management)
4. [Navigation](#navigation)
5. [Theme & Styling](#theme--styling)
6. [Core Features Implementation](#core-features-implementation)
7. [Package Dependencies](#package-dependencies)

---

## 🏗️ Project Structure

### Recommended Folder Structure

```
autocare_mobile/
├── android/                    # Android-specific files
├── ios/                        # iOS-specific files
├── lib/
│   ├── main.dart               # App entry point
│   │
│   ├── core/                   # Core configurations
│   │   ├── constants/
│   │   │   ├── app_constants.dart
│   │   │   ├── api_endpoints.dart
│   │   │   └── app_colors.dart
│   │   ├── themes/
│   │   │   ├── app_theme.dart
│   │   │   └── dark_theme.dart
│   │   ├── routes/
│   │   │   ├── app_router.dart
│   │   │   └── route_names.dart
│   │   └── utils/
│   │       ├── validators.dart
│   │       ├── formatters.dart
│   │       └── helpers.dart
│   │
│   ├── data/                   # Data layer
│   │   ├── models/             # Data models
│   │   │   ├── user_model.dart
│   │   │   ├── vehicle_model.dart
│   │   │   ├── service_model.dart
│   │   │   └── access_request_model.dart
│   │   ├── repositories/       # Data repositories
│   │   │   ├── auth_repository.dart
│   │   │   ├── vehicle_repository.dart
│   │   │   ├── service_repository.dart
│   │   │   └── photo_repository.dart
│   │   ├── services/           # API services
│   │   │   ├── api_client.dart
│   │   │   ├── auth_service.dart
│   │   │   ├── vehicle_service.dart
│   │   │   ├── service_service.dart
│   │   │   └── notification_service.dart
│   │   └── local/              # Local storage
│   │       ├── hive_service.dart
│   │       ├── secure_storage.dart
│   │       └── cache_manager.dart
│   │
│   ├── domain/                 # Business logic layer
│   │   ├── entities/           # Domain entities
│   │   │   ├── user_entity.dart
│   │   │   ├── vehicle_entity.dart
│   │   │   └── service_entity.dart
│   │   ├── repositories/       # Repository interfaces
│   │   │   ├── i_auth_repository.dart
│   │   │   ├── i_vehicle_repository.dart
│   │   │   └── i_service_repository.dart
│   │   └── usecases/           # Use cases
│   │       ├── auth/
│   │       │   ├── login_usecase.dart
│   │       │   ├── register_usecase.dart
│   │       │   └── logout_usecase.dart
│   │       ├── vehicles/
│   │       │   ├── get_vehicles_usecase.dart
│   │       │   ├── create_vehicle_usecase.dart
│   │       │   └── update_vehicle_usecase.dart
│   │       └── services/
│   │           ├── create_service_usecase.dart
│   │           ├── approve_service_usecase.dart
│   │           └── get_service_history_usecase.dart
│   │
│   ├── presentation/           # UI layer
│   │   ├── widgets/            # Reusable widgets
│   │   │   ├── common/
│   │   │   │   ├── custom_button.dart
│   │   │   │   ├── custom_textfield.dart
│   │   │   │   ├── loading_indicator.dart
│   │   │   │   ├── error_widget.dart
│   │   │   │   └── empty_state.dart
│   │   │   ├── vehicle/
│   │   │   │   ├── vehicle_card.dart
│   │   │   │   ├── vehicle_photo_gallery.dart
│   │   │   │   └── qr_scanner_button.dart
│   │   │   └── service/
│   │   │       ├── service_card.dart
│   │   │       ├── voice_record_button.dart
│   │   │       └── parts_list.dart
│   │   │
│   │   ├── screens/            # Full screens
│   │   │   ├── auth/
│   │   │   │   ├── login_screen.dart
│   │   │   │   ├── register_screen.dart
│   │   │   │   ├── forgot_password_screen.dart
│   │   │   │   └── splash_screen.dart
│   │   │   ├── home/
│   │   │   │   ├── owner_home_screen.dart
│   │   │   │   ├── mechanic_home_screen.dart
│   │   │   │   └── admin_home_screen.dart
│   │   │   ├── vehicles/
│   │   │   │   ├── vehicle_list_screen.dart
│   │   │   │   ├── add_vehicle_screen.dart
│   │   │   │   ├── edit_vehicle_screen.dart
│   │   │   │   └── vehicle_detail_screen.dart
│   │   │   ├── services/
│   │   │   │   ├── service_list_screen.dart
│   │   │   │   ├── create_service_screen.dart
│   │   │   │   ├── voice_service_screen.dart
│   │   │   │   ├── service_detail_screen.dart
│   │   │   │   └── edit_service_screen.dart
│   │   │   ├── profile/
│   │   │   │   ├── profile_screen.dart
│   │   │   │   ├── edit_profile_screen.dart
│   │   │   │   └── change_password_screen.dart
│   │   │   ├── access/
│   │   │   │   ├── access_requests_screen.dart
│   │   │   │   └── send_access_request_screen.dart
│   │   │   └── admin/
│   │   │       ├── admin_dashboard_screen.dart
│   │   │       ├── mechanic_approval_screen.dart
│   │   │       └── all_vehicles_screen.dart
│   │   │
│   │   └── providers/          # State management (Riverpod)
│   │       ├── auth_provider.dart
│   │       ├── vehicle_provider.dart
│   │       ├── service_provider.dart
│   │       ├── theme_provider.dart
│   │       └── notification_provider.dart
│   │
│   └── config/                 # Configuration
│       ├── flavor_config.dart  # Dev/Staging/Prod configs
│       └── env_config.dart     # Environment variables
│
├── assets/                     # Static assets
│   ├── images/
│   │   ├── logo.png
│   │   └── illustrations/
│   ├── fonts/
│   └── icons/
│
├── test/                       # Test files
│   ├── unit/
│   ├── widget/
│   └── integration/
│
├── pubspec.yaml                # Dependencies
├── README.md
└── .gitignore
```

---

## 🏛️ Architecture Pattern

### Clean Architecture with Riverpod

We'll use **Clean Architecture** pattern with three layers:

```
┌─────────────────────────────────────┐
│      PRESENTATION LAYER             │
│  (UI, Widgets, Providers)           │
└─────────────────────────────────────┘
              ↓ depends on
┌─────────────────────────────────────┐
│        DOMAIN LAYER                 │
│  (Entities, Use Cases, Interfaces)  │
└─────────────────────────────────────┘
              ↓ depends on
┌─────────────────────────────────────┐
│         DATA LAYER                  │
│  (Models, Repositories, Services)   │
└─────────────────────────────────────┘
```

### Why This Pattern?

✅ **Separation of Concerns**: Each layer has clear responsibility  
✅ **Testability**: Easy to unit test each layer  
✅ **Maintainability**: Changes in one layer don't affect others  
✅ **Scalability**: Easy to add new features  
✅ **Flexibility**: Can swap implementations (e.g., change database)

---

## 🔄 State Management

### Using Flutter Riverpod

**Why Riverpod?**
- Compile-time safety
- No context required
- Easy testing
- Built-in caching
- Auto-dispose when not needed

### Setup

```yaml
# pubspec.yaml
dependencies:
  flutter_riverpod: ^2.4.9
  riverpod_annotation: ^2.3.3

dev_dependencies:
  riverpod_generator: ^2.3.9
  build_runner: ^2.4.8
```

### Example: Auth Provider

```dart
// lib/presentation/providers/auth_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../domain/usecases/auth/login_usecase.dart';
import '../../data/repositories/auth_repository.dart';

// Repository provider
final authRepositoryProvider = Provider<AuthRepository>((ref) {
  return AuthRepository();
});

// Login use case provider
final loginUseCaseProvider = Provider<LoginUseCase>((ref) {
  final repository = ref.watch(authRepositoryProvider);
  return LoginUseCase(repository);
});

// Auth state notifier
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final LoginUseCase _loginUseCase;
  
  AuthNotifier(this._loginUseCase) : super(const AsyncValue.data(null));
  
  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();
    try {
      final user = await _loginUseCase.execute(email, password);
      state = AsyncValue.data(user);
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
    }
  }
  
  void logout() {
    state = const AsyncValue.data(null);
  }
}

// Auth provider
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>((ref) {
  final loginUseCase = ref.watch(loginUseCaseProvider);
  return AuthNotifier(loginUseCase);
});
```

### Usage in Widget

```dart
// lib/presentation/screens/auth/login_screen.dart
class LoginScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authState = ref.watch(authProvider);
    
    return Scaffold(
      body: authState.when(
        data: (user) => user != null 
          ? HomeScreen() 
          : LoginForm(),
        loading: () => LoadingIndicator(),
        error: (error, _) => ErrorWidget(error.toString()),
      ),
    );
  }
}
```

---

## 🧭 Navigation

### Using go_router for Declarative Routing

```yaml
# pubspec.yaml
dependencies:
  go_router: ^13.0.0
```

### Router Configuration

```dart
// lib/core/routes/app_router.dart
import 'package:go_router/go_router.dart';
import '../../presentation/screens/auth/login_screen.dart';
import '../../presentation/screens/home/owner_home_screen.dart';
import '../../presentation/screens/vehicles/vehicle_list_screen.dart';

final GoRouter appRouter = GoRouter(
  initialLocation: '/splash',
  redirect: (context, state) {
    // Check authentication
    final isAuthenticated = AuthService.isAuthenticated();
    final isLoggingIn = state.matchedLocation == '/login';
    
    if (!isAuthenticated && !isLoggingIn) {
      return '/login';
    }
    
    if (isAuthenticated && isLoggingIn) {
      return '/home';
    }
    
    return null;
  },
  routes: [
    // Auth Routes
    GoRoute(
      path: '/splash',
      builder: (context, state) => SplashScreen(),
    ),
    GoRoute(
      path: '/login',
      builder: (context, state) => LoginScreen(),
    ),
    GoRoute(
      path: '/register',
      builder: (context, state) => RegisterScreen(),
    ),
    
    // Protected Routes
    ShellRoute(
      builder: (context, state, child) => MainLayout(child: child),
      routes: [
        GoRoute(
          path: '/home',
          builder: (context, state) => OwnerHomeScreen(),
        ),
        GoRoute(
          path: '/vehicles',
          builder: (context, state) => VehicleListScreen(),
        ),
        GoRoute(
          path: '/vehicles/:id',
          builder: (context, state) {
            final vehicleId = int.parse(state.pathParameters['id']!);
            return VehicleDetailScreen(vehicleId: vehicleId);
          },
        ),
        GoRoute(
          path: '/services',
          builder: (context, state) => ServiceListScreen(),
        ),
      ],
    ),
  ],
);
```

### Navigation Examples

```dart
// Navigate to screen
context.go('/vehicles');

// Navigate with parameters
context.go('/vehicles/123');

// Navigate back
context.pop();

// Replace current route
context.goReplacement('/home');
```

---

## 🎨 Theme & Styling

### Material Design 3 with Custom Theme

```dart
// lib/core/themes/app_theme.dart
import 'package:flutter/material.dart';

class AppTheme {
  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: ColorScheme.fromSeed(
        seedColor: const Color(0xFF1976D2),
        brightness: Brightness.light,
      ),
      appBarTheme: const AppBarTheme(
        centerTitle: true,
        elevation: 0,
      ),
      cardTheme: CardTheme(
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(8),
        ),
        filled: true,
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 12),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(8),
          ),
        ),
      ),
    );
  }
  
  static ThemeData get darkTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: ColorScheme.fromSeed(
        seedColor: const Color(0xFF1976D2),
        brightness: Brightness.dark,
      ),
      // ... similar customizations
    );
  }
}
```

### Usage

```dart
// lib/main.dart
void main() {
  runApp(
    ProviderScope(
      child: MaterialApp.router(
        routerConfig: appRouter,
        theme: AppTheme.lightTheme,
        darkTheme: AppTheme.darkTheme,
        themeMode: ThemeMode.system,
      ),
    ),
  );
}
```

---

## 📦 Package Dependencies

### Essential Packages

```yaml
# pubspec.yaml
name: autocare_mobile
description: AutoCare Connect Mobile App

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.9
  riverpod_annotation: ^2.3.3
  
  # Navigation
  go_router: ^13.0.0
  
  # HTTP Client
  dio: ^5.4.0
  pretty_dio_logger: ^1.3.1
  
  # Local Storage
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  flutter_secure_storage: ^9.0.0
  
  # Image Handling
  image_picker: ^1.0.5
  image_cropper: ^5.0.1
  cached_network_image: ^3.3.1
  
  # QR Code
  mobile_scanner: ^3.5.5
  qr_flutter: ^4.1.0
  
  # Camera
  camera: ^0.10.5+5
  
  # Location & Maps
  geolocator: ^10.1.0
  google_maps_flutter: ^2.5.3
  geocoding: ^2.1.1
  
  # Push Notifications
  firebase_core: ^2.24.2
  firebase_messaging: ^14.7.10
  
  # Voice Recording
  record: ^5.0.4
  path_provider: ^2.1.1
  
  # Utilities
  intl: ^0.19.0
  uuid: ^4.2.2
  connectivity_plus: ^5.0.2
  package_info_plus: ^5.0.1
  
  # UI Components
  flutter_svg: ^2.0.9
  lottie: ^2.7.0
  shimmer: ^3.0.0
  fl_chart: ^0.66.0
  
  # Forms & Validation
  flutter_form_builder: ^9.1.1
  form_builder_validators: ^9.1.0
  
  # Calendar
  table_calendar: ^3.0.9
  
  # Biometric Auth
  local_auth: ^2.1.7
  
  # File Handling
  file_picker: ^6.1.1
  open_file: ^3.3.2
  
  # Animations
  animations: ^2.0.11
  
  # Permission Handler
  permission_handler: ^11.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  build_runner: ^2.4.8
  riverpod_generator: ^2.3.9
  mockito: ^5.4.4
  integration_test:
    sdk: flutter
```

---

## 🚀 Core Features Implementation

### 1. Authentication Flow

#### Login Screen

```dart
// lib/presentation/screens/auth/login_screen.dart
class LoginScreen extends ConsumerStatefulWidget {
  @override
  ConsumerState<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends ConsumerState<LoginScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _obscurePassword = true;
  
  Future<void> _handleLogin() async {
    if (!_formKey.currentState!.validate()) return;
    
    final email = _emailController.text.trim();
    final password = _passwordController.text;
    
    await ref.read(authProvider.notifier).login(email, password);
  }
  
  @override
  Widget build(BuildContext context) {
    final authState = ref.watch(authProvider);
    
    return Scaffold(
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(24.0),
          child: Form(
            key: _formKey,
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                // Logo
                Image.asset('assets/images/logo.png', height: 120),
                const SizedBox(height: 40),
                
                // Email Field
                TextFormField(
                  controller: _emailController,
                  keyboardType: TextInputType.emailAddress,
                  decoration: const InputDecoration(
                    labelText: 'Email or Phone',
                    prefixIcon: Icon(Icons.person),
                  ),
                  validator: (value) {
                    if (value?.isEmpty ?? true) {
                      return 'Please enter email or phone';
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 16),
                
                // Password Field
                TextFormField(
                  controller: _passwordController,
                  obscureText: _obscurePassword,
                  decoration: InputDecoration(
                    labelText: 'Password',
                    prefixIcon: const Icon(Icons.lock),
                    suffixIcon: IconButton(
                      icon: Icon(
                        _obscurePassword 
                          ? Icons.visibility_off 
                          : Icons.visibility,
                      ),
                      onPressed: () {
                        setState(() {
                          _obscurePassword = !_obscurePassword;
                        });
                      },
                    ),
                  ),
                  validator: (value) {
                    if (value?.isEmpty ?? true) {
                      return 'Please enter password';
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 24),
                
                // Login Button
                authState.when(
                  data: (_) => ElevatedButton(
                    onPressed: _handleLogin,
                    child: const Text('Login'),
                  ),
                  loading: () => const CircularProgressIndicator(),
                  error: (error, _) => Column(
                    children: [
                      Text(error.toString(), style: TextStyle(color: Colors.red)),
                      ElevatedButton(
                        onPressed: _handleLogin,
                        child: const Text('Retry'),
                      ),
                    ],
                  ),
                ),
                
                const SizedBox(height: 16),
                
                // Forgot Password
                TextButton(
                  onPressed: () => context.go('/forgot-password'),
                  child: const Text('Forgot Password?'),
                ),
                
                // Register Link
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    const Text("Don't have an account? "),
                    TextButton(
                      onPressed: () => context.go('/register'),
                      child: const Text('Register'),
                    ),
                  ],
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
  
  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }
}
```

### 2. Vehicle List Screen

```dart
// lib/presentation/screens/vehicles/vehicle_list_screen.dart
class VehicleListScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final vehiclesAsync = ref.watch(vehiclesProvider);
    
    return Scaffold(
      appBar: AppBar(
        title: const Text('My Vehicles'),
        actions: [
          IconButton(
            icon: const Icon(Icons.qr_code_scanner),
            onPressed: () => _scanQR(context),
          ),
        ],
      ),
      body: vehiclesAsync.when(
        data: (vehicles) {
          if (vehicles.isEmpty) {
            return EmptyState(
              icon: Icons.directions_car,
              title: 'No Vehicles',
              subtitle: 'Add your first vehicle to get started',
              actionText: 'Add Vehicle',
              onAction: () => context.go('/vehicles/add'),
            );
          }
          
          return RefreshIndicator(
            onRefresh: () => ref.refresh(vehiclesProvider.future),
            child: ListView.builder(
              padding: const EdgeInsets.all(16),
              itemCount: vehicles.length,
              itemBuilder: (context, index) {
                final vehicle = vehicles[index];
                return VehicleCard(
                  vehicle: vehicle,
                  onTap: () => context.go('/vehicles/${vehicle.id}'),
                );
              },
            ),
          );
        },
        loading: () => const LoadingIndicator(),
        error: (error, _) => ErrorWidget(
          message: error.toString(),
          onRetry: () => ref.refresh(vehiclesProvider),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => context.go('/vehicles/add'),
        child: const Icon(Icons.add),
      ),
    );
  }
  
  Future<void> _scanQR(BuildContext context) async {
    final result = await Navigator.push(
      context,
      MaterialPageRoute(builder: (_) => QRScannerScreen()),
    );
    
    if (result != null) {
      // Handle scanned QR code
      context.go('/vehicles/${result.vehicleId}');
    }
  }
}
```

### 3. Voice Service Screen

```dart
// lib/presentation/screens/services/voice_service_screen.dart
class VoiceServiceScreen extends ConsumerStatefulWidget {
  @override
  ConsumerState<VoiceServiceScreen> createState() => _VoiceServiceScreenState();
}

class _VoiceServiceScreenState extends ConsumerState<VoiceServiceScreen> {
  final Record _recorder = Record();
  bool _isRecording = false;
  String? _audioPath;
  
  Future<void> _startRecording() async {
    try {
      if (await _recorder.hasPermission()) {
        final path = '${(await getTemporaryDirectory()).path}/service_recording.aac';
        await _recorder.start(path: path);
        setState(() {
          _isRecording = true;
          _audioPath = path;
        });
      }
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Failed to start recording: $e')),
      );
    }
  }
  
  Future<void> _stopRecording() async {
    try {
      final path = await _recorder.stop();
      setState(() {
        _isRecording = false;
      });
      
      // Process audio
      if (path != null) {
        await _processVoiceRecording(path);
      }
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Failed to stop recording: $e')),
      );
    }
  }
  
  Future<void> _processVoiceRecording(String audioPath) async {
    // Upload audio to backend for processing
    final result = await ref.read(serviceProvider.notifier).processVoiceRecording(audioPath);
    
    if (result != null) {
      // Navigate to review screen
      context.go('/services/review/${result.draftId}');
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Voice Service Entry'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Recording Animation
            if (_isRecording)
              Lottie.asset('assets/animations/recording.json')
            else
              const Icon(Icons.mic, size: 100, color: Colors.blue),
            
            const SizedBox(height: 32),
            
            // Instructions
            Text(
              _isRecording 
                ? 'Recording... Tap to stop'
                : 'Tap microphone to start recording',
              style: Theme.of(context).textTheme.titleLarge,
            ),
            
            const SizedBox(height: 48),
            
            // Record Button
            GestureDetector(
              onTap: _isRecording ? _stopRecording : _startRecording,
              child: Container(
                width: 80,
                height: 80,
                decoration: BoxDecoration(
                  color: _isRecording ? Colors.red : Colors.blue,
                  shape: BoxShape.circle,
                ),
                child: Icon(
                  _isRecording ? Icons.stop : Icons.mic,
                  color: Colors.white,
                  size: 40,
                ),
              ),
            ),
            
            const SizedBox(height: 32),
            
            // Tips
            Card(
              margin: const EdgeInsets.all(24),
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('Tips:', style: Theme.of(context).textTheme.titleMedium),
                    const SizedBox(height: 8),
                    const Text('• Speak clearly'),
                    const Text('• Mention vehicle registration'),
                    const Text('• Describe work done'),
                    const Text('• State costs if known'),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
  
  @override
  void dispose() {
    _recorder.dispose();
    super.dispose();
  }
}
```

---

## 📱 Role-Based UI

### Owner Dashboard

```dart
// lib/presentation/screens/home/owner_home_screen.dart
class OwnerHomeScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final user = ref.watch(authProvider).value;
    final vehicles = ref.watch(vehiclesProvider).value ?? [];
    final pendingRequests = ref.watch(accessRequestsProvider).value ?? [];
    
    return Scaffold(
      appBar: AppBar(
        title: const Text('AutoCare Connect'),
        actions: [
          IconButton(
            icon: const Icon(Icons.notifications),
            onPressed: () => context.go('/notifications'),
          ),
        ],
      ),
      body: RefreshIndicator(
        onRefresh: () async {
          await ref.refresh(vehiclesProvider.future);
          await ref.refresh(accessRequestsProvider.future);
        },
        child: SingleChildScrollView(
          physics: const AlwaysScrollableScrollPhysics(),
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Welcome Section
              Text(
                'Welcome, ${user?.fullName ?? "User"}',
                style: Theme.of(context).textTheme.headlineSmall,
              ),
              const SizedBox(height: 24),
              
              // Quick Stats
              Row(
                children: [
                  Expanded(
                    child: StatCard(
                      icon: Icons.directions_car,
                      label: 'Vehicles',
                      value: vehicles.length.toString(),
                      color: Colors.blue,
                    ),
                  ),
                  const SizedBox(width: 16),
                  Expanded(
                    child: StatCard(
                      icon: Icons.build,
                      label: 'Services',
                      value: '12',
                      color: Colors.green,
                    ),
                  ),
                ],
              ),
              const SizedBox(height: 24),
              
              // Pending Access Requests
              if (pendingRequests.isNotEmpty) ...[
                Text('Pending Access Requests', 
                  style: Theme.of(context).textTheme.titleLarge),
                const SizedBox(height: 12),
                ListView.builder(
                  shrinkWrap: true,
                  physics: const NeverScrollableScrollPhysics(),
                  itemCount: pendingRequests.length,
                  itemBuilder: (context, index) {
                    final request = pendingRequests[index];
                    return AccessRequestCard(request: request);
                  },
                ),
                const SizedBox(height: 24),
              ],
              
              // My Vehicles
              Text('My Vehicles', 
                style: Theme.of(context).textTheme.titleLarge),
              const SizedBox(height: 12),
              ListView.builder(
                shrinkWrap: true,
                physics: const NeverScrollableScrollPhysics(),
                itemCount: vehicles.length,
                itemBuilder: (context, index) {
                  return VehicleCard(vehicle: vehicles[index]);
                },
              ),
            ],
          ),
        ),
      ),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: 0,
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
          BottomNavigationBarItem(icon: Icon(Icons.car_repair), label: 'Services'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Profile'),
        ],
        onTap: (index) {
          switch (index) {
            case 0: break;
            case 1: context.go('/services');
            case 2: context.go('/profile');
          }
        },
      ),
    );
  }
}
```

### Mechanic Dashboard

```dart
// lib/presentation/screens/home/mechanic_home_screen.dart
class MechanicHomeScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final stats = ref.watch(mechanicStatsProvider).value;
    
    return Scaffold(
      appBar: AppBar(
        title: const Text('Mechanic Dashboard'),
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            // Earnings Card
            EarningsCard(stats: stats),
            const SizedBox(height: 16),
            
            // Quick Actions
            Row(
              children: [
                Expanded(
                  child: ActionButton(
                    icon: Icons.qr_code_scanner,
                    label: 'Scan QR',
                    onTap: () => _scanQR(context),
                  ),
                ),
                const SizedBox(width: 16),
                Expanded(
                  child: ActionButton(
                    icon: Icons.mic,
                    label: 'Voice Entry',
                    onTap: () => context.go('/services/voice'),
                  ),
                ),
              ],
            ),
            const SizedBox(height: 24),
            
            // Recent Services
            Text('Recent Services', 
              style: Theme.of(context).textTheme.titleLarge),
            const SizedBox(height: 12),
            RecentServicesList(),
          ],
        ),
      ),
    );
  }
}
```

---

## 🔧 API Client Setup

### Dio Configuration

```dart
// lib/data/services/api_client.dart
import 'package:dio/dio.dart';
import 'package:pretty_dio_logger/pretty_dio_logger.dart';
import '../../core/constants/api_endpoints.dart';
import '../local/secure_storage.dart';

class ApiClient {
  late final Dio _dio;
  
  ApiClient() {
    _dio = Dio(BaseOptions(
      baseUrl: ApiEndpoints.baseUrl,
      connectTimeout: const Duration(seconds: 30),
      receiveTimeout: const Duration(seconds: 30),
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
    ));
    
    // Add interceptors
    _dio.interceptors.add(AuthInterceptor());
    _dio.interceptors.add(PrettyDioLogger(
      requestHeader: true,
      requestBody: true,
      responseBody: true,
      responseHeader: false,
      compact: true,
    ));
  }
  
  Dio get dio => _dio;
}

class AuthInterceptor extends Interceptor {
  @override
  void onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await SecureStorage.getToken();
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }
  
  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // Token expired, logout user
      AuthService.logout();
    }
    handler.next(err);
  }
}
```

---

## ✅ Implementation Checklist

### Phase 1: Foundation
- [ ] Set up Flutter project
- [ ] Configure dependencies
- [ ] Set up folder structure
- [ ] Implement theme
- [ ] Configure navigation
- [ ] Set up Riverpod providers

### Phase 2: Authentication
- [ ] Create login screen
- [ ] Create register screen
- [ ] Implement auth repository
- [ ] Add secure token storage
- [ ] Add biometric auth
- [ ] Test auth flow

### Phase 3: Core Features
- [ ] Build vehicle list screen
- [ ] Build add/edit vehicle screens
- [ ] Implement photo upload
- [ ] Add QR scanner
- [ ] Create service list screen
- [ ] Build service creation flow

### Phase 4: Advanced Features
- [ ] Implement voice recording
- [ ] Add push notifications
- [ ] Create offline mode
- [ ] Add location services
- [ ] Build dashboards
- [ ] Add analytics charts

### Phase 5: Polish
- [ ] Add loading states
- [ ] Add error handling
- [ ] Add empty states
- [ ] Optimize performance
- [ ] Write tests
- [ ] Fix bugs

---

**Next Step**: Review specific feature guides for detailed implementation of each module.
