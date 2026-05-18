# AutoCare Connect - Flutter Implementation Part 5
## API Services, State Management & Screens

This is **Part 5** continuing from [Part 4](./COMPLETE_IMPLEMENTATION_GUIDE_PART4_FLUTTER.md). This part covers API services, state management, and complete screen implementations.

---

## Table of Contents (Part 5)
5. [API Services](#5-api-services)
6. [State Management with Riverpod](#6-state-management-with-riverpod)
7. [Authentication Screens](#7-authentication-screens)
8. [Vehicle Screens](#8-vehicle-screens)
9. [Service Record Screens](#9-service-record-screens)
10. [Main App Entry Point](#10-main-app-entry-point)

---

## 5. API Services

**File: `lib/data/services/api_client.dart`**

```dart
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import 'package:pretty_dio_logger/pretty_dio_logger.dart';
import '../../core/constants/app_constants.dart';

class ApiClient {
  static final ApiClient _instance = ApiClient._internal();
  factory ApiClient() => _instance;
  ApiClient._internal();

  late Dio dio;
  final FlutterSecureStorage _storage = const FlutterSecureStorage();

  Future<void> init() async {
    dio = Dio(
      BaseOptions(
        baseUrl: AppConstants.baseUrl,
        connectTimeout: const Duration(seconds: 30),
        receiveTimeout: const Duration(seconds: 30),
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json',
        },
      ),
    );

    // Add interceptor for logging
    dio.interceptors.add(
      PrettyDioLogger(
        requestHeader: true,
        requestBody: true,
        responseBody: true,
        responseHeader: false,
        error: true,
        compact: true,
      ),
    );

    // Add auth interceptor
    dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) async {
        final token = await _storage.read(key: AppConstants.accessTokenKey);
        if (token != null) {
          options.headers['Authorization'] = 'Bearer $token';
        }
        return handler.next(options);
      },
      onError: (error, handler) async {
        if (error.response?.statusCode == 401) {
          // Token expired, try to refresh
          final refreshed = await _refreshToken();
          if (refreshed) {
            // Retry the request
            final opts = Options(
              method: error.requestOptions.method,
              headers: error.requestOptions.headers,
            );
            final response = await dio.request(
              error.requestOptions.path,
              options: opts,
              data: error.requestOptions.data,
              queryParameters: error.requestOptions.queryParameters,
            );
            return handler.resolve(response);
          }
        }
        return handler.next(error);
      },
    ));
  }

  Future<bool> _refreshToken() async {
    try {
      final refreshToken = await _storage.read(key: AppConstants.refreshTokenKey);
      if (refreshToken == null) return false;

      final response = await dio.post(
        '${AppConstants.authEndpoint}/refresh',
        queryParameters: {'refresh_token': refreshToken},
      );

      if (response.statusCode == 200) {
        final data = response.data;
        await _storage.write(key: AppConstants.accessTokenKey, value: data['access_token']);
        await _storage.write(key: AppConstants.refreshTokenKey, value: data['refresh_token']);
        return true;
      }
      return false;
    } catch (e) {
      return false;
    }
  }

  Future<void> clearTokens() async {
    await _storage.delete(key: AppConstants.accessTokenKey);
    await _storage.delete(key: AppConstants.refreshTokenKey);
  }
}
```

**File: `lib/data/services/auth_service.dart`**

```dart
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import '../../core/constants/app_constants.dart';
import '../models/auth_models.dart';
import '../models/user_model.dart';
import 'api_client.dart';

class AuthService {
  final ApiClient _apiClient = ApiClient();
  final FlutterSecureStorage _storage = const FlutterSecureStorage();

  Future<AuthResponse> login(LoginRequest request) async {
    try {
      final formData = FormData.fromMap(request.toFormFields());
      final response = await _apiClient.dio.post(
        '${AppConstants.authEndpoint}/login',
        data: formData,
        options: Options(
          contentType: 'application/x-www-form-urlencoded',
        ),
      );

      if (response.statusCode == 200) {
        final authResponse = AuthResponse.fromJson(response.data);
        
        // Store tokens
        await _storage.write(
          key: AppConstants.accessTokenKey,
          value: authResponse.accessToken,
        );
        await _storage.write(
          key: AppConstants.refreshTokenKey,
          value: authResponse.refreshToken,
        );

        return authResponse;
      } else {
        throw Exception('Login failed');
      }
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  Future<UserModel> register(RegisterRequest request) async {
    try {
      final response = await _apiClient.dio.post(
        '${AppConstants.authEndpoint}/register',
        data: request.toJson(),
      );

      if (response.statusCode == 201) {
        return UserModel.fromJson(response.data);
      } else {
        throw Exception('Registration failed');
      }
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  Future<UserModel> getCurrentUser() async {
    try {
      final response = await _apiClient.dio.get(
        '${AppConstants.authEndpoint}/me',
      );

      if (response.statusCode == 200) {
        return UserModel.fromJson(response.data);
      } else {
        throw Exception('Failed to get user info');
      }
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  Future<void> logout() async {
    await _apiClient.clearTokens();
  }

  Future<bool> isLoggedIn() async {
    final token = await _storage.read(key: AppConstants.accessTokenKey);
    return token != null && token.isNotEmpty;
  }

  Exception _handleError(DioException e) {
    if (e.response != null) {
      final message = e.response?.data['detail'] ?? 'An error occurred';
      return Exception(message);
    }
    return Exception('Network error: ${e.message}');
  }
}
```

**File: `lib/data/services/vehicle_service.dart`**

```dart
import 'package:dio/dio.dart';
import '../../core/constants/app_constants.dart';
import '../models/vehicle_model.dart';
import 'api_client.dart';

class VehicleService {
  final ApiClient _apiClient = ApiClient();

  Future<List<VehicleModel>> getVehicles({int page = 1, int pageSize = 10}) async {
    try {
      final response = await _apiClient.dio.get(
        AppConstants.vehiclesEndpoint,
        queryParameters: {
          'page': page,
          'page_size': pageSize,
        },
      );

      if (response.statusCode == 200) {
        final data = response.data['data']['items'] as List;
        return data.map((json) => VehicleModel.fromJson(json)).toList();
      }
      return [];
    } on DioException catch (e) {
      throw Exception('Failed to fetch vehicles: ${e.message}');
    }
  }

  Future<VehicleModel> getVehicleById(int id) async {
    try {
      final response = await _apiClient.dio.get(
        '${AppConstants.vehiclesEndpoint}/$id',
      );

      if (response.statusCode == 200) {
        return VehicleModel.fromJson(response.data);
      }
      throw Exception('Vehicle not found');
    } on DioException catch (e) {
      throw Exception('Failed to fetch vehicle: ${e.message}');
    }
  }

  Future<VehicleModel> createVehicle(Map<String, dynamic> vehicleData) async {
    try {
      final response = await _apiClient.dio.post(
        AppConstants.vehiclesEndpoint,
        data: vehicleData,
      );

      if (response.statusCode == 201) {
        return VehicleModel.fromJson(response.data);
      }
      throw Exception('Failed to create vehicle');
    } on DioException catch (e) {
      throw Exception('Failed to create vehicle: ${e.message}');
    }
  }

  Future<VehicleModel> updateVehicle(int id, Map<String, dynamic> vehicleData) async {
    try {
      final response = await _apiClient.dio.put(
        '${AppConstants.vehiclesEndpoint}/$id',
        data: vehicleData,
      );

      if (response.statusCode == 200) {
        return VehicleModel.fromJson(response.data);
      }
      throw Exception('Failed to update vehicle');
    } on DioException catch (e) {
      throw Exception('Failed to update vehicle: ${e.message}');
    }
  }

  Future<void> deleteVehicle(int id) async {
    try {
      final response = await _apiClient.dio.delete(
        '${AppConstants.vehiclesEndpoint}/$id',
      );

      if (response.statusCode != 200) {
        throw Exception('Failed to delete vehicle');
      }
    } on DioException catch (e) {
      throw Exception('Failed to delete vehicle: ${e.message}');
    }
  }
}
```

**File: `lib/data/services/service_record_service.dart`**

```dart
import 'package:dio/dio.dart';
import '../../core/constants/app_constants.dart';
import '../models/service_model.dart';
import 'api_client.dart';

class ServiceRecordService {
  final ApiClient _apiClient = ApiClient();

  Future<List<ServiceRecordModel>> getServiceRecords({
    int page = 1,
    int pageSize = 10,
    int? vehicleId,
    String? status,
  }) async {
    try {
      final queryParams = <String, dynamic>{
        'page': page,
        'page_size': pageSize,
      };

      if (vehicleId != null) queryParams['vehicle_id'] = vehicleId;
      if (status != null) queryParams['status_filter'] = status;

      final response = await _apiClient.dio.get(
        AppConstants.servicesEndpoint,
        queryParameters: queryParams,
      );

      if (response.statusCode == 200) {
        final data = response.data['data']['items'] as List;
        return data.map((json) => ServiceRecordModel.fromJson(json)).toList();
      }
      return [];
    } on DioException catch (e) {
      throw Exception('Failed to fetch service records: ${e.message}');
    }
  }

  Future<ServiceRecordModel> createServiceRecord(Map<String, dynamic> data) async {
    try {
      final response = await _apiClient.dio.post(
        AppConstants.servicesEndpoint,
        data: data,
      );

      if (response.statusCode == 201) {
        return ServiceRecordModel.fromJson(response.data);
      }
      throw Exception('Failed to create service record');
    } on DioException catch (e) {
      throw Exception('Failed to create service record: ${e.message}');
    }
  }

  Future<ServiceRecordModel> updateServiceRecord(
    int id,
    Map<String, dynamic> data,
  ) async {
    try {
      final response = await _apiClient.dio.put(
        '${AppConstants.servicesEndpoint}/$id',
        data: data,
      );

      if (response.statusCode == 200) {
        return ServiceRecordModel.fromJson(response.data);
      }
      throw Exception('Failed to update service record');
    } on DioException catch (e) {
      throw Exception('Failed to update service record: ${e.message}');
    }
  }

  Future<void> approveServiceRecord(int id, bool approved, {String? reason}) async {
    try {
      final response = await _apiClient.dio.post(
        '${AppConstants.servicesEndpoint}/$id/approve',
        data: {
          'approved': approved,
          'rejection_reason': reason,
        },
      );

      if (response.statusCode != 200) {
        throw Exception('Failed to approve service record');
      }
    } on DioException catch (e) {
      throw Exception('Failed to approve service record: ${e.message}');
    }
  }
}
```

---

## 6. State Management with Riverpod

**File: `lib/presentation/providers/auth_provider.dart`**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../data/models/user_model.dart';
import '../../data/models/auth_models.dart';
import '../../data/services/auth_service.dart';

final authServiceProvider = Provider<AuthService>((ref) => AuthService());

final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<UserModel?>>((ref) {
  return AuthNotifier(ref.watch(authServiceProvider));
});

class AuthNotifier extends StateNotifier<AsyncValue<UserModel?>> {
  final AuthService _authService;

  AuthNotifier(this._authService) : super(const AsyncValue.loading()) {
    _checkAuthStatus();
  }

  Future<void> _checkAuthStatus() async {
    try {
      final isLoggedIn = await _authService.isLoggedIn();
      if (isLoggedIn) {
        final user = await _authService.getCurrentUser();
        state = AsyncValue.data(user);
      } else {
        state = const AsyncValue.data(null);
      }
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
    }
  }

  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();
    try {
      final request = LoginRequest(email: email, password: password);
      await _authService.login(request);
      await _checkAuthStatus();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }

  Future<void> register({
    required String email,
    required String username,
    required String password,
    String? fullName,
    String? phoneNumber,
    String role = 'owner',
  }) async {
    state = const AsyncValue.loading();
    try {
      final request = RegisterRequest(
        email: email,
        username: username,
        password: password,
        fullName: fullName,
        phoneNumber: phoneNumber,
        role: role,
      );
      await _authService.register(request);
      await login(email, password);
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }

  Future<void> logout() async {
    state = const AsyncValue.loading();
    try {
      await _authService.logout();
      state = const AsyncValue.data(null);
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
    }
  }
}
```

**File: `lib/presentation/providers/vehicle_provider.dart`**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../data/models/vehicle_model.dart';
import '../../data/services/vehicle_service.dart';

final vehicleServiceProvider = Provider<VehicleService>((ref) => VehicleService());

final vehiclesProvider = StateNotifierProvider<VehicleNotifier, AsyncValue<List<VehicleModel>>>((ref) {
  return VehicleNotifier(ref.watch(vehicleServiceProvider));
});

class VehicleNotifier extends StateNotifier<AsyncValue<List<VehicleModel>>> {
  final VehicleService _vehicleService;

  VehicleNotifier(this._vehicleService) : super(const AsyncValue.loading()) {
    loadVehicles();
  }

  Future<void> loadVehicles() async {
    try {
      final vehicles = await _vehicleService.getVehicles();
      state = AsyncValue.data(vehicles);
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
    }
  }

  Future<void> addVehicle(Map<String, dynamic> vehicleData) async {
    try {
      await _vehicleService.createVehicle(vehicleData);
      await loadVehicles();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }

  Future<void> updateVehicle(int id, Map<String, dynamic> vehicleData) async {
    try {
      await _vehicleService.updateVehicle(id, vehicleData);
      await loadVehicles();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }

  Future<void> deleteVehicle(int id) async {
    try {
      await _vehicleService.deleteVehicle(id);
      await loadVehicles();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }
}
```

**File: `lib/presentation/providers/service_provider.dart`**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../data/models/service_model.dart';
import '../../data/services/service_record_service.dart';

final serviceRecordServiceProvider = Provider<ServiceRecordService>((ref) => ServiceRecordService());

final serviceRecordsProvider = StateNotifierProvider<ServiceRecordNotifier, AsyncValue<List<ServiceRecordModel>>>((ref) {
  return ServiceRecordNotifier(ref.watch(serviceRecordServiceProvider));
});

class ServiceRecordNotifier extends StateNotifier<AsyncValue<List<ServiceRecordModel>>> {
  final ServiceRecordService _service;

  ServiceRecordNotifier(this._service) : super(const AsyncValue.loading()) {
    loadServiceRecords();
  }

  Future<void> loadServiceRecords({int? vehicleId, String? status}) async {
    try {
      final records = await _service.getServiceRecords(
        vehicleId: vehicleId,
        status: status,
      );
      state = AsyncValue.data(records);
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
    }
  }

  Future<void> createServiceRecord(Map<String, dynamic> data) async {
    try {
      await _service.createServiceRecord(data);
      await loadServiceRecords();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }

  Future<void> approveServiceRecord(int id, bool approved, {String? reason}) async {
    try {
      await _service.approveServiceRecord(id, approved, reason: reason);
      await loadServiceRecords();
    } catch (e, stackTrace) {
      state = AsyncValue.error(e, stackTrace);
      rethrow;
    }
  }
}
```

---

## 7. Authentication Screens

**File: `lib/presentation/screens/auth/login_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../../core/constants/app_colors.dart';
import '../../../core/routes/app_routes.dart';
import '../../providers/auth_provider.dart';

class LoginScreen extends ConsumerStatefulWidget {
  const LoginScreen({super.key});

  @override
  ConsumerState<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends ConsumerState<LoginScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _obscurePassword = true;
  bool _isLoading = false;

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  Future<void> _handleLogin() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      await ref.read(authProvider.notifier).login(
            _emailController.text.trim(),
            _passwordController.text,
          );

      if (mounted) {
        Navigator.of(context).pushReplacementNamed(AppRoutes.home);
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text(e.toString().replaceAll('Exception: ', '')),
            backgroundColor: AppColors.error,
          ),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24.0),
          child: Form(
            key: _formKey,
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                const SizedBox(height: 60),
                
                // Logo and Title
                Icon(
                  Icons.directions_car_rounded,
                  size: 80,
                  color: AppColors.primary,
                ),
                const SizedBox(height: 16),
                Text(
                  'AutoCare Connect',
                  style: Theme.of(context).textTheme.headlineLarge,
                  textAlign: TextAlign.center,
                ),
                const SizedBox(height: 8),
                Text(
                  'Sign in to manage your vehicles',
                  style: Theme.of(context).textTheme.bodyMedium,
                  textAlign: TextAlign.center,
                ),
                
                const SizedBox(height: 48),
                
                // Email Field
                TextFormField(
                  controller: _emailController,
                  keyboardType: TextInputType.emailAddress,
                  decoration: const InputDecoration(
                    labelText: 'Email',
                    prefixIcon: Icon(Icons.email_outlined),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Please enter your email';
                    }
                    if (!value.contains('@')) {
                      return 'Please enter a valid email';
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
                    prefixIcon: const Icon(Icons.lock_outlined),
                    suffixIcon: IconButton(
                      icon: Icon(
                        _obscurePassword
                            ? Icons.visibility_outlined
                            : Icons.visibility_off_outlined,
                      ),
                      onPressed: () {
                        setState(() => _obscurePassword = !_obscurePassword);
                      },
                    ),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Please enter your password';
                    }
                    return null;
                  },
                ),
                
                const SizedBox(height: 8),
                
                // Forgot Password
                Align(
                  alignment: Alignment.centerRight,
                  child: TextButton(
                    onPressed: () {
                      Navigator.pushNamed(context, AppRoutes.forgotPassword);
                    },
                    child: const Text('Forgot Password?'),
                  ),
                ),
                
                const SizedBox(height: 24),
                
                // Login Button
                ElevatedButton(
                  onPressed: _isLoading ? null : _handleLogin,
                  child: _isLoading
                      ? const SizedBox(
                          height: 20,
                          width: 20,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Text('Sign In'),
                ),
                
                const SizedBox(height: 16),
                
                // Register Link
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    const Text("Don't have an account? "),
                    TextButton(
                      onPressed: () {
                        Navigator.pushNamed(context, AppRoutes.register);
                      },
                      child: const Text('Sign Up'),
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
}
```

**File: `lib/presentation/screens/auth/register_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../../core/constants/app_colors.dart';
import '../../providers/auth_provider.dart';

class RegisterScreen extends ConsumerStatefulWidget {
  const RegisterScreen({super.key});

  @override
  ConsumerState<RegisterScreen> createState() => _RegisterScreenState();
}

class _RegisterScreenState extends ConsumerState<RegisterScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _usernameController = TextEditingController();
  final _passwordController = TextEditingController();
  final _confirmPasswordController = TextEditingController();
  final _fullNameController = TextEditingController();
  final _phoneController = TextEditingController();
  String _selectedRole = 'owner';
  bool _isLoading = false;

  @override
  void dispose() {
    _emailController.dispose();
    _usernameController.dispose();
    _passwordController.dispose();
    _confirmPasswordController.dispose();
    _fullNameController.dispose();
    _phoneController.dispose();
    super.dispose();
  }

  Future<void> _handleRegister() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      await ref.read(authProvider.notifier).register(
            email: _emailController.text.trim(),
            username: _usernameController.text.trim(),
            password: _passwordController.text,
            fullName: _fullNameController.text.trim().isEmpty
                ? null
                : _fullNameController.text.trim(),
            phoneNumber: _phoneController.text.trim().isEmpty
                ? null
                : _phoneController.text.trim(),
            role: _selectedRole,
          );

      if (mounted) {
        Navigator.pop(context);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(
            content: Text('Registration successful! Please login.'),
            backgroundColor: AppColors.success,
          ),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text(e.toString().replaceAll('Exception: ', '')),
            backgroundColor: AppColors.error,
          ),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Create Account'),
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24.0),
          child: Form(
            key: _formKey,
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                // Email
                TextFormField(
                  controller: _emailController,
                  keyboardType: TextInputType.emailAddress,
                  decoration: const InputDecoration(
                    labelText: 'Email',
                    prefixIcon: Icon(Icons.email_outlined),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Please enter your email';
                    }
                    if (!value.contains('@')) {
                      return 'Please enter a valid email';
                    }
                    return null;
                  },
                ),
                
                const SizedBox(height: 16),
                
                // Username
                TextFormField(
                  controller: _usernameController,
                  decoration: const InputDecoration(
                    labelText: 'Username',
                    prefixIcon: Icon(Icons.person_outlined),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Please enter a username';
                    }
                    if (value.length < 3) {
                      return 'Username must be at least 3 characters';
                    }
                    return null;
                  },
                ),
                
                const SizedBox(height: 16),
                
                // Full Name (Optional)
                TextFormField(
                  controller: _fullNameController,
                  decoration: const InputDecoration(
                    labelText: 'Full Name (Optional)',
                    prefixIcon: Icon(Icons.badge_outlined),
                  ),
                ),
                
                const SizedBox(height: 16),
                
                // Phone (Optional)
                TextFormField(
                  controller: _phoneController,
                  keyboardType: TextInputType.phone,
                  decoration: const InputDecoration(
                    labelText: 'Phone Number (Optional)',
                    prefixIcon: Icon(Icons.phone_outlined),
                  ),
                ),
                
                const SizedBox(height: 16),
                
                // Role Selection
                DropdownButtonFormField<String>(
                  value: _selectedRole,
                  decoration: const InputDecoration(
                    labelText: 'Account Type',
                    prefixIcon: Icon(Icons.work_outline),
                  ),
                  items: const [
                    DropdownMenuItem(value: 'owner', child: Text('Vehicle Owner')),
                    DropdownMenuItem(value: 'mechanic', child: Text('Mechanic')),
                  ],
                  onChanged: (value) {
                    if (value != null) {
                      setState(() => _selectedRole = value);
                    }
                  },
                ),
                
                const SizedBox(height: 16),
                
                // Password
                TextFormField(
                  controller: _passwordController,
                  obscureText: true,
                  decoration: const InputDecoration(
                    labelText: 'Password',
                    prefixIcon: Icon(Icons.lock_outlined),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Please enter a password';
                    }
                    if (value.length < 8) {
                      return 'Password must be at least 8 characters';
                    }
                    return null;
                  },
                ),
                
                const SizedBox(height: 16),
                
                // Confirm Password
                TextFormField(
                  controller: _confirmPasswordController,
                  obscureText: true,
                  decoration: const InputDecoration(
                    labelText: 'Confirm Password',
                    prefixIcon: Icon(Icons.lock_outlined),
                  ),
                  validator: (value) {
                    if (value != _passwordController.text) {
                      return 'Passwords do not match';
                    }
                    return null;
                  },
                ),
                
                const SizedBox(height: 24),
                
                // Register Button
                ElevatedButton(
                  onPressed: _isLoading ? null : _handleRegister,
                  child: _isLoading
                      ? const SizedBox(
                          height: 20,
                          width: 20,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Text('Create Account'),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

---

Due to length constraints, I'll need to continue with the remaining screens in the next part. This covers:
- ✅ API Services (Dio client, auth, vehicle, service records)
- ✅ State Management (Riverpod providers)
- ✅ Authentication Screens (Login, Register)

Would you like me to continue with Part 6 covering:
- Vehicle list and detail screens
- Add/Edit vehicle screens
- Service record screens
- Home/Dashboard screens
- Main app entry point (main.dart)

Let me know and I'll create the continuation!