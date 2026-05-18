# 🚀 Quick Start Guide - Begin Building Today

## ⚡ Get Started in 30 Minutes

This guide will help you set up the development environment and start building immediately.

---

## 📋 Prerequisites Checklist

Before starting, ensure you have:

- [ ] **Python 3.11+** installed
- [ ] **PostgreSQL 15+** installed and running
- [ ] **Redis 7+** installed (optional for v1)
- [ ] **Flutter 3.19+** installed
- [ ] **Git** installed
- [ ] **Code Editor** (VS Code recommended)
- [ ] **Postman** or **Insomnia** for API testing

---

## 🛠️ Step 1: Backend Setup (15 minutes)

### 1.1 Clone Repository

```bash
# Navigate to your project directory
cd "C:\Users\DELL\Desktop\AutoCare Connect Project"

# Create backend folder
mkdir autocare-backend
cd autocare-backend
```

### 1.2 Initialize Python Environment

```bash
# Create virtual environment
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Verify activation (you should see "venv" in prompt)
```

### 1.3 Create Project Structure

Create these folders:

```bash
mkdir app
mkdir app\core
mkdir app\models
mkdir app\schemas
mkdir app\routers
mkdir app\services
mkdir app\dependencies
mkdir app\utils
mkdir app\middleware
mkdir app\background
mkdir app\uploads
mkdir tests
mkdir alembic
```

### 1.4 Install Dependencies

Create `requirements.txt`:

```txt
fastapi==0.109.0
uvicorn[standard]==0.27.0
python-multipart==0.0.6
sqlalchemy==2.0.25
asyncpg==0.29.0
alembic==1.13.1
passlib[bcrypt]==1.7.4
python-jose[cryptography]==3.3.0
pydantic==2.5.3
pydantic-settings==2.1.0
email-validator==2.1.0
Pillow==10.2.0
qrcode[pil]==7.4.2
httpx==0.26.0
aiofiles==23.2.1
python-dotenv==1.0.0
pytest==7.4.4
pytest-asyncio==0.23.3
```

Install:

```bash
pip install -r requirements.txt
```

### 1.5 Create Environment File

Create `.env`:

```env
# Application
APP_NAME=AutoCare Connect API
DEBUG=True
SECRET_KEY=dev-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Database
DATABASE_URL=postgresql+asyncpg://postgres:your_password@localhost:5432/autocare_db

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8080

# File Upload
UPLOAD_DIR=./app/uploads
MAX_UPLOAD_SIZE=10485760
```

### 1.6 Create Database

```bash
# Open PostgreSQL command line
psql -U postgres

# Create database
CREATE DATABASE autocare_db;

# Exit
\q
```

### 1.7 Create Basic App Structure

Create `app/__init__.py` (empty file)

Create `app/core/__init__.py` (empty file)

Create `app/core/config.py`:

```python
from pydantic_settings import BaseSettings
from typing import List

class Settings(BaseSettings):
    APP_NAME: str = "AutoCare Connect API"
    DEBUG: bool = True
    SECRET_KEY: str = "dev-secret-key"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    
    DATABASE_URL: str
    
    ALLOWED_ORIGINS: List[str] = ["*"]
    
    UPLOAD_DIR: str = "./app/uploads"
    MAX_UPLOAD_SIZE: int = 10485760
    
    class Config:
        env_file = ".env"

settings = Settings()
```

Create `app/core/database.py`:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import declarative_base
from typing import AsyncGenerator
from .config import settings

engine = create_async_engine(
    settings.DATABASE_URL,
    echo=settings.DEBUG,
    pool_pre_ping=True,
)

async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autocommit=False,
    autoflush=False,
)

Base = declarative_base()

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()

async def create_db_and_tables():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
```

Create `app/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from datetime import datetime
from app.core.database import create_db_and_tables
from app.core.config import settings

