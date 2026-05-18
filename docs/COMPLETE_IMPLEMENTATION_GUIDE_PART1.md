# AutoCare Connect - Complete Implementation Guide with Full Working Code

## 📚 Table of Contents

### Backend (FastAPI)
1. [Environment Setup & Configuration](#1-environment-setup--configuration)
2. [Database Models - Complete Code](#2-database-models---complete-code)
3. [Authentication System - Full Implementation](#3-authentication-system---full-implementation)
4. [Vehicle Management - Complete CRUD](#4-vehicle-management---complete-crud)
5. [Service Records - Full Implementation](#5-service-records---full-implementation)
6. [Access Control - Complete Code](#6-access-control---complete-code)
7. [Photo Upload System](#7-photo-upload-system)
8. [QR Code Generation](#8-qr-code-generation)
9. [Voice Processing](#9-voice-processing)
10. [Main Application Entry Point](#10-main-application-entry-point)

### Frontend (Flutter)
11. [Flutter Project Setup](#11-flutter-project-setup)
12. [Core Configuration](#12-core-configuration)
13. [Data Models](#13-data-models)
14. [API Services](#14-api-services)
15. [State Management](#15-state-management)
16. [Authentication Screens](#16-authentication-screens)
17. [Vehicle Screens](#17-vehicle-screens)
18. [Service Screens](#18-service-screens)
19. [Dashboard Screens](#19-dashboard-screens)

---

## 1. Environment Setup & Configuration

### Step 1: Create Directory Structure

```bash
# Backend structure
mkdir -p backend/app/{core,models,schemas,routers,services,dependencies,utils,middleware,background}
mkdir -p backend/app/uploads/{profiles,vehicles,services}
cd backend

# Create __init__.py files
touch app/__init__.py
touch app/core/__init__.py
touch app/models/__init__.py
touch app/schemas/__init__.py
touch app/routers/__init__.py
touch app/services/__init__.py
touch app/dependencies/__init__.py
touch app/utils/__init__.py
touch app/middleware/__init__.py
touch app/background/__init__.py
```

### Step 2: Install Dependencies

Create `backend/requirements.txt`:

```txt
fastapi==0.109.0
uvicorn[standard]==0.27.0
sqlalchemy==2.0.25
asyncpg==0.29.0
alembic==1.13.1
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
pillow==10.2.0
qrcode[pil]==7.4.2
speechrecognition==3.10.0
pydub==0.25.1
celery==5.3.6
redis==5.0.1
python-dotenv==1.0.0
email-validator==2.1.0
aiofiles==23.2.1
httpx==0.26.0
pytest==7.4.4
pytest-asyncio==0.23.3
pydantic-settings==2.1.0
```

Install:
```bash
pip install -r requirements.txt
```

### Step 3: Environment Variables

Create `backend/.env`:

```env
# Database
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/autocare_connect

# JWT
SECRET_KEY=your-super-secret-key-change-in-production-min-32-chars
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# App
APP_NAME=AutoCare Connect API
APP_VERSION=1.0.0
DEBUG=True
CORS_ORIGINS=http://localhost:3000,http://localhost:8080

# File Upload
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./app/uploads

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# Redis
REDIS_URL=redis://localhost:6379/0
```

### Step 4: Core Configuration Files

**File: `backend/app/core/config.py`**

```python
"""Application configuration using environment variables"""
from pydantic_settings import BaseSettings
from typing import List


class Settings(BaseSettings):
    """Application settings loaded from environment variables"""
    
    # Application
    APP_NAME: str = "AutoCare Connect API"
    APP_VERSION: str = "1.0.0"
    DEBUG: bool = True
    
    # Database
    DATABASE_URL: str = "postgresql+asyncpg://postgres:password@localhost:5432/autocare_connect"
    
    # JWT Authentication
    SECRET_KEY: str = "your-super-secret-key-change-in-production"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7
    
    # CORS
    CORS_ORIGINS: str = "http://localhost:3000,http://localhost:8080"
    
    @property
    def cors_origins_list(self) -> List[str]:
        """Convert comma-separated string to list"""
        return [origin.strip() for origin in self.CORS_ORIGINS.split(",")]
    
    # File Upload
    MAX_FILE_SIZE: int = 10485760  # 10MB
    UPLOAD_DIR: str = "./app/uploads"
    
    # Email Configuration
    SMTP_HOST: str = "smtp.gmail.com"
    SMTP_PORT: int = 587
    SMTP_USER: str = ""
    SMTP_PASSWORD: str = ""
    
    # Redis/Celery
    REDIS_URL: str = "redis://localhost:6379/0"
    
    class Config:
        env_file = ".env"
        case_sensitive = True


# Global settings instance
settings = Settings()
```

**File: `backend/app/core/database.py`**

```python
"""Async database connection and session management"""
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import declarative_base
from app.core.config import settings

# Create async engine
engine = create_async_engine(
    settings.DATABASE_URL,
    echo=settings.DEBUG,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20
)

# Create async session factory
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autocommit=False,
    autoflush=False
)

# Base class for models
Base = declarative_base()


async def get_db() -> AsyncSession:
    """
    Dependency that provides a database session
    Usage: db: AsyncSession = Depends(get_db)
    """
    async with async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()


async def init_db():
    """Initialize database tables"""
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


async def close_db():
    """Close database connections"""
    await engine.dispose()
```

**File: `backend/app/core/security.py`**

```python
"""Security utilities for password hashing and JWT tokens"""
from datetime import datetime, timedelta, timezone
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
from app.core.config import settings

# Password hashing context
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verify a password against its hash"""
    return pwd_context.verify(plain_password, hashed_password)


def get_password_hash(password: str) -> str:
    """Hash a password"""
    return pwd_context.hash(password)


def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    """Create JWT access token"""
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.now(timezone.utc) + expires_delta
    else:
        expire = datetime.now(timezone.utc) + timedelta(
            minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES
        )
    
    to_encode.update({"exp": expire, "type": "access"})
    encoded_jwt = jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
    return encoded_jwt


def create_refresh_token(data: dict) -> str:
    """Create JWT refresh token"""
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS)
    to_encode.update({"exp": expire, "type": "refresh"})
    encoded_jwt = jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
    return encoded_jwt


def decode_token(token: str) -> dict:
    """Decode and validate JWT token"""
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
        return payload
    except JWTError as e:
        raise JWTError(f"Invalid token: {str(e)}")
```

---

## 2. Database Models - Complete Code

**File: `backend/app/models/user.py`**

```python
"""User database model with role-based access control"""
from sqlalchemy import Column, Integer, String, Boolean, DateTime, Enum
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
import enum
from app.core.database import Base


class UserRole(str, enum.Enum):
    """User roles in the system"""
    OWNER = "owner"
    MECHANIC = "mechanic"
    ADMIN = "admin"


class User(Base):
    """User model representing system users"""
    
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String(255), unique=True, index=True, nullable=False)
    username = Column(String(100), unique=True, index=True, nullable=False)
    full_name = Column(String(200), nullable=True)
    phone_number = Column(String(20), nullable=True)
    hashed_password = Column(String(255), nullable=False)
    role = Column(Enum(UserRole), default=UserRole.OWNER, nullable=False)
    is_active = Column(Boolean, default=True)
    is_verified = Column(Boolean, default=False)
    profile_picture = Column(String(500), nullable=True)
    bio = Column(String(1000), nullable=True)
    
    # Mechanic specific fields
    workshop_name = Column(String(255), nullable=True)
    workshop_address = Column(String(500), nullable=True)
    years_of_experience = Column(Integer, nullable=True)
    specialties = Column(String(500), nullable=True)
    is_approved = Column(Boolean, default=False)
    
    # Password reset
    reset_password_token = Column(String(255), nullable=True)
    reset_password_expires = Column(DateTime, nullable=True)
    
    # Timestamps
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    updated_at = Column(
        DateTime, 
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )
    
    # Relationships
    vehicles_owned = relationship("Vehicle", back_populates="owner", foreign_keys="Vehicle.owner_id")
    services_created = relationship("ServiceRecord", back_populates="created_by_user")
    access_requests_sent = relationship(
        "VehicleAccessRequest", 
        back_populates="requester",
        foreign_keys="VehicleAccessRequest.requester_id"
    )
    access_requests_received = relationship(
        "VehicleAccessRequest",
        back_populates="vehicle_owner",
        foreign_keys="VehicleAccessRequest.vehicle_owner_id"
    )
    
    def __repr__(self):
        return f"<User(id={self.id}, email='{self.email}', role='{self.role}')>"
```

**File: `backend/app/models/vehicle.py`**

```python
"""Vehicle database model with QR code support"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Float, Boolean
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from app.core.database import Base


class Vehicle(Base):
    """Vehicle model representing user vehicles"""
    
    __tablename__ = "vehicles"
    
    id = Column(Integer, primary_key=True, index=True)
    owner_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    vin = Column(String(17), unique=True, index=True, nullable=False)
    license_plate = Column(String(20), unique=True, index=True, nullable=False)
    make = Column(String(100), nullable=False)
    model = Column(String(100), nullable=False)
    year = Column(Integer, nullable=False)
    color = Column(String(50), nullable=True)
    mileage = Column(Float, nullable=True)
    engine_type = Column(String(100), nullable=True)
    transmission = Column(String(50), nullable=True)
    fuel_type = Column(String(50), nullable=True)
    qr_code_data = Column(String(500), nullable=True)
    qr_code_image_path = Column(String(500), nullable=True)
    primary_photo = Column(String(500), nullable=True)
    is_active = Column(Boolean, default=True)
    notes = Column(Text, nullable=True)
    
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    updated_at = Column(
        DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )
    
    # Relationships
    owner = relationship("User", back_populates="vehicles_owned")
    service_records = relationship("ServiceRecord", back_populates="vehicle", cascade="all, delete-orphan")
    photos = relationship("VehiclePhoto", back_populates="vehicle", cascade="all, delete-orphan")
    access_requests = relationship(
        "VehicleAccessRequest",
        back_populates="vehicle",
        cascade="all, delete-orphan"
    )
    
    def __repr__(self):
        return f"<Vehicle(id={self.id}, vin='{self.vin}', make='{self.make}')>"
```

**File: `backend/app/models/service.py`**

```python
"""Service record database model for tracking vehicle maintenance"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Float, Boolean, JSON
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
import enum
from app.core.database import Base


class ServiceStatus(str, enum.Enum):
    """Service record status"""
    PENDING = "pending"
    APPROVED = "approved"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    REJECTED = "rejected"
    CANCELLED = "cancelled"


class ServiceRecord(Base):
    """Service record model for vehicle maintenance tracking"""
    
    __tablename__ = "service_records"
    
    id = Column(Integer, primary_key=True, index=True)
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    created_by_user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    mechanic_id = Column(Integer, ForeignKey("users.id"), nullable=True)
    
    service_type = Column(String(100), nullable=False)
    service_description = Column(Text, nullable=False)
    service_date = Column(DateTime, nullable=False)
    status = Column(Enum(ServiceStatus), default=ServiceStatus.PENDING, nullable=False)
    
    estimated_cost = Column(Float, nullable=True)
    actual_cost = Column(Float, nullable=True)
    currency = Column(String(10), default="USD")
    
    parts_used = Column(JSON, nullable=True)
    
    service_location = Column(String(255), nullable=True)
    latitude = Column(Float, nullable=True)
    longitude = Column(Float, nullable=True)
    
    odometer_reading = Column(Float, nullable=True)
    
    voice_recording_path = Column(String(500), nullable=True)
    voice_transcription = Column(Text, nullable=True)
    
    before_photos = Column(JSON, nullable=True)
    after_photos = Column(JSON, nullable=True)
    
    approved_at = Column(DateTime, nullable=True)
    approved_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    rejection_reason = Column(Text, nullable=True)
    
    completed_at = Column(DateTime, nullable=True)
    completion_notes = Column(Text, nullable=True)
    
    warranty_period_months = Column(Integer, nullable=True)
    warranty_expiry_date = Column(DateTime, nullable=True)
    
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    updated_at = Column(
        DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )
    
    # Relationships
    vehicle = relationship("Vehicle", back_populates="service_records")
    created_by_user = relationship("User", back_populates="services_created", foreign_keys=[created_by_user_id])
    mechanic = relationship("User", foreign_keys=[mechanic_id])
    approver = relationship("User", foreign_keys=[approved_by])
    
    def __repr__(self):
        return f"<ServiceRecord(id={self.id}, type='{self.service_type}', status='{self.status}')>"
```

**File: `backend/app/models/vehicle_access.py`**

```python
"""Vehicle access request model for sharing vehicle data with mechanics"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Boolean, Enum
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
import enum
from app.core.database import Base


class AccessRequestStatus(str, enum.Enum):
    """Access request status"""
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    EXPIRED = "expired"
    REVOKED = "revoked"


class AccessLevel(str, enum.Enum):
    """Access level permissions"""
    VIEW_ONLY = "view_only"
    FULL_ACCESS = "full_access"
    SERVICE_ONLY = "service_only"


class VehicleAccessRequest(Base):
    """Model for vehicle access requests from mechanics"""
    
    __tablename__ = "vehicle_access_requests"
    
    id = Column(Integer, primary_key=True, index=True)
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    requester_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    vehicle_owner_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    
    access_level = Column(Enum(AccessLevel), default=AccessLevel.VIEW_ONLY, nullable=False)
    status = Column(Enum(AccessRequestStatus), default=AccessRequestStatus.PENDING, nullable=False)
    
    reason = Column(Text, nullable=False)
    requested_duration_days = Column(Integer, default=30)
    
    expires_at = Column(DateTime, nullable=True)
    approved_at = Column(DateTime, nullable=True)
    rejection_reason = Column(Text, nullable=True)
    revoked_at = Column(DateTime, nullable=True)
    revoked_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    updated_at = Column(
        DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )
    
    # Relationships
    vehicle = relationship("Vehicle", back_populates="access_requests")
    requester = relationship("User", back_populates="access_requests_sent", foreign_keys=[requester_id])
    vehicle_owner = relationship("User", back_populates="access_requests_received", foreign_keys=[vehicle_owner_id])
    revoker = relationship("User", foreign_keys=[revoked_by])
    
    def __repr__(self):
        return f"<VehicleAccessRequest(id={self.id}, status='{self.status}')>"
```

**File: `backend/app/models/vehicle_photo.py`**

```python
"""Vehicle photo metadata model"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Boolean
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from app.core.database import Base


class VehiclePhoto(Base):
    """Model for storing vehicle photo metadata"""
    
    __tablename__ = "vehicle_photos"
    
    id = Column(Integer, primary_key=True, index=True)
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    
    photo_url = Column(String(500), nullable=False)
    thumbnail_url = Column(String(500), nullable=True)
    
    caption = Column(String(255), nullable=True)
    description = Column(Text, nullable=True)
    photo_type = Column(String(50), nullable=True)
    
    uploaded_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    display_order = Column(Integer, default=0)
    
    is_primary = Column(Boolean, default=False)
    is_active = Column(Boolean, default=True)
    
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    updated_at = Column(
        DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )
    
    # Relationships
    vehicle = relationship("Vehicle", back_populates="photos")
    uploader = relationship("User")
    
    def __repr__(self):
        return f"<VehiclePhoto(id={self.id}, url='{self.photo_url}')>"
```

**File: `backend/app/models/__init__.py`**

```python
"""Import all models to ensure they are registered with SQLAlchemy"""
from app.models.user import User, UserRole
from app.models.vehicle import Vehicle
from app.models.service import ServiceRecord, ServiceStatus
from app.models.vehicle_access import VehicleAccessRequest, AccessRequestStatus, AccessLevel
from app.models.vehicle_photo import VehiclePhoto

__all__ = [
    "User", "UserRole",
    "Vehicle",
    "ServiceRecord", "ServiceStatus",
    "VehicleAccessRequest", "AccessRequestStatus", "AccessLevel",
    "VehiclePhoto"
]
```

---

This is Part 1 of the complete implementation guide. Due to the extensive nature of this project, I'll need to create additional files for:

- **Part 2**: Authentication routers, schemas, and dependencies
- **Part 3**: Vehicle CRUD operations
- **Part 4**: Service records management
- **Part 5**: Photo upload, QR code, and voice processing
- **Part 6**: Flutter mobile app complete implementation

Would you like me to continue creating these additional implementation guide files with complete working code?