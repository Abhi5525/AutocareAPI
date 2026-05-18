# Complete Deployment Guide - Backend & Mobile App

## 📋 Table of Contents
1. [Backend Deployment](#backend-deployment)
2. [Database Hosting](#database-hosting)
3. [Mobile App Deployment](#mobile-app-deployment)
4. [CI/CD Pipeline](#cicd-pipeline)
5. [Monitoring & Logging](#monitoring--logging)
6. [Production Checklist](#production-checklist)

---

## 🚀 Backend Deployment

### Option 1: Railway (Recommended for Beginners)

**Why Railway?**
- ✅ Free tier available
- ✅ Easy setup
- ✅ Automatic deployments
- ✅ Built-in PostgreSQL
- ✅ Simple environment variables

#### Step-by-Step Deployment

**1. Prepare Your Repository**

```bash
# Ensure you have these files in backend root:
├── Procfile              # Process types
├── runtime.txt           # Python version
├── requirements.txt      # Dependencies
└── .railwayignore        # Files to ignore
```

**Procfile:**
```
web: uvicorn app.main:app --host 0.0.0.0 --port $PORT
worker: celery -A app.background.tasks worker --loglevel=info
```

**runtime.txt:**
```
python-3.11.7
```

**.railwayignore:**
```
__pycache__/
*.pyc
.env
venv/
tests/
.git/
```

**2. Create Railway Account**
- Visit [railway.app](https://railway.app)
- Sign up with GitHub
- Click "New Project"

**3. Deploy from GitHub**
- Connect your repository
- Select `backend` directory as root
- Railway auto-detects Python

**4. Configure Environment Variables**
In Railway dashboard → Variables:

```env
DATABASE_URL=postgresql://user:pass@db.railway.internal:5432/railway
SECRET_KEY=your-production-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REDIS_URL=redis://default:password@redis.railway.internal:6379
FCM_SERVER_KEY=your-fcm-key
CORS_ORIGINS=https://your-domain.com
DEBUG=False
```

**5. Add PostgreSQL Database**
- In Railway project, click "+ New"
- Select "Database" → "PostgreSQL"
- Copy the DATABASE_URL
- Add to environment variables

**6. Add Redis (Optional)**
- Click "+ New"
- Select "Redis"
- Copy REDIS_URL
- Add to environment variables

**7. Deploy!**
- Railway automatically builds and deploys
- Check logs in "Deployments" tab
- Get your public URL

**8. Run Migrations**
```bash
# Open Railway shell
railway run alembic upgrade head
```

---

### Option 2: Render

**Why Render?**
- ✅ Free tier for web services
- ✅ Managed PostgreSQL
- ✅ Automatic SSL
- ✅ Good performance

#### Deployment Steps

**1. Create render.yaml**

```yaml
services:
  - type: web
    name: autocare-api
    env: python
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: autocare-db
          property: connectionString
      - key: SECRET_KEY
        generateValue: true
      - key: PYTHON_VERSION
        value: 3.11.7

databases:
  - name: autocare-db
    databaseName: autocare
    user: autocare_user
```

**2. Push to GitHub**

**3. Deploy on Render**
- Visit [render.com](https://render.com)
- Click "New +" → "Blueprint"
- Connect GitHub repo
- Select `render.yaml`
- Click "Apply"

**4. Configure Environment**
Add remaining variables in Render dashboard.

**5. Run Migrations**
```bash
# Use Render's web console or SSH
alembic upgrade head
```

---

### Option 3: AWS Elastic Beanstalk (Production)

**Why AWS?**
- ✅ Full control
- ✅ Scalable
- ✅ Enterprise-grade
- ✅ Multiple regions

#### Deployment Steps

**1. Install AWS CLI & EB CLI**

```bash
pip install awsebcli
aws configure
```

**2. Initialize EB**

```bash
cd backend
eb init -p python-3.11 autocare-connect
```

**3. Create Environment**

```bash
eb create autocare-prod \
  --database.engine postgres \
  --database.instance db.t3.micro \
  --database.username autocare \
  --database.password your-password
```

**4. Configure Environment Variables**

```bash
eb setenv \
  SECRET_KEY=your-secret \
  ALGORITHM=HS256 \
  ACCESS_TOKEN_EXPIRE_MINUTES=30 \
  DEBUG=False
```

**5. Deploy**

```bash
eb deploy
```

**6. Run Migrations**

```bash
eb ssh
cd /opt/python/current/app
alembic upgrade head
exit
```

---

### Option 4: Docker + Any VPS

**Dockerfile:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Create uploads directory
RUN mkdir -p app/uploads/profiles \
    app/uploads/vehicles \
    app/uploads/services \
    app/uploads/qrcodes

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/autocare
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./app/uploads:/app/app/uploads
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: autocare
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    restart: unless-stopped

volumes:
  postgres_data:
```

**Deploy:**

```bash
docker-compose up -d
docker-compose exec api alembic upgrade head
```

---

## 🗄️ Database Hosting

### Option 1: Supabase (Recommended)

**Why Supabase?**
- ✅ Free tier (500MB)
- ✅ Managed PostgreSQL
- ✅ Auto backups
- ✅ Easy scaling

**Setup:**
1. Visit [supabase.com](https://supabase.com)
2. Create new project
3. Get connection string
4. Set as DATABASE_URL

**Connection String Format:**
```
postgresql://postgres:[PASSWORD]@db.[PROJECT].supabase.co:5432/postgres
```

### Option 2: Railway PostgreSQL

Already included if using Railway for backend.

### Option 3: AWS RDS

**For Production:**

```bash
# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier autocare-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password your-password \
  --allocated-storage 20 \
  --backup-retention-period 7
```

### Option 4: DigitalOcean Managed Database

- Visit DigitalOcean
- Create PostgreSQL cluster
- Get connection details
- Configure firewall rules

---

## 📱 Mobile App Deployment

### Android (Google Play Store)

#### Prerequisites

1. **Google Play Developer Account** ($25 one-time fee)
2. **Keystore for signing**
3. **App icons and screenshots**
4. **Privacy policy URL**

#### Step 1: Generate Signing Key

```bash
keytool -genkey -v \
  -keystore ~/upload-keystore.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias upload
```

Store this securely! You'll need it for all updates.

#### Step 2: Configure Signing

**android/key.properties:**
```properties
storePassword=your-store-password
keyPassword=your-key-password
keyAlias=upload
storeFile=/path/to/upload-keystore.jks
```

**android/app/build.gradle:**
```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    ...
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
```

#### Step 3: Update App Configuration

**pubspec.yaml:**
```yaml
version: 1.0.0+1  # version+build_number

flutter:
  assets:
    - assets/images/
    - assets/animations/
```

**android/app/src/main/AndroidManifest.xml:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.CAMERA"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>
    
    <application
        android:label="AutoCare Connect"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        ...
    </application>
</manifest>
```

#### Step 4: Build APK/AAB

```bash
# Clean build
flutter clean

# Get dependencies
flutter pub get

# Build App Bundle (recommended)
flutter build appbundle --release

# Or build APK
flutter build apk --release
```

Output: `build/app/outputs/bundle/release/app-release.aab`

#### Step 5: Test Before Upload

```bash
# Test on device
flutter run --release

# Or install APK
adb install build/app/outputs/flutter-apk/app-release.apk
```

#### Step 6: Create Play Store Listing

1. **Go to Google Play Console**
2. **Create App**
   - App name: AutoCare Connect
   - Default language: English
   - App or game: App
   - Free or paid: Free

3. **Store Listing**
   - Short description (80 chars)
   - Full description
   - App icon (512x512 PNG)
   - Feature graphic (1024x500)
   - Screenshots (phone, tablet)
   - Category: Auto & Vehicles

4. **Content Rating**
   - Complete questionnaire
   - Get rating

5. **Privacy Policy**
   - Host on GitHub Pages or similar
   - Provide URL

6. **Upload App**
   - Go to "Production" or "Internal Testing"
   - Upload AAB file
   - Fill release notes
   - Submit for review

#### Step 7: Release

- Review takes 1-7 days
- Once approved, app goes live
- Monitor crashes and reviews

---

### iOS (App Store)

#### Prerequisites

1. **Apple Developer Account** ($99/year)
2. **Mac with Xcode**
3. **Certificates and provisioning profiles**
4. **App icons and screenshots**

#### Step 1: Configure Xcode

**Open iOS project in Xcode:**
```bash
open ios/Runner.xcworkspace
```

**Configure Signing:**
1. Select Runner target
2. Go to "Signing & Capabilities"
3. Enable "Automatically manage signing"
4. Select your team

**Update Info:**
- Bundle Identifier: com.yourcompany.autocare
- Display Name: AutoCare Connect
- Version: 1.0.0
- Build: 1

#### Step 2: Add Permissions

**ios/Runner/Info.plist:**
```xml
<key>NSCameraUsageDescription</key>
<string>We need camera access to scan QR codes and take vehicle photos</string>

<key>NSPhotoLibraryUsageDescription</key>
<string>We need photo library access to upload vehicle images</string>

<key>NSLocationWhenInUseUsageDescription</key>
<string>We need location to tag service records</string>

<key>NSMicrophoneUsageDescription</key>
<string>We need microphone for voice service entry</string>
```

#### Step 3: Configure Firebase (for push notifications)

1. Download `GoogleService-Info.plist` from Firebase
2. Add to `ios/Runner`
3. Enable Push Notifications capability

#### Step 4: Build Archive

**In Xcode:**
1. Product → Archive
2. Wait for build to complete
3. Distribute App → App Store Connect
4. Upload

**Or via command line:**
```bash
flutter build ipa --release
```

#### Step 5: App Store Connect

1. **Go to [appstoreconnect.apple.com](https://appstoreconnect.apple.com)**
2. **Create New App**
   - Name: AutoCare Connect
   - Primary Language: English
   - Bundle ID: com.yourcompany.autocare
   - SKU: autocare-001

3. **App Information**
   - Category: Utilities
   - Subcategory: Vehicle Management
   - Content Rights: Yes

4. **Pricing and Availability**
   - Price: Free
   - Availability: All countries

5. **Prepare for Submission**
   - Version number: 1.0.0
   - Upload build from Xcode
   - Add screenshots (6.5", 5.5", 12.9")
   - Add description
   - Add keywords
   - Support URL
   - Privacy policy URL

6. **App Review Information**
   - Demo account credentials
   - Notes for reviewer
   - Contact info

7. **Submit for Review**

#### Step 6: Review Process

- Review takes 24-48 hours typically
- Address any rejection reasons
- Resubmit if needed
- Once approved, set release date

---

## 🔄 CI/CD Pipeline

### GitHub Actions for Backend

**.github/workflows/backend-ci.yml:**

```yaml
name: Backend CI/CD

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main]
    paths:
      - 'backend/**'

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_pass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          cd backend
          pip install -r requirements.txt
      
      - name: Run tests
        env:
          DATABASE_URL: postgresql://test_user:test_pass@localhost:5432/test_db
          REDIS_URL: redis://localhost:6379
          SECRET_KEY: test-secret-key
        run: |
          cd backend
          pytest tests/ -v --cov=app
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to Railway
        uses: railwayapp/cli-action@v2
        with:
          railwayToken: ${{ secrets.RAILWAY_TOKEN }}
          command: railway up
```

### GitHub Actions for Flutter

**.github/workflows/flutter-ci.yml:**

```yaml
name: Flutter CI/CD

on:
  push:
    branches: [main]
    paths:
      - 'autocare-mobile/**'
  pull_request:
    branches: [main]
    paths:
      - 'autocare-mobile/**'

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.19.0'
          channel: 'stable'
      
      - name: Install dependencies
        run: |
          cd autocare-mobile
          flutter pub get
      
      - name: Analyze code
        run: |
          cd autocare-mobile
          flutter analyze
      
      - name: Run tests
        run: |
          cd autocare-mobile
          flutter test
      
      - name: Build APK
        run: |
          cd autocare-mobile
          flutter build apk --release
      
      - name: Upload APK artifact
        uses: actions/upload-artifact@v3
        with:
          name: release-apk
          path: autocare-mobile/build/app/outputs/flutter-apk/app-release.apk

  deploy-android:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Flutter
        uses: subosito/flutter-action@v2
      
      - name: Decode keystore
        run: |
          echo "${{ secrets.ANDROID_KEYSTORE }}" | base64 --decode > android/app/upload-keystore.jks
      
      - name: Build AAB
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: |
          flutter build appbundle --release
      
      - name: Upload to Play Store
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.PLAY_STORE_SERVICE_ACCOUNT }}
          packageName: com.yourcompany.autocare
          releaseFiles: build/app/outputs/bundle/release/app-release.aab
          track: internal
```

---

## 📊 Monitoring & Logging

### Backend Monitoring

#### 1. Sentry for Error Tracking

**Install:**
```bash
pip install sentry-sdk
```

**Configure:**
```python
# app/main.py
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration

sentry_sdk.init(
    dsn="YOUR_SENTRY_DSN",
    integrations=[FastApiIntegration()],
    traces_sample_rate=1.0,
)
```

#### 2. Prometheus + Grafana

**docker-compose.monitoring.yml:**
```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
  
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

#### 3. Application Logs

```python
# app/core/logging_config.py
import logging
from pythonjsonlogger import jsonlogger

logger = logging.getLogger(__name__)
handler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
handler.setFormatter(formatter)
logger.addHandler(handler)
logger.setLevel(logging.INFO)
```

### Mobile Monitoring

#### 1. Firebase Crashlytics

**Add to pubspec.yaml:**
```yaml
dependencies:
  firebase_crashlytics: ^3.4.9
```

**Initialize:**
```dart
// lib/main.dart
import 'package:firebase_crashlytics/firebase_crashlytics.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  
  // Catch all errors
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
  
  runApp(MyApp());
}
```

#### 2. Firebase Analytics

```yaml
dependencies:
  firebase_analytics: ^10.8.0
```

**Track Events:**
```dart
FirebaseAnalytics.instance.logEvent(
  name: 'vehicle_added',
  parameters: {'vehicle_type': 'car'},
);
```

#### 3. Performance Monitoring

```yaml
dependencies:
  firebase_performance: ^0.9.3+9
```

---

## ✅ Production Checklist

### Backend

- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] Superadmin account created
- [ ] CORS configured for production domain
- [ ] HTTPS/SSL enabled
- [ ] Rate limiting implemented
- [ ] Error tracking (Sentry) configured
- [ ] Database backups scheduled
- [ ] Monitoring setup (Prometheus/Grafana)
- [ ] Logging centralized
- [ ] Load testing completed
- [ ] Security audit performed
- [ ] API documentation updated
- [ ] Health check endpoint working
- [ ] File storage configured (S3 or similar)

### Mobile App - Android

- [ ] Keystore generated and backed up
- [ ] App icon and splash screen ready
- [ ] Screenshots captured (all sizes)
- [ ] Privacy policy hosted
- [ ] Terms of service ready
- [ ] Play Store listing complete
- [ ] Content rating obtained
- [ ] Tested on multiple devices
- [ ] Crashlytics integrated
- [ ] Analytics events tracked
- [ ] Deep links configured
- [ ] Push notifications tested
- [ ] In-app purchases configured (if applicable)
- [ ] Accessibility checked
- [ ] Performance optimized

### Mobile App - iOS

- [ ] Apple Developer account active
- [ ] Certificates and profiles configured
- [ ] App icon set (all sizes)
- [ ] Launch screen designed
- [ ] Screenshots captured (all devices)
- [ ] Privacy policy URL ready
- [ ] App Store listing complete
- [ ] Keywords optimized
- [ ] Tested on real devices
- [ ] Push notifications working
- [ ] Background modes configured
- [ ] App Transport Security configured
- [ ] Bitcode enabled
- [ ] TestFlight beta testing done
- [ ] Review notes prepared

### General

- [ ] Domain name purchased (if needed)
- [ ] Email service configured
- [ ] SMS service configured (if needed)
- [ ] Payment gateway integrated (if needed)
- [ ] Backup strategy documented
- [ ] Disaster recovery plan ready
- [ ] Support channels established
- [ ] User documentation written
- [ ] FAQ prepared
- [ ] Marketing materials ready
- [ ] Social media accounts created
- [ ] Launch announcement planned

---

## 🔧 Post-Launch Tasks

### Week 1
- Monitor crash reports daily
- Respond to user reviews
- Fix critical bugs immediately
- Track user engagement metrics

### Month 1
- Analyze user feedback
- Plan first update
- Optimize based on analytics
- Address common support questions

### Ongoing
- Regular security updates
- Feature improvements
- Performance optimization
- User retention strategies

---

## 🆘 Troubleshooting

### Backend Issues

**Problem**: Database connection timeout
```bash
# Check database status
railway logs
# Or for AWS
aws rds describe-db-instances
```

**Problem**: High memory usage
```bash
# Check process memory
htop
# Optimize queries
# Add caching
```

**Problem**: Slow API responses
```python
# Enable query logging
SQLALCHEMY_ECHO=True
# Check slow queries
SELECT * FROM pg_stat_statements ORDER BY mean_time DESC LIMIT 10;
```

### Mobile Issues

**Problem**: App crashes on launch
```bash
# Check logs
adb logcat
# Or for iOS
xcrun simctl launch booted com.yourcompany.autocare
```

**Problem**: Push notifications not working
- Verify FCM token registration
- Check Firebase configuration
- Test with Firebase console

**Problem**: Build fails
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter build apk --release
```

---

## 📞 Support Resources

### Backend
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Railway Docs](https://docs.railway.app/)
- [Render Docs](https://render.com/docs)
- [AWS Docs](https://docs.aws.amazon.com/)

### Mobile
- [Flutter Deployment Docs](https://docs.flutter.dev/deployment)
- [Google Play Console Help](https://support.google.com/googleplay/android-developer)
- [App Store Connect Help](https://developer.apple.com/app-store-connect/)

### Monitoring
- [Sentry Docs](https://docs.sentry.io/)
- [Firebase Docs](https://firebase.google.com/docs)
- [Prometheus Docs](https://prometheus.io/docs/)

---

## 🎉 Launch Day Checklist

- [ ] Backend deployed and healthy
- [ ] Database accessible
- [ ] Mobile apps submitted to stores
- [ ] Monitoring dashboards active
- [ ] Support team ready
- [ ] Social media posts scheduled
- [ ] Email announcements sent
- [ ] Backup verified
- [ ] Rollback plan ready
- [ ] Team on standby for issues

**Good luck with your launch! 🚀**

---

**Last Updated**: 2026-04-26  
**Version**: 1.0