app = FastAPI(
    title=settings.APP_NAME,
    version="1.0.0",
    docs_url="/docs",
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.on_event("startup")
async def startup():
    await create_db_and_tables()
    print("✅ Database ready")
    print(f"🚀 API: http://localhost:8000")
    print(f"📚 Docs: http://localhost:8000/docs")

@app.get("/")
def root():
    return {
        "message": "AutoCare Connect API",
        "status": "running",
        "timestamp": datetime.now().isoformat()
    }

@app.get("/health")
def health():
    return {"status": "healthy"}
```

### 1.8 Run the Server

```bash
uvicorn app.main:app --reload
```

Visit: http://localhost:8000/docs

You should see the Swagger UI! ✅

---

## 📱 Step 2: Flutter Setup (15 minutes)

### 2.1 Create Flutter Project

```bash
# Navigate to project directory
cd "C:\Users\DELL\Desktop\AutoCare Connect Project"

# Create Flutter project
flutter create autocare_mobile

# Enter project
cd autocare_mobile
```

### 2.2 Add Dependencies

Open `pubspec.yaml` and add:

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.9
  
  # Navigation
  go_router: ^13.0.0
  
  # HTTP Client
  dio: ^5.4.0
  
  # Local Storage
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  flutter_secure_storage: ^9.0.0
  
  # Image Handling
  image_picker: ^1.0.5
  cached_network_image: ^3.3.1
  
  # QR Code
  mobile_scanner: ^3.5.5
  qr_flutter: ^4.1.0
  
  # Utilities
  intl: ^0.19.0
  connectivity_plus: ^5.0.2
  
  # UI
  flutter_svg: ^2.0.9
  shimmer: ^3.0.0
```

Run:

```bash
flutter pub get
```

### 2.3 Create Folder Structure

```bash
# Inside lib/ folder, create:
mkdir lib\core
mkdir lib\core\constants
mkdir lib\core\themes
mkdir lib\core\routes

mkdir lib\data
mkdir lib\data\models
mkdir lib\data\repositories
mkdir lib\data\services

mkdir lib\domain
mkdir lib\domain\entities
mkdir lib\domain\usecases

mkdir lib\presentation
mkdir lib\presentation\screens
mkdir lib\presentation\widgets
mkdir lib\presentation\providers
```

### 2.4 Create Basic App Structure

Create `lib/core/constants/api_endpoints.dart`:

```dart
class ApiEndpoints {
  static const String baseUrl = 'http://10.0.2.2:8000'; // Android emulator
  // For iOS simulator: http://localhost:8000
  // For physical device: http://YOUR_IP:8000
  
  // Auth
  static const String login = '$baseUrl/api/auth/login';
  static const String register = '$baseUrl/api/auth/register';
  
  // Vehicles
  static const String vehicles = '$baseUrl/api/vehicles';
  
  // Services
  static const String services = '$baseUrl/api/services';
}
```

Create `lib/core/themes/app_theme.dart`:

```dart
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
    );
  }
}
```

Create `lib/presentation/screens/home/home_screen.dart`:

```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('AutoCare Connect'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(Icons.directions_car, size: 100, color: Colors.blue),
            SizedBox(height: 20),
            Text(
              'Welcome to AutoCare Connect',
              style: Theme.of(context).textTheme.headlineSmall,
            ),
            SizedBox(height: 10),
            Text('Your vehicle management companion'),
          ],
        ),
      ),
    );
  }
}
```

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'core/themes/app_theme.dart';
import 'presentation/screens/home/home_screen.dart';

void main() {
  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'AutoCare Connect',
      theme: AppTheme.lightTheme,
      home: HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}
```

### 2.5 Run the App

```bash
# For Android emulator
flutter run

# For iOS simulator (Mac only)
flutter run -d ios

# For Chrome (web testing)
flutter run -d chrome
```

You should see a basic home screen! ✅

---

## ✅ Verification Checklist

After completing setup:

### Backend
- [ ] Server running on http://localhost:8000
- [ ] Swagger UI accessible at /docs
- [ ] Health endpoint returns {"status": "healthy"}
- [ ] Database tables created
- [ ] No errors in console

### Mobile
- [ ] Flutter app compiles without errors
- [ ] App launches on emulator/device
- [ ] Home screen displays correctly
- [ ] No red error screens
- [ ] Hot reload works

---

## 🎯 Next Steps (Week 1 Tasks)

Now that you're set up, here's what to build first:

### Day 1-2: Database Models
1. Read `03_DATABASE_SCHEMA_AND_MODELS.md`
2. Create User model
3. Create Vehicle model
4. Run migrations

### Day 3-4: Authentication
1. Create auth schemas
2. Implement JWT tokens
3. Build register endpoint
4. Build login endpoint
5. Test with Postman

### Day 5-7: Vehicle CRUD
1. Create vehicle schemas
2. Build create vehicle endpoint
3. Build list vehicles endpoint
4. Build get vehicle endpoint
5. Test all endpoints

---

## 📚 Essential Reading Order

1. **Today**: This quick start guide ✅
2. **Tomorrow**: `01_PROJECT_ANALYSIS_AND_OVERVIEW.md`
3. **Day 3**: `02_FASTAPI_BACKEND_ARCHITECTURE.md`
4. **Day 4**: `03_DATABASE_SCHEMA_AND_MODELS.md`
5. **Day 5**: Start coding!

---

## 🆘 Common Setup Issues

### Backend Issues

**Issue**: Can't connect to database
```bash
# Check if PostgreSQL is running
# Windows:
pg_ctl status
# Linux:
systemctl status postgresql

# Start if needed
# Windows: Start service from Services app
# Linux:
sudo systemctl start postgresql
```

**Issue**: Import errors
```bash
# Make sure you're in the right directory
cd autocare-backend

# Check Python path
echo $PYTHONPATH

# Set if needed
export PYTHONPATH=$PYTHONPATH:$(pwd)
```

### Flutter Issues

**Issue**: Package conflicts
```bash
flutter clean
flutter pub get
```

**Issue**: Can't connect to backend
```dart
// For Android emulator, use:
static const String baseUrl = 'http://10.0.2.2:8000';

// For iOS simulator:
static const String baseUrl = 'http://localhost:8000';

// For physical device, use your computer's IP:
static const String baseUrl = 'http://192.168.1.XXX:8000';
```

---

## 💡 Pro Tips

1. **Commit Early, Commit Often**: Use git from day 1
2. **Test Each Endpoint**: Don't build everything before testing
3. **Read Error Messages**: They usually tell you exactly what's wrong
4. **Use the Docs**: Swagger UI is your friend
5. **Start Simple**: Get basic CRUD working before adding features
6. **Backup Your Work**: Use GitHub or similar
7. **Take Breaks**: Fresh eyes catch more bugs
8. **Ask Questions**: Communities are helpful

---

## 🎉 You're Ready!

You now have:
- ✅ Backend server running
- ✅ Database configured
- ✅ Flutter app running
- ✅ Development environment ready
- ✅ Roadmap to follow

**Time to start building! 🚀**

---

## 📞 Need Help?

- Check the comprehensive guides in `/MOBILE_APP_REBUILD_GUIDE/`
- Review code examples in each guide
- Search online for specific errors
- Ask in FastAPI/Flutter communities

**Good luck! You've got this! 💪**

---

**Last Updated**: 2026-04-26  
**Estimated Setup Time**: 30 minutes  
**Next**: Read `01_PROJECT_ANALYSIS_AND_OVERVIEW.md`
