# AutoCare Connect - Complete Implementation Guide Part 2
## Authentication, Routers & Dependencies

This is **Part 2** of the complete implementation guide. Make sure you've completed [Part 1](./COMPLETE_IMPLEMENTATION_GUIDE_PART1.md) first.

---

## Table of Contents (Part 2)
3. [Authentication Schemas](#3-authentication-schemas)
4. [Authentication Router](#4-authentication-router)
5. [Dependency Injection](#5-dependency-injection)
6. [Utility Functions](#6-utility-functions)
7. [Vehicle Management Router](#7-vehicle-management-router)
8. [Service Records Router](#8-service-records-router)

---

## 3. Authentication Schemas

**File: `backend/app/schemas/auth.py`**

```python
"""Pydantic schemas for authentication endpoints"""
from pydantic import BaseModel, EmailStr, Field, validator
from typing import Optional


class UserRegister(BaseModel):
    """Schema for user registration"""
    email: EmailStr
    username: str = Field(..., min_length=3, max_length=100)
    password: str = Field(..., min_length=8)
    full_name: Optional[str] = None
    phone_number: Optional[str] = None
    role: Optional[str] = "owner"
    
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

**File: `backend/app/schemas/vehicle.py`**

```python
"""Pydantic schemas for vehicle endpoints"""
from pydantic import BaseModel, Field
from typing import Optional, List
from datetime import datetime


class VehicleCreate(BaseModel):
    """Schema for creating a vehicle"""
    vin: str = Field(..., min_length=17, max_length=17)
    license_plate: str = Field(..., min_length=1, max_length=20)
    make: str = Field(..., min_length=1, max_length=100)
    model: str = Field(..., min_length=1, max_length=100)
    year: int = Field(..., ge=1900, le=2030)
    color: Optional[str] = None
    mileage: Optional[float] = None
    engine_type: Optional[str] = None
    transmission: Optional[str] = None
    fuel_type: Optional[str] = None
    notes: Optional[str] = None


class VehicleUpdate(BaseModel):
    """Schema for updating a vehicle"""
    color: Optional[str] = None
    mileage: Optional[float] = None
    engine_type: Optional[str] = None
    transmission: Optional[str] = None
    fuel_type: Optional[str] = None
    notes: Optional[str] = None
    is_active: Optional[bool] = None


class VehiclePhotoCreate(BaseModel):
    """Schema for adding a vehicle photo"""
    caption: Optional[str] = None
    description: Optional[str] = None
    photo_type: Optional[str] = None
    display_order: int = 0


class VehicleResponse(BaseModel):
    """Schema for vehicle response"""
    id: int
    owner_id: int
    vin: str
    license_plate: str
    make: str
    model: str
    year: int
    color: Optional[str] = None
    mileage: Optional[float] = None
    engine_type: Optional[str] = None
    transmission: Optional[str] = None
    fuel_type: Optional[str] = None
    qr_code_data: Optional[str] = None
    qr_code_image_path: Optional[str] = None
    primary_photo: Optional[str] = None
    is_active: bool
    notes: Optional[str] = None
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True


class VehicleWithPhotosResponse(VehicleResponse):
    """Vehicle response with photos"""
    photos: List['VehiclePhotoResponse'] = []


class VehiclePhotoResponse(BaseModel):
    """Schema for vehicle photo response"""
    id: int
    vehicle_id: int
    photo_url: str
    thumbnail_url: Optional[str] = None
    caption: Optional[str] = None
    photo_type: Optional[str] = None
    display_order: int
    is_primary: bool
    created_at: datetime
    
    class Config:
        from_attributes = True


VehicleWithPhotosResponse.update_forward_refs()
```

**File: `backend/app/schemas/service.py`**

```python
"""Pydantic schemas for service record endpoints"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
from app.models.service import ServiceStatus


class PartUsed(BaseModel):
    """Schema for a part used in service"""
    name: str
    quantity: int = 1
    unit_cost: float
    total_cost: Optional[float] = None


class ServiceRecordCreate(BaseModel):
    """Schema for creating a service record"""
    vehicle_id: int
    service_type: str = Field(..., min_length=1, max_length=100)
    service_description: str = Field(..., min_length=1)
    service_date: datetime
    estimated_cost: Optional[float] = None
    parts_used: Optional[List[PartUsed]] = None
    service_location: Optional[str] = None
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    odometer_reading: Optional[float] = None
    warranty_period_months: Optional[int] = None


class ServiceRecordUpdate(BaseModel):
    """Schema for updating a service record"""
    service_type: Optional[str] = None
    service_description: Optional[str] = None
    estimated_cost: Optional[float] = None
    actual_cost: Optional[float] = None
    parts_used: Optional[List[PartUsed]] = None
    service_location: Optional[str] = None
    completion_notes: Optional[str] = None
    status: Optional[ServiceStatus] = None


class ServiceRecordApprove(BaseModel):
    """Schema for approving a service record"""
    approved: bool
    rejection_reason: Optional[str] = None


class ServiceRecordComplete(BaseModel):
    """Schema for completing a service record"""
    actual_cost: Optional[float] = None
    completion_notes: Optional[str] = None
    after_photos: Optional[List[str]] = None


class ServiceRecordResponse(BaseModel):
    """Schema for service record response"""
    id: int
    vehicle_id: int
    created_by_user_id: int
    mechanic_id: Optional[int] = None
    service_type: str
    service_description: str
    service_date: datetime
    status: ServiceStatus
    estimated_cost: Optional[float] = None
    actual_cost: Optional[float] = None
    currency: str
    parts_used: Optional[List[Dict[str, Any]]] = None
    service_location: Optional[str] = None
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    odometer_reading: Optional[float] = None
    voice_transcription: Optional[str] = None
    before_photos: Optional[List[str]] = None
    after_photos: Optional[List[str]] = None
    approved_at: Optional[datetime] = None
    rejection_reason: Optional[str] = None
    completed_at: Optional[datetime] = None
    completion_notes: Optional[str] = None
    warranty_period_months: Optional[int] = None
    warranty_expiry_date: Optional[datetime] = None
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True
```

**File: `backend/app/schemas/access.py`**

```python
"""Pydantic schemas for vehicle access endpoints"""
from pydantic import BaseModel, Field
from typing import Optional
from datetime import datetime
from app.models.vehicle_access import AccessLevel, AccessRequestStatus


class AccessRequestCreate(BaseModel):
    """Schema for creating an access request"""
    vehicle_id: int
    access_level: AccessLevel = AccessLevel.VIEW_ONLY
    reason: str = Field(..., min_length=10)
    requested_duration_days: int = Field(default=30, ge=1, le=365)


class AccessRequestUpdate(BaseModel):
    """Schema for updating an access request"""
    status: AccessRequestStatus
    rejection_reason: Optional[str] = None


class AccessRequestResponse(BaseModel):
    """Schema for access request response"""
    id: int
    vehicle_id: int
    requester_id: int
    vehicle_owner_id: int
    access_level: AccessLevel
    status: AccessRequestStatus
    reason: str
    requested_duration_days: int
    expires_at: Optional[datetime] = None
    approved_at: Optional[datetime] = None
    rejection_reason: Optional[str] = None
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True
```

**File: `backend/app/schemas/__init__.py`**

```python
"""Export all schemas"""
from app.schemas.auth import (
    UserRegister, UserLogin, TokenResponse, UserResponse,
    PasswordResetRequest, PasswordResetConfirm, ChangePasswordRequest
)
from app.schemas.vehicle import (
    VehicleCreate, VehicleUpdate, VehicleResponse,
    VehicleWithPhotosResponse, VehiclePhotoResponse
)
from app.schemas.service import (
    ServiceRecordCreate, ServiceRecordUpdate, ServiceRecordResponse,
    ServiceRecordApprove, ServiceRecordComplete, PartUsed
)
from app.schemas.access import (
    AccessRequestCreate, AccessRequestUpdate, AccessRequestResponse
)

__all__ = [
    # Auth
    "UserRegister", "UserLogin", "TokenResponse", "UserResponse",
    "PasswordResetRequest", "PasswordResetConfirm", "ChangePasswordRequest",
    # Vehicle
    "VehicleCreate", "VehicleUpdate", "VehicleResponse",
    "VehicleWithPhotosResponse", "VehiclePhotoResponse",
    # Service
    "ServiceRecordCreate", "ServiceRecordUpdate", "ServiceRecordResponse",
    "ServiceRecordApprove", "ServiceRecordComplete", "PartUsed",
    # Access
    "AccessRequestCreate", "AccessRequestUpdate", "AccessRequestResponse"
]
```

---

## 4. Authentication Router

**File: `backend/app/routers/auth.py`**

```python
"""Authentication API endpoints"""
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from datetime import timedelta
from typing import Any
import secrets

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
    TokenResponse,
    UserResponse,
    PasswordResetRequest,
    PasswordResetConfirm,
    ChangePasswordRequest
)

router = APIRouter(prefix="/auth", tags=["Authentication"])
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")


@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def register_user(
    user_data: UserRegister,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Register a new user"""
    # Check if email already exists
    result = await db.execute(select(User).where(User.email == user_data.email))
    if result.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered"
        )
    
    # Check if username already exists
    result = await db.execute(select(User).where(User.username == user_data.username))
    if result.scalar_one_or_none():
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
    """Login and get access token"""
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
async def refresh_token_endpoint(
    refresh_token: str,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Refresh access token using refresh token"""
    try:
        payload = decode_token(refresh_token)
        
        if payload.get("type") != "refresh":
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token type"
            )
        
        user_id = int(payload.get("sub"))
        
        result = await db.execute(select(User).where(User.id == user_id))
        user = result.scalar_one_or_none()
        
        if not user or not user.is_active:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="User not found or inactive"
            )
        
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


@router.post("/forgot-password")
async def forgot_password(
    reset_request: PasswordResetRequest,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Request password reset email"""
    result = await db.execute(select(User).where(User.email == reset_request.email))
    user = result.scalar_one_or_none()
    
    if not user:
        return {"message": "If the email exists, a reset link has been sent"}
    
    # Generate reset token
    reset_token = secrets.token_urlsafe(32)
    from datetime import datetime, timezone, timedelta
    reset_expires = datetime.now(timezone.utc) + timedelta(hours=1)
    
    user.reset_password_token = reset_token
    user.reset_password_expires = reset_expires
    
    await db.commit()
    
    # TODO: Send email with reset link
    return {"message": "If the email exists, a reset link has been sent"}


@router.post("/reset-password")
async def reset_password(
    reset_confirm: PasswordResetConfirm,
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Reset password using token"""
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
    
    if user.reset_password_expires and user.reset_password_expires < datetime.now(timezone.utc):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Reset token has expired"
        )
    
    user.hashed_password = get_password_hash(reset_confirm.new_password)
    user.reset_password_token = None
    user.reset_password_expires = None
    
    await db.commit()
    
    return {"message": "Password has been reset successfully"}


@router.post("/change-password")
async def change_password(
    password_change: ChangePasswordRequest,
    current_user: User = Depends(lambda: None),  # Will use dependency
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Change password for authenticated user"""
    if not verify_password(password_change.current_password, current_user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Current password is incorrect"
        )
    
    current_user.hashed_password = get_password_hash(password_change.new_password)
    await db.commit()
    
    return {"message": "Password changed successfully"}
```

---

## 5. Dependency Injection

**File: `backend/app/dependencies/deps.py`**

```python
"""Dependency injection for authentication and authorization"""
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from typing import Optional

from app.core.database import get_db
from app.core.security import decode_token
from app.models.user import User, UserRole

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")


async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db)
) -> User:
    """
    Get current authenticated user from JWT token
    
    Usage: current_user: User = Depends(get_current_user)
    """
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    
    try:
        payload = decode_token(token)
        user_id: int = int(payload.get("sub"))
        if user_id is None:
            raise credentials_exception
    except Exception:
        raise credentials_exception
    
    result = await db.execute(select(User).where(User.id == user_id))
    user = result.scalar_one_or_none()
    
    if user is None:
        raise credentials_exception
    
    if not user.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="User account is deactivated"
        )
    
    return user


async def get_current_active_user(
    current_user: User = Depends(get_current_user)
) -> User:
    """Get current active user (alias for clarity)"""
    return current_user


def require_role(required_role: UserRole):
    """
    Dependency factory to require specific user role
    
    Usage: current_user: User = Depends(require_role(UserRole.ADMIN))
    """
    async def role_checker(current_user: User = Depends(get_current_user)) -> User:
        if current_user.role != required_role and current_user.role != UserRole.ADMIN:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Insufficient permissions. Required role: {required_role.value}"
            )
        return current_user
    return role_checker


async def get_current_owner(
    current_user: User = Depends(require_role(UserRole.OWNER))
) -> User:
    """Get current user with OWNER role"""
    return current_user


async def get_current_mechanic(
    current_user: User = Depends(require_role(UserRole.MECHANIC))
) -> User:
    """Get current user with MECHANIC role"""
    return current_user


async def get_current_admin(
    current_user: User = Depends(require_role(UserRole.ADMIN))
) -> User:
    """Get current user with ADMIN role"""
    return current_user
```

**File: `backend/app/dependencies/__init__.py`**

```python
"""Export all dependencies"""
from app.dependencies.deps import (
    get_current_user,
    get_current_active_user,
    require_role,
    get_current_owner,
    get_current_mechanic,
    get_current_admin
)

__all__ = [
    "get_current_user",
    "get_current_active_user",
    "require_role",
    "get_current_owner",
    "get_current_mechanic",
    "get_current_admin"
]
```

---

## 6. Utility Functions

**File: `backend/app/utils/exceptions.py`**

```python
"""Custom exception classes"""
from fastapi import HTTPException, status


class AuthenticationError(HTTPException):
    """Raised when authentication fails"""
    def __init__(self, detail: str = "Authentication failed"):
        super().__init__(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=detail,
            headers={"WWW-Authenticate": "Bearer"}
        )


class AuthorizationError(HTTPException):
    """Raised when user lacks required permissions"""
    def __init__(self, detail: str = "Insufficient permissions"):
        super().__init__(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=detail
        )


class ValidationError(HTTPException):
    """Raised when input validation fails"""
    def __init__(self, detail: str = "Validation error"):
        super().__init__(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=detail
        )


class NotFoundError(HTTPException):
    """Raised when resource is not found"""
    def __init__(self, detail: str = "Resource not found"):
        super().__init__(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=detail
        )
```

**File: `backend/app/utils/response_helpers.py`**

```python
"""Helper functions for API responses"""
from typing import Any, Optional, Dict
from fastapi.responses import JSONResponse


def success_response(
    data: Any = None,
    message: str = "Success",
    status_code: int = 200
) -> Dict[str, Any]:
    """Create a standardized success response"""
    response = {
        "success": True,
        "message": message
    }
    if data is not None:
        response["data"] = data
    return response


def error_response(
    message: str = "Error",
    status_code: int = 400,
    errors: Optional[list] = None
) -> Dict[str, Any]:
    """Create a standardized error response"""
    response = {
        "success": False,
        "message": message
    }
    if errors:
        response["errors"] = errors
    return response


def paginated_response(
    items: list,
    total: int,
    page: int,
    page_size: int,
    message: str = "Success"
) -> Dict[str, Any]:
    """Create a standardized paginated response"""
    return {
        "success": True,
        "message": message,
        "data": {
            "items": items,
            "pagination": {
                "total": total,
                "page": page,
                "page_size": page_size,
                "total_pages": (total + page_size - 1) // page_size
            }
        }
    }
```

**File: `backend/app/utils/__init__.py`**

```python
"""Export utility functions"""
from app.utils.exceptions import (
    AuthenticationError,
    AuthorizationError,
    ValidationError,
    NotFoundError
)
from app.utils.response_helpers import (
    success_response,
    error_response,
    paginated_response
)

__all__ = [
    "AuthenticationError",
    "AuthorizationError",
    "ValidationError",
    "NotFoundError",
    "success_response",
    "error_response",
    "paginated_response"
]
```

---

## 7. Vehicle Management Router

**File: `backend/app/routers/vehicles.py`**

```python
"""Vehicle CRUD API endpoints"""
from fastapi import APIRouter, Depends, HTTPException, status, UploadFile, File
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, func
from typing import List, Any
import os
import uuid

from app.core.database import get_db
from app.models.user import User
from app.models.vehicle import Vehicle
from app.models.vehicle_photo import VehiclePhoto
from app.schemas.vehicle import (
    VehicleCreate,
    VehicleUpdate,
    VehicleResponse,
    VehicleWithPhotosResponse,
    VehiclePhotoResponse
)
from app.dependencies.deps import get_current_user
from app.utils.response_helpers import success_response, paginated_response
from app.services.qr_service import QRCodeService

router = APIRouter(prefix="/vehicles", tags=["Vehicles"])


@router.post("/", response_model=VehicleResponse, status_code=status.HTTP_201_CREATED)
async def create_vehicle(
    vehicle_data: VehicleCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Create a new vehicle for the authenticated user"""
    # Check if VIN already exists
    result = await db.execute(select(Vehicle).where(Vehicle.vin == vehicle_data.vin))
    if result.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Vehicle with this VIN already exists"
        )
    
    # Check if license plate already exists
    result = await db.execute(select(Vehicle).where(Vehicle.license_plate == vehicle_data.license_plate))
    if result.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Vehicle with this license plate already exists"
        )
    
    # Generate QR code
    qr_service = QRCodeService()
    qr_data = f"AUTOCARE_VEHICLE_{vehicle_data.vin}"
    qr_filename = f"qr_{uuid.uuid4().hex}.png"
    qr_path = await qr_service.generate_qr_code(qr_data, qr_filename)
    
    # Create vehicle
    new_vehicle = Vehicle(
        owner_id=current_user.id,
        vin=vehicle_data.vin,
        license_plate=vehicle_data.license_plate,
        make=vehicle_data.make,
        model=vehicle_data.model,
        year=vehicle_data.year,
        color=vehicle_data.color,
        mileage=vehicle_data.mileage,
        engine_type=vehicle_data.engine_type,
        transmission=vehicle_data.transmission,
        fuel_type=vehicle_data.fuel_type,
        qr_code_data=qr_data,
        qr_code_image_path=qr_path,
        notes=vehicle_data.notes,
        is_active=True
    )
    
    db.add(new_vehicle)
    await db.commit()
    await db.refresh(new_vehicle)
    
    return new_vehicle


@router.get("/", response_model=dict)
async def get_user_vehicles(
    page: int = 1,
    page_size: int = 10,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Get all vehicles owned by the authenticated user"""
    offset = (page - 1) * page_size
    
    # Get total count
    count_result = await db.execute(
        select(func.count()).select_from(Vehicle).where(Vehicle.owner_id == current_user.id)
    )
    total = count_result.scalar()
    
    # Get vehicles
    result = await db.execute(
        select(Vehicle)
        .where(Vehicle.owner_id == current_user.id)
        .order_by(Vehicle.created_at.desc())
        .offset(offset)
        .limit(page_size)
    )
    vehicles = result.scalars().all()
    
    return paginated_response(
        items=[VehicleResponse.from_orm(v) for v in vehicles],
        total=total,
        page=page,
        page_size=page_size
    )


@router.get("/{vehicle_id}", response_model=VehicleWithPhotosResponse)
async def get_vehicle_by_id(
    vehicle_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Get a specific vehicle by ID"""
    result = await db.execute(
        select(Vehicle).where(Vehicle.id == vehicle_id, Vehicle.owner_id == current_user.id)
    )
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    # Get photos
    photos_result = await db.execute(
        select(VehiclePhoto)
        .where(VehiclePhoto.vehicle_id == vehicle_id, VehiclePhoto.is_active == True)
        .order_by(VehiclePhoto.display_order)
    )
    photos = photos_result.scalars().all()
    
    response = VehicleWithPhotosResponse.from_orm(vehicle)
    response.photos = [VehiclePhotoResponse.from_orm(p) for p in photos]
    
    return response


@router.put("/{vehicle_id}", response_model=VehicleResponse)
async def update_vehicle(
    vehicle_id: int,
    vehicle_data: VehicleUpdate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Update a vehicle"""
    result = await db.execute(
        select(Vehicle).where(Vehicle.id == vehicle_id, Vehicle.owner_id == current_user.id)
    )
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    # Update fields
    update_data = vehicle_data.dict(exclude_unset=True)
    for field, value in update_data.items():
        setattr(vehicle, field, value)
    
    await db.commit()
    await db.refresh(vehicle)
    
    return vehicle


@router.delete("/{vehicle_id}")
async def delete_vehicle(
    vehicle_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Delete a vehicle (soft delete)"""
    result = await db.execute(
        select(Vehicle).where(Vehicle.id == vehicle_id, Vehicle.owner_id == current_user.id)
    )
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    vehicle.is_active = False
    await db.commit()
    
    return success_response(message="Vehicle deleted successfully")


@router.post("/{vehicle_id}/photos", response_model=VehiclePhotoResponse)
async def upload_vehicle_photo(
    vehicle_id: int,
    file: UploadFile = File(...),
    caption: str = None,
    photo_type: str = None,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Upload a photo for a vehicle"""
    # Verify vehicle ownership
    result = await db.execute(
        select(Vehicle).where(Vehicle.id == vehicle_id, Vehicle.owner_id == current_user.id)
    )
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    # Save file
    from app.services.upload_service import UploadService
    upload_service = UploadService()
    photo_url = await upload_service.save_upload(file, "vehicles")
    
    # Create photo record
    new_photo = VehiclePhoto(
        vehicle_id=vehicle_id,
        photo_url=photo_url,
        caption=caption,
        photo_type=photo_type,
        uploaded_by=current_user.id,
        is_primary=False
    )
    
    db.add(new_photo)
    await db.commit()
    await db.refresh(new_photo)
    
    return new_photo
```

---

This completes **Part 2** of the implementation guide! 

**Next Steps:**
- Continue with **Part 3** for Service Records router and Access Control
- Continue with **Part 4** for Photo Upload, QR Code, and Voice Processing services
- Continue with **Part 5** for the Main Application entry point and startup scripts
- Then move to Flutter mobile app implementation

Would you like me to continue with Part 3?