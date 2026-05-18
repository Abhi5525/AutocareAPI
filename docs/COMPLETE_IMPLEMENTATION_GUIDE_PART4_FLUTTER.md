# AutoCare Connect - Complete Flutter Mobile App Implementation (Part 4)

This is **Part 4** of the complete implementation guide, covering the Flutter mobile app. Make sure you've completed the backend setup ([Part 1-3](./COMPLETE_IMPLEMENTATION_GUIDE_PART1.md)) first.

---

## Table of Contents (Part 4)
1. [Flutter Project Setup](#1-flutter-project-setup)
2. [Project Structure & Dependencies](#2-project-structure--dependencies)
3. [Core Configuration](#3-core-configuration)
4. [Data Models](#4-data-models)
5. [API Services](#5-api-services)
6. [State Management (Riverpod)](#6-state-management-riverpod)
7. [Authentication Screens](#7-authentication-screens)
8. [Vehicle Screens](#8-vehicle-screens)
9. [Service Record Screens](#9-service-record-screens)
10. [Main App Entry Point](#10-main-app-entry-point)

---

## 1. Flutter Project Setup

### Create New Flutter Project

```bash
flutter create autocare_mobile
cd autocare_mobile
```

### Update `pubspec.yaml`

```yaml
name: autocare_mobile
description: AutoCare Connect - Vehicle Maintenance Tracking App
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.9
  riverpod_annotation: ^2.3.3
  
  # HTTP Client
  dio: ^5.4.0
  pretty_dio_logger: ^1.3.1
  
  # Local Storage
  shared_preferences: ^2.2.2
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  
  # Secure Storage
  flutter_secure_storage: ^9.0.0
  
  # UI Components
  cupertino_icons: ^1.0.6
  google_fonts: ^6.1.0
  flutter_svg: ^2.0.9
  cached_network_image: ^3.3.1
  image_picker: ^1.0.7
  
  # QR Code
  qr_flutter: ^4.1.0
  mobile_scanner: ^3.5.5
  
  # Location & Maps
  geolocator: ^10.1.0
  google_maps_flutter: ^2.5.3
  
  # Voice Recording
  record: ^5.0.4
  path_provider: ^2.1.2
  
  # Forms & Validation
  form_field_validator: ^1.1.0
  
  # Date/Time
  intl: ^0.19.0
  table_calendar: ^3.0.9
  
  # Utils
  uuid: ^4.3.3
  logger: ^2.0.2+1
  connectivity_plus: ^5.0.2

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  build_runner: ^2.4.8
  riverpod_generator: ^2.3.9
  hive_generator: ^2.0.1

flutter:
  uses-material-design: true
  
  assets:
    - assets/images/
    - assets/icons/
  
  fonts:
    - family: Poppins
      fonts:
        - asset: assets/fonts/Poppins-Regular.ttf
        - asset: assets/fonts/Poppins-Medium.ttf
          weight: 500
        - asset: assets/fonts/Poppins-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/Poppins-Bold.ttf
          weight: 700
```

Install dependencies:
```bash
flutter pub get
```

---

## 2. Project Structure & Dependencies

### Create Directory Structure

```bash
mkdir -p lib/{core,presentation,data,domain,config}
mkdir -p lib/core/{constants,themes,routes,utils,widgets}
mkdir -p lib/data/{models,repositories,services,local}
mkdir -p lib/domain/{entities,repositories,usecases}
mkdir -p lib/presentation/{screens,providers,widgets}
mkdir -p lib/presentation/screens/{auth,home,vehicles,services,profile,access}
mkdir -p assets/{images,icons,fonts}
```

---

## 3. Core Configuration

**File: `lib/core/constants/app_constants.dart`**

```dart
class AppConstants {
  // API Configuration
  static const String baseUrl = 'http://10.0.2.2:8000/api'; // Android emulator
  // static const String baseUrl = 'http://localhost:8000/api'; // iOS simulator
  
  // Endpoints
  static const String authEndpoint = '/auth';
  static const String vehiclesEndpoint = '/vehicles';
  static const String servicesEndpoint = '/services';
  static const String accessEndpoint = '/access';
  
  // Storage Keys
  static const String accessTokenKey = 'access_token';
  static const String refreshTokenKey = 'refresh_token';
  static const String userDataKey = 'user_data';
  
  // App Settings
  static const String appName = 'AutoCare Connect';
  static const int defaultPageSize = 10;
  
  // Validation
  static const int minPasswordLength = 8;
  static const int maxFileSize = 10 * 1024 * 1024; // 10MB
}
```

**File: `lib/core/constants/app_colors.dart`**

```dart
import 'package:flutter/material.dart';

class AppColors {
  // Primary Colors
  static const Color primary = Color(0xFF2563EB);
  static const Color primaryDark = Color(0xFF1E40AF);
  static const Color primaryLight = Color(0xFF60A5FA);
  
  // Secondary Colors
  static const Color secondary = Color(0xFF10B981);
  static const Color secondaryDark = Color(0xFF059669);
  
  // Background Colors
  static const Color background = Color(0xFFF8FAFC);
  static const Color surface = Colors.white;
  static const Color cardBackground = Color(0xFFF1F5F9);
  
  // Text Colors
  static const Color textPrimary = Color(0xFF1E293B);
  static const Color textSecondary = Color(0xFF64748B);
  static const Color textLight = Color(0xFF94A3B8);
  
  // Status Colors
  static const Color success = Color(0xFF10B981);
  static const Color warning = Color(0xFFF59E0B);
  static const Color error = Color(0xFFEF4444);
  static const Color info = Color(0xFF3B82F6);
  
  // Border Colors
  static const Color border = Color(0xFFE2E8F0);
  static const Color divider = Color(0xFFCBD5E1);
}
```

**File: `lib/core/themes/app_theme.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import '../constants/app_colors.dart';

class AppTheme {
  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,
      brightness: Brightness.light,
      
      // Color Scheme
      colorScheme: ColorScheme.light(
        primary: AppColors.primary,
        secondary: AppColors.secondary,
        surface: AppColors.surface,
        background: AppColors.background,
        error: AppColors.error,
      ),
      
      // Typography
      textTheme: GoogleFonts.poppinsTextTheme().copyWith(
        displayLarge: GoogleFonts.poppins(
          fontSize: 32,
          fontWeight: FontWeight.bold,
          color: AppColors.textPrimary,
        ),
        displayMedium: GoogleFonts.poppins(
          fontSize: 28,
          fontWeight: FontWeight.bold,
          color: AppColors.textPrimary,
        ),
        headlineLarge: GoogleFonts.poppins(
          fontSize: 24,
          fontWeight: FontWeight.w600,
          color: AppColors.textPrimary,
        ),
        titleLarge: GoogleFonts.poppins(
          fontSize: 20,
          fontWeight: FontWeight.w600,
          color: AppColors.textPrimary,
        ),
        bodyLarge: GoogleFonts.poppins(
          fontSize: 16,
          fontWeight: FontWeight.normal,
          color: AppColors.textPrimary,
        ),
        bodyMedium: GoogleFonts.poppins(
          fontSize: 14,
          fontWeight: FontWeight.normal,
          color: AppColors.textSecondary,
        ),
      ),
      
      // AppBar Theme
      appBarTheme: const AppBarTheme(
        backgroundColor: AppColors.primary,
        foregroundColor: Colors.white,
        elevation: 0,
        centerTitle: true,
      ),
      
      // Card Theme
      cardTheme: CardTheme(
        color: AppColors.surface,
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),
      
      // Input Decoration Theme
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        fillColor: AppColors.cardBackground,
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
          borderSide: const BorderSide(color: AppColors.border),
        ),
        enabledBorder: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
          borderSide: const BorderSide(color: AppColors.border),
        ),
        focusedBorder: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
          borderSide: const BorderSide(color: AppColors.primary, width: 2),
        ),
        errorBorder: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
          borderSide: const BorderSide(color: AppColors.error),
        ),
        contentPadding: const EdgeInsets.symmetric(
          horizontal: 16,
          vertical: 16,
        ),
      ),
      
      // Elevated Button Theme
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: AppColors.primary,
          foregroundColor: Colors.white,
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 16),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
          elevation: 2,
        ),
      ),
      
      // Bottom Navigation Bar Theme
      bottomNavigationBarTheme: const BottomNavigationBarThemeData(
        backgroundColor: AppColors.surface,
        selectedItemColor: AppColors.primary,
        unselectedItemColor: AppColors.textSecondary,
        type: BottomNavigationBarType.fixed,
        elevation: 8,
      ),
    );
  }
}
```

**File: `lib/core/routes/app_routes.dart`**

```dart
class AppRoutes {
  static const String splash = '/splash';
  static const String login = '/login';
  static const String register = '/register';
  static const String forgotPassword = '/forgot-password';
  static const String home = '/home';
  static const String vehicleList = '/vehicles';
  static const String vehicleDetail = '/vehicle-detail';
  static const String addVehicle = '/add-vehicle';
  static const String editVehicle = '/edit-vehicle';
  static const String serviceList = '/services';
  static const String serviceDetail = '/service-detail';
  static const String createService = '/create-service';
  static const String profile = '/profile';
  static const String accessRequests = '/access-requests';
}
```

---

## 4. Data Models

**File: `lib/data/models/user_model.dart`**

```dart
class UserModel {
  final int id;
  final String email;
  final String username;
  final String? fullName;
  final String? phoneNumber;
  final String role;
  final bool isActive;
  final bool isVerified;
  final String? profilePicture;
  
  UserModel({
    required this.id,
    required this.email,
    required this.username,
    this.fullName,
    this.phoneNumber,
    required this.role,
    required this.isActive,
    required this.isVerified,
    this.profilePicture,
  });
  
  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['id'],
      email: json['email'],
      username: json['username'],
      fullName: json['full_name'],
      phoneNumber: json['phone_number'],
      role: json['role'],
      isActive: json['is_active'],
      isVerified: json['is_verified'],
      profilePicture: json['profile_picture'],
    );
  }
  
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'email': email,
      'username': username,
      'full_name': fullName,
      'phone_number': phoneNumber,
      'role': role,
      'is_active': isActive,
      'is_verified': isVerified,
      'profile_picture': profilePicture,
    };
  }
  
  bool get isOwner => role == 'owner';
  bool get isMechanic => role == 'mechanic';
  bool get isAdmin => role == 'admin';
}
```

**File: `lib/data/models/vehicle_model.dart`**

```dart
import 'package:autocare_mobile/data/models/photo_model.dart';

class VehicleModel {
  final int id;
  final int ownerId;
  final String vin;
  final String licensePlate;
  final String make;
  final String model;
  final int year;
  final String? color;
  final double? mileage;
  final String? engineType;
  final String? transmission;
  final String? fuelType;
  final String? qrCodeData;
  final String? qrCodeImagePath;
  final String? primaryPhoto;
  final bool isActive;
  final String? notes;
  final DateTime createdAt;
  final DateTime updatedAt;
  final List<VehiclePhotoModel>? photos;
  
  VehicleModel({
    required this.id,
    required this.ownerId,
    required this.vin,
    required this.licensePlate,
    required this.make,
    required this.model,
    required this.year,
    this.color,
    this.mileage,
    this.engineType,
    this.transmission,
    this.fuelType,
    this.qrCodeData,
    this.qrCodeImagePath,
    this.primaryPhoto,
    required this.isActive,
    this.notes,
    required this.createdAt,
    required this.updatedAt,
    this.photos,
  });
  
  factory VehicleModel.fromJson(Map<String, dynamic> json) {
    return VehicleModel(
      id: json['id'],
      ownerId: json['owner_id'],
      vin: json['vin'],
      licensePlate: json['license_plate'],
      make: json['make'],
      model: json['model'],
      year: json['year'],
      color: json['color'],
      mileage: json['mileage']?.toDouble(),
      engineType: json['engine_type'],
      transmission: json['transmission'],
      fuelType: json['fuel_type'],
      qrCodeData: json['qr_code_data'],
      qrCodeImagePath: json['qr_code_image_path'],
      primaryPhoto: json['primary_photo'],
      isActive: json['is_active'],
      notes: json['notes'],
      createdAt: DateTime.parse(json['created_at']),
      updatedAt: DateTime.parse(json['updated_at']),
      photos: json['photos'] != null
          ? (json['photos'] as List).map((p) => VehiclePhotoModel.fromJson(p)).toList()
          : null,
    );
  }
  
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'owner_id': ownerId,
      'vin': vin,
      'license_plate': licensePlate,
      'make': make,
      'model': model,
      'year': year,
      'color': color,
      'mileage': mileage,
      'engine_type': engineType,
      'transmission': transmission,
      'fuel_type': fuelType,
      'qr_code_data': qrCodeData,
      'qr_code_image_path': qrCodeImagePath,
      'primary_photo': primaryPhoto,
      'is_active': isActive,
      'notes': notes,
      'created_at': createdAt.toIso8601String(),
      'updated_at': updatedAt.toIso8601String(),
    };
  }
  
  String get displayName => '$year $make $model';
}

class VehiclePhotoModel {
  final int id;
  final int vehicleId;
  final String photoUrl;
  final String? thumbnailUrl;
  final String? caption;
  final String? photoType;
  final int displayOrder;
  final bool isPrimary;
  final DateTime createdAt;
  
  VehiclePhotoModel({
    required this.id,
    required this.vehicleId,
    required this.photoUrl,
    this.thumbnailUrl,
    this.caption,
    this.photoType,
    required this.displayOrder,
    required this.isPrimary,
    required this.createdAt,
  });
  
  factory VehiclePhotoModel.fromJson(Map<String, dynamic> json) {
    return VehiclePhotoModel(
      id: json['id'],
      vehicleId: json['vehicle_id'],
      photoUrl: json['photo_url'],
      thumbnailUrl: json['thumbnail_url'],
      caption: json['caption'],
      photoType: json['photo_type'],
      displayOrder: json['display_order'],
      isPrimary: json['is_primary'],
      createdAt: DateTime.parse(json['created_at']),
    );
  }
}
```

**File: `lib/data/models/service_model.dart`**

```dart
class ServiceRecordModel {
  final int id;
  final int vehicleId;
  final int createdByUserId;
  final int? mechanicId;
  final String serviceType;
  final String serviceDescription;
  final DateTime serviceDate;
  final String status;
  final double? estimatedCost;
  final double? actualCost;
  final String currency;
  final List<Map<String, dynamic>>? partsUsed;
  final String? serviceLocation;
  final double? latitude;
  final double? longitude;
  final double? odometerReading;
  final String? voiceTranscription;
  final List<String>? beforePhotos;
  final List<String>? afterPhotos;
  final DateTime? approvedAt;
  final String? rejectionReason;
  final DateTime? completedAt;
  final String? completionNotes;
  final int? warrantyPeriodMonths;
  final DateTime? warrantyExpiryDate;
  final DateTime createdAt;
  final DateTime updatedAt;
  
  ServiceRecordModel({
    required this.id,
    required this.vehicleId,
    required this.createdByUserId,
    this.mechanicId,
    required this.serviceType,
    required this.serviceDescription,
    required this.serviceDate,
    required this.status,
    this.estimatedCost,
    this.actualCost,
    required this.currency,
    this.partsUsed,
    this.serviceLocation,
    this.latitude,
    this.longitude,
    this.odometerReading,
    this.voiceTranscription,
    this.beforePhotos,
    this.afterPhotos,
    this.approvedAt,
    this.rejectionReason,
    this.completedAt,
    this.completionNotes,
    this.warrantyPeriodMonths,
    this.warrantyExpiryDate,
    required this.createdAt,
    required this.updatedAt,
  });
  
  factory ServiceRecordModel.fromJson(Map<String, dynamic> json) {
    return ServiceRecordModel(
      id: json['id'],
      vehicleId: json['vehicle_id'],
      createdByUserId: json['created_by_user_id'],
      mechanicId: json['mechanic_id'],
      serviceType: json['service_type'],
      serviceDescription: json['service_description'],
      serviceDate: DateTime.parse(json['service_date']),
      status: json['status'],
      estimatedCost: json['estimated_cost']?.toDouble(),
      actualCost: json['actual_cost']?.toDouble(),
      currency: json['currency'],
      partsUsed: json['parts_used'] != null
          ? List<Map<String, dynamic>>.from(json['parts_used'])
          : null,
      serviceLocation: json['service_location'],
      latitude: json['latitude']?.toDouble(),
      longitude: json['longitude']?.toDouble(),
      odometerReading: json['odometer_reading']?.toDouble(),
      voiceTranscription: json['voice_transcription'],
      beforePhotos: json['before_photos'] != null
          ? List<String>.from(json['before_photos'])
          : null,
      afterPhotos: json['after_photos'] != null
          ? List<String>.from(json['after_photos'])
          : null,
      approvedAt: json['approved_at'] != null
          ? DateTime.parse(json['approved_at'])
          : null,
      rejectionReason: json['rejection_reason'],
      completedAt: json['completed_at'] != null
          ? DateTime.parse(json['completed_at'])
          : null,
      completionNotes: json['completion_notes'],
      warrantyPeriodMonths: json['warranty_period_months'],
      warrantyExpiryDate: json['warranty_expiry_date'] != null
          ? DateTime.parse(json['warranty_expiry_date'])
          : null,
      createdAt: DateTime.parse(json['created_at']),
      updatedAt: DateTime.parse(json['updated_at']),
    );
  }
  
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'vehicle_id': vehicleId,
      'created_by_user_id': createdByUserId,
      'mechanic_id': mechanicId,
      'service_type': serviceType,
      'service_description': serviceDescription,
      'service_date': serviceDate.toIso8601String(),
      'status': status,
      'estimated_cost': estimatedCost,
      'actual_cost': actualCost,
      'currency': currency,
      'parts_used': partsUsed,
      'service_location': serviceLocation,
      'latitude': latitude,
      'longitude': longitude,
      'odometer_reading': odometerReading,
      'voice_transcription': voiceTranscription,
      'before_photos': beforePhotos,
      'after_photos': afterPhotos,
      'approved_at': approvedAt?.toIso8601String(),
      'rejection_reason': rejectionReason,
      'completed_at': completedAt?.toIso8601String(),
      'completion_notes': completionNotes,
      'warranty_period_months': warrantyPeriodMonths,
      'warranty_expiry_date': warrantyExpiryDate?.toIso8601String(),
      'created_at': createdAt.toIso8601String(),
      'updated_at': updatedAt.toIso8601String(),
    };
  }
  
  bool get isPending => status == 'pending';
  bool get isApproved => status == 'approved';
  bool get isCompleted => status == 'completed';
  bool get isRejected => status == 'rejected';
}
```

**File: `lib/data/models/auth_models.dart`**

```dart
import 'package:autocare_mobile/data/models/user_model.dart';

class LoginRequest {
  final String email;
  final String password;
  
  LoginRequest({required this.email, required this.password});
  
  Map<String, dynamic> toFormFields() {
    return {
      'username': email,
      'password': password,
    };
  }
}

class RegisterRequest {
  final String email;
  final String username;
  final String password;
  final String? fullName;
  final String? phoneNumber;
  final String role;
  
  RegisterRequest({
    required this.email,
    required this.username,
    required this.password,
    this.fullName,
    this.phoneNumber,
    this.role = 'owner',
  });
  
  Map<String, dynamic> toJson() {
    return {
      'email': email,
      'username': username,
      'password': password,
      'full_name': fullName,
      'phone_number': phoneNumber,
      'role': role,
    };
  }
}

class AuthResponse {
  final String accessToken;
  final String refreshToken;
  final String tokenType;
  final int expiresIn;
  
  AuthResponse({
    required this.accessToken,
    required this.refreshToken,
    required this.tokenType,
    required this.expiresIn,
  });
  
  factory AuthResponse.fromJson(Map<String, dynamic> json) {
    return AuthResponse(
      accessToken: json['access_token'],
      refreshToken: json['refresh_token'],
      tokenType: json['token_type'],
      expiresIn: json['expires_in'],
    );
  }
}
```

---

Due to length constraints, I'll continue with the remaining parts in the next file. This covers the foundational setup for the Flutter app. 

Would you like me to continue with **Part 5** which will include:
- API Services (Dio client, auth service, vehicle service, service records service)
- State Management providers (Riverpod)
- Authentication screens (Login, Register, Forgot Password)
- Home/Dashboard screens
- Vehicle management screens
- Service record screens

Let me know and I'll create the continuation!