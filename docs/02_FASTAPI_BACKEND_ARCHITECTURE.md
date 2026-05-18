# FastAPI Backend - Complete Implementation Guide with Full Code

## 📋 Table of Contents
1. [Environment Setup & Configuration](#environment-setup--configuration)
2. [Database Models - Complete Implementation](#database-models---complete-implementation)
3. [Authentication System - Full Code](#authentication-system---full-code)
4. [Vehicle Management - Complete CRUD](#vehicle-management---complete-crud)
5. [Service Records - Full Implementation](#service-records---full-implementation)
6. [Access Control System - Complete Code](#access-control-system---complete-code)
7. [Photo Upload System - Full Implementation](#photo-upload-system---full-implementation)
8. [QR Code Generation - Complete Code](#qr-code-generation---complete-code)
9. [Voice Processing - Full Implementation](#voice-processing---full-implementation)

---

## 🔧 Environment Setup & Configuration

### Step 1: Create Project Structure

```bash
mkdir -p backend/app/{core,models,schemas,routers,services,dependencies,utils,middleware,background}
mkdir -p backend/app/uploads/{profiles,vehicles,services}
touch backend/app/__init__.py
touch backend/app/core/__init__.py
touch backend/app/models/__init__.py
touch backend/app/schemas/__init__.py
touch backend/app/routers/__init__.py
touch backend/app/services/__init__.py
touch backend/app/dependencies/__init__.py
touch backend/app/utils/__init__.py
touch backend/app/middleware/__init__.py
touch backend/app/background/__init__.py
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
```

Install dependencies:
```bash
cd backend
pip install -r requirements.txt
```

### Step 3: Environment Configuration

Create `backend/.env`:

```env
# Database
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/autocare_connect

# JWT Secret
SECRET_KEY=your-super-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Application
APP_NAME=AutoCare Connect API
APP_VERSION=1.0.0
DEBUG=True
CORS_ORIGINS=http://localhost:3000,http://localhost:8080

# File Upload
MAX_FILE_SIZE=10485760  # 10MB
UPLOAD_DIR=./app/uploads

# Email (Optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# Redis (for Celery)
REDIS_URL=redis://localhost:6379/0
```

Create `backend/app/core/config.py` - **Complete Implementation**:

```python
"""
Application configuration using environment variables
"""
from pydantic_settings import BaseSettings
from typing import List
import os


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


# Create global settings instance
settings = Settings()
```

Create `backend/app/core/database.py` - **Complete Implementation**:

```python
"""
Async database connection and session management
"""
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

Create `backend/app/core/security.py` - **Complete Implementation**:

```python
"""
Security utilities for password hashing and JWT tokens
"""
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
    """
    Create JWT access token
    
    Args:
        data: Dictionary containing token payload
        expires_delta: Optional expiration time delta
    
    Returns:
        Encoded JWT token string
    """
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.now(timezone.utc) + expires_delta
    else:
        expire = datetime.now(timezone.utc) + timedelta(
            minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES
        )
    
    to_encode.update({"exp": expire, "type": "access"})
    encoded_jwt = jwt.encode(
        to_encode, 
        settings.SECRET_KEY, 
        algorithm=settings.ALGORITHM
    )
    return encoded_jwt


def create_refresh_token(data: dict) -> str:
    """
    Create JWT refresh token
    
    Args:
        data: Dictionary containing token payload
    
    Returns:
        Encoded JWT refresh token string
    """
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(
        days=settings.REFRESH_TOKEN_EXPIRE_DAYS
    )
    to_encode.update({"exp": expire, "type": "refresh"})
    encoded_jwt = jwt.encode(
        to_encode, 
        settings.SECRET_KEY, 
        algorithm=settings.ALGORITHM
    )
    return encoded_jwt


def decode_token(token: str) -> dict:
    """
    Decode and validate JWT token
    
    Args:
        token: JWT token string
    
    Returns:
        Decoded token payload
    
    Raises:
        JWTError: If token is invalid or expired
    """
    try:
        payload = jwt.decode(
            token, 
            settings.SECRET_KEY, 
            algorithms=[settings.ALGORITHM]
        )
        return payload
    except JWTError as e:
        raise JWTError(f"Invalid token: {str(e)}")
```

---

## 🗄️ Database Models - Complete Implementation

### User Model

Create `backend/app/models/user.py`:

```python
"""
User database model with role-based access control
"""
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
    
    # Primary key
    id = Column(Integer, primary_key=True, index=True)
    
    # Basic information
    email = Column(String(255), unique=True, index=True, nullable=False)
    username = Column(String(100), unique=True, index=True, nullable=False)
    full_name = Column(String(200), nullable=True)
    phone_number = Column(String(20), nullable=True)
    
    # Authentication
    hashed_password = Column(String(255), nullable=False)
    
    # Role and status
    role = Column(Enum(UserRole), default=UserRole.OWNER, nullable=False)
    is_active = Column(Boolean, default=True)
    is_verified = Column(Boolean, default=False)
    
    # Profile
    profile_picture = Column(String(500), nullable=True)
    bio = Column(String(1000), nullable=True)
    
    # Mechanic specific fields
    workshop_name = Column(String(255), nullable=True)
    workshop_address = Column(String(500), nullable=True)
    years_of_experience = Column(Integer, nullable=True)
    specialties = Column(String(500), nullable=True)  # Comma-separated
    is_approved = Column(Boolean, default=False)  # For mechanic approval
    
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

### Vehicle Model

Create `backend/app/models/vehicle.py`:

```python
"""
Vehicle database model with QR code support
"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Float, Boolean
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from app.core.database import Base


class Vehicle(Base):
    """Vehicle model representing user vehicles"""
    
    __tablename__ = "vehicles"
    
    # Primary key
    id = Column(Integer, primary_key=True, index=True)
    
    # Owner
    owner_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    
    # Vehicle identification
    vin = Column(String(17), unique=True, index=True, nullable=False)  # Vehicle Identification Number
    license_plate = Column(String(20), unique=True, index=True, nullable=False)
    
    # Vehicle details
    make = Column(String(100), nullable=False)  # e.g., Toyota, Honda
    model = Column(String(100), nullable=False)  # e.g., Camry, Civic
    year = Column(Integer, nullable=False)
    color = Column(String(50), nullable=True)
    mileage = Column(Float, nullable=True)  # Current odometer reading
    
    # Additional details
    engine_type = Column(String(100), nullable=True)  # e.g., Petrol, Diesel, Electric
    transmission = Column(String(50), nullable=True)  # e.g., Manual, Automatic
    fuel_type = Column(String(50), nullable=True)
    
    # QR Code
    qr_code_data = Column(String(500), nullable=True)  # QR code content/URL
    qr_code_image_path = Column(String(500), nullable=True)  # Path to QR image file
    
    # Photos
    primary_photo = Column(String(500), nullable=True)  # URL/path to primary photo
    
    # Status
    is_active = Column(Boolean, default=True)
    
    # Notes
    notes = Column(Text, nullable=True)
    
    # Timestamps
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

### Service Record Model

Create `backend/app/models/service.py`:

```python
"""
Service record database model for tracking vehicle maintenance
"""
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
    
    # Primary key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign keys
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    created_by_user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    mechanic_id = Column(Integer, ForeignKey("users.id"), nullable=True)
    
    # Service details
    service_type = Column(String(100), nullable=False)  # e.g., Oil Change, Brake Repair
    service_description = Column(Text, nullable=False)
    service_date = Column(DateTime, nullable=False)
    
    # Status
    status = Column(Enum(ServiceStatus), default=ServiceStatus.PENDING, nullable=False)
    
    # Costs
    estimated_cost = Column(Float, nullable=True)
    actual_cost = Column(Float, nullable=True)
    currency = Column(String(10), default="USD")
    
    # Parts used (stored as JSON)
    parts_used = Column(JSON, nullable=True)  # [{"name": "Oil Filter", "cost": 15.00, ...}]
    
    # Location
    service_location = Column(String(255), nullable=True)
    latitude = Column(Float, nullable=True)
    longitude = Column(Float, nullable=True)
    
    # Odometer reading at service time
    odometer_reading = Column(Float, nullable=True)
    
    # Voice recording
    voice_recording_path = Column(String(500), nullable=True)
    voice_transcription = Column(Text, nullable=True)
    
    # Photos
    before_photos = Column(JSON, nullable=True)  # Array of photo URLs
    after_photos = Column(JSON, nullable=True)   # Array of photo URLs
    
    # Approval
    approved_at = Column(DateTime, nullable=True)
    approved_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    rejection_reason = Column(Text, nullable=True)
    
    # Completion
    completed_at = Column(DateTime, nullable=True)
    completion_notes = Column(Text, nullable=True)
    
    # Warranty
    warranty_period_months = Column(Integer, nullable=True)
    warranty_expiry_date = Column(DateTime, nullable=True)
    
    # Timestamps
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

### Vehicle Access Request Model

Create `backend/app/models/vehicle_access.py`:

```python
"""
Vehicle access request model for sharing vehicle data with mechanics
"""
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
    
    # Primary key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign keys
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    requester_id = Column(Integer, ForeignKey("users.id"), nullable=False)  # Mechanic requesting access
    vehicle_owner_id = Column(Integer, ForeignKey("users.id"), nullable=False)  # Vehicle owner
    
    # Access details
    access_level = Column(Enum(AccessLevel), default=AccessLevel.VIEW_ONLY, nullable=False)
    status = Column(Enum(AccessRequestStatus), default=AccessRequestStatus.PENDING, nullable=False)
    
    # Request details
    reason = Column(Text, nullable=False)  # Why mechanic needs access
    requested_duration_days = Column(Integer, default=30)  # How long access is needed
    
    # Expiry
    expires_at = Column(DateTime, nullable=True)
    
    # Approval
    approved_at = Column(DateTime, nullable=True)
    rejection_reason = Column(Text, nullable=True)
    
    # Revocation
    revoked_at = Column(DateTime, nullable=True)
    revoked_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    
    # Timestamps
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

### Vehicle Photo Model

Create `backend/app/models/vehicle_photo.py`:

```python
"""
Vehicle photo metadata model
"""
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, Boolean
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from app.core.database import Base


class VehiclePhoto(Base):
    """Model for storing vehicle photo metadata"""
    
    __tablename__ = "vehicle_photos"
    
    # Primary key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign key
    vehicle_id = Column(Integer, ForeignKey("vehicles.id"), nullable=False)
    
    # Photo details
    photo_url = Column(String(500), nullable=False)  # URL or path to photo
    thumbnail_url = Column(String(500), nullable=True)  # URL to thumbnail
    
    # Metadata
    caption = Column(String(255), nullable=True)
    description = Column(Text, nullable=True)
    
    # Photo type
    photo_type = Column(String(50), nullable=True)  # e.g., exterior, interior, engine, damage
    
    # Upload info
    uploaded_by = Column(Integer, ForeignKey("users.id"), nullable=True)
    
    # Display order
    display_order = Column(Integer, default=0)
    
    # Status
    is_primary = Column(Boolean, default=False)
    is_active = Column(Boolean, default=True)
    
    # Timestamps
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

### Update Models __init__.py

Update `backend/app/models/__init__.py`:

```python
"""
Import all models to ensure they are registered with SQLAlchemy
"""
from app.models.user import User, UserRole
from app.models.vehicle import Vehicle
from app.models.service import ServiceRecord, ServiceStatus
from app.models.vehicle_access import VehicleAccessRequest, AccessRequestStatus, AccessLevel
from app.models.vehicle_photo import VehiclePhoto

# Export all models
__all__ = [
    "User",
    "UserRole",
    "Vehicle",
    "ServiceRecord",
    "ServiceStatus",
    "VehicleAccessRequest",
    "AccessRequestStatus",
    "AccessLevel",
    "VehiclePhoto"
]
```

---

## 🔐 Authentication System - Full Implementation

### Pydantic Schemas for Authentication

Create `backend/app/schemas/auth.py`:

```python
"""
Pydantic schemas for authentication endpoints
"""
from pydantic import BaseModel, EmailStr, Field, validator
from typing import Optional
from datetime import datetime


class UserRegister(BaseModel):
    """Schema for user registration"""
    email: EmailStr
    username: str = Field(..., min_length=3, max_length=100)
    password: str = Field(..., min_length=8)
    full_name: Optional[str] = None
    phone_number: Optional[str] = None
    role: Optional[str] = "owner"  # owner, mechanic, admin
    
    @validator('password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain at least one digit')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain at least one uppercase letter')
        return v


class UserLogin(BaseModel):
    """Schema for user login"""
    email: EmailStr
    password: str


class TokenResponse(BaseModel):
    """Schema for token response"""
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
    expires_in: int


class UserResponse(BaseModel):
    """Schema for user response"""
    id: int
    email: str
    username: str
    full_name: Optional[str] = None
    phone_number: Optional[str] = None
    role: str
    is_active: bool
    is_verified: bool
    profile_picture: Optional[str] = None
    
    class Config:
        from_attributes = True


class PasswordResetRequest(BaseModel):
    """Schema for password reset request"""
    email: EmailStr


class PasswordResetConfirm(BaseModel):
    """Schema for password reset confirmation"""
    token: str
    new_password: str = Field(..., min_length=8)
    
    @validator('new_password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain at least one digit')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain at least one uppercase letter')
        return v


class ChangePasswordRequest(BaseModel):
    """Schema for changing password"""
    current_password: str
    new_password: str = Field(..., min_length=8)
    
    @validator('new_password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain at least one digit')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain at least one uppercase letter')
        return v
```

### Authentication Router

Create `backend/app/routers/auth.py`:

```python
"""
Authentication API endpoints
"""
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from sqlalchemy.ext.asyncio import AsyncSession
from datetime import timedelta
from typing import Any

from app.core.database import get_db
from app.core.security import (
    verify_password,
    get_password_hash,
    create_access_token,
    create_refresh_token,
    decode_token
)
from app.core.config import settings
from app.models.user import User, UserRole
from app.schemas.auth import (
    UserRegister,
    UserLogin,
    TokenResponse,
    UserResponse,
    PasswordResetRequest,
    PasswordResetConfirm,
    ChangePasswordRequest
)
from app.utils.exceptions import AuthenticationError, ValidationError

router = APIRouter(prefix="/auth", tags=["Authentication"])

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")


@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def register_user(
    user_data: UserRegister,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Register a new user
    
    Args:
        user_data: User registration data
        db: Database session
    
    Returns:
        Created user object
    
    Raises:
        HTTPException: If email or username already exists
    """
    from sqlalchemy import select
    
    # Check if email already exists
    result = await db.execute(select(User).where(User.email == user_data.email))
    existing_user = result.scalar_one_or_none()
    if existing_user:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered"
        )
    
    # Check if username already exists
    result = await db.execute(select(User).where(User.username == user_data.username))
    existing_username = result.scalar_one_or_none()
    if existing_username:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Username already taken"
        )
    
    # Validate role
    try:
        role = UserRole(user_data.role.lower())
    except ValueError:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid role. Must be 'owner', 'mechanic', or 'admin'"
        )
    
    # Create new user
    hashed_password = get_password_hash(user_data.password)
    new_user = User(
        email=user_data.email,
        username=user_data.username,
        hashed_password=hashed_password,
        full_name=user_data.full_name,
        phone_number=user_data.phone_number,
        role=role,
        is_active=True,
        is_verified=False
    )
    
    db.add(new_user)
    await db.commit()
    await db.refresh(new_user)
    
    return new_user


@router.post("/login", response_model=TokenResponse)
async def login(
    form_data: OAuth2PasswordRequestForm = Depends(),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Login and get access token
    
    Args:
        form_data: Login credentials
        db: Database session
    
    Returns:
        Access and refresh tokens
    
    Raises:
        HTTPException: If credentials are invalid
    """
    from sqlalchemy import select
    
    # Find user by email
    result = await db.execute(select(User).where(User.email == form_data.username))
    user = result.scalar_one_or_none()
    
    if not user or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect email or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    if not user.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="User account is deactivated"
        )
    
    # Create tokens
    access_token_expires = timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    access_token = create_access_token(
        data={"sub": str(user.id), "role": user.role.value},
        expires_delta=access_token_expires
    )
    refresh_token = create_refresh_token(data={"sub": str(user.id)})
    
    return TokenResponse(
        access_token=access_token,
        refresh_token=refresh_token,
        token_type="bearer",
        expires_in=settings.ACCESS_TOKEN_EXPIRE_MINUTES * 60
    )


@router.post("/refresh", response_model=TokenResponse)
async def refresh_token(
    refresh_token: str,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Refresh access token using refresh token
    
    Args:
        refresh_token: Valid refresh token
        db: Database session
    
    Returns:
        New access and refresh tokens
    """
    from sqlalchemy import select
    
    try:
        payload = decode_token(refresh_token)
        
        # Verify it's a refresh token
        if payload.get("type") != "refresh":
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token type"
            )
        
        user_id = int(payload.get("sub"))
        
        # Get user
        result = await db.execute(select(User).where(User.id == user_id))
        user = result.scalar_one_or_none()
        
        if not user or not user.is_active:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="User not found or inactive"
            )
        
        # Create new tokens
        access_token_expires = timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
        new_access_token = create_access_token(
            data={"sub": str(user.id), "role": user.role.value},
            expires_delta=access_token_expires
        )
        new_refresh_token = create_refresh_token(data={"sub": str(user.id)})
        
        return TokenResponse(
            access_token=new_access_token,
            refresh_token=new_refresh_token,
            token_type="bearer",
            expires_in=settings.ACCESS_TOKEN_EXPIRE_MINUTES * 60
        )
    
    except Exception:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired refresh token"
        )


@router.get("/me", response_model=UserResponse)
async def get_current_user_info(
    current_user: User = Depends(lambda: None),  # Will be replaced with actual dependency
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Get current authenticated user information
    
    Args:
        current_user: Currently authenticated user
        db: Database session
    
    Returns:
        User information
    """
    return current_user


@router.post("/logout")
async def logout():
    """
    Logout endpoint (client should discard tokens)
    
    Note: JWT tokens are stateless, so we can't invalidate them server-side
    without implementing a token blacklist. Client should discard tokens.
    """
    return {"message": "Successfully logged out. Please discard your tokens."}


@router.post("/forgot-password")
async def forgot_password(
    reset_request: PasswordResetRequest,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Request password reset email
    
    Args:
        reset_request: Email address
        db: Database session
    
    Returns:
        Success message
    """
    from sqlalchemy import select
    import secrets
    from datetime import datetime, timedelta, timezone
    
    result = await db.execute(select(User).where(User.email == reset_request.email))
    user = result.scalar_one_or_none()
    
    if not user:
        # Don't reveal if email exists or not for security
        return {"message": "If the email exists, a reset link has been sent"}
    
    # Generate reset token
    reset_token = secrets.token_urlsafe(32)
    reset_expires = datetime.now(timezone.utc) + timedelta(hours=1)
    
    user.reset_password_token = reset_token
    user.reset_password_expires = reset_expires
    
    await db.commit()
    
    # TODO: Send email with reset link
    # For now, just return success
    return {"message": "If the email exists, a reset link has been sent"}


@router.post("/reset-password")
async def reset_password(
    reset_confirm: PasswordResetConfirm,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Reset password using token
    
    Args:
        reset_confirm: Token and new password
        db: Database session
    
    Returns:
        Success message
    """
    from sqlalchemy import select
    from datetime import datetime, timezone
    
    result = await db.execute(
        select(User).where(User.reset_password_token == reset_confirm.token)
    )
    user = result.scalar_one_or_none()
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid or expired reset token"
        )
    
    # Check if token is expired
    if user.reset_password_expires and user.reset_password_expires < datetime.now(timezone.utc):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Reset token has expired"
        )
    
    # Update password
    user.hashed_password = get_password_hash(reset_confirm.new_password)
    user.reset_password_token = None
    user.reset_password_expires = None
    
    await db.commit()
    
    return {"message": "Password has been reset successfully"}


@router.post("/change-password")
async def change_password(
    password_change: ChangePasswordRequest,
    current_user: User = Depends(lambda: None),  # Will be replaced with actual dependency
    db: AsyncSession = Depends(get_db)
) -> Any:
    """
    Change password for authenticated user
    
    Args:
        password_change: Current and new password
        current_user: Currently authenticated user
        db: Database session
    
    Returns:
        Success message
    """
    # Verify current password
    if not verify_password(password_change.current_password, current_user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Current password is incorrect"
        )
    
    # Update password
    current_user.hashed_password = get_password_hash(password_change.new_password)
    await db.commit()
    
    return {"message": "Password changed successfully"}