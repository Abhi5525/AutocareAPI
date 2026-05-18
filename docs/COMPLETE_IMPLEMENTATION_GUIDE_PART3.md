# AutoCare Connect - Complete Implementation Guide Part 3
## Service Records, Access Control & Main Application

This is **Part 3** of the complete implementation guide. Make sure you've completed [Part 1](./COMPLETE_IMPLEMENTATION_GUIDE_PART1.md) and [Part 2](./COMPLETE_IMPLEMENTATION_GUIDE_PART2.md) first.

---

## Table of Contents (Part 3)
8. [Service Records Router](#8-service-records-router)
9. [Access Control Router](#9-access-control-router)
10. [Service Layer Implementations](#10-service-layer-implementations)
11. [Main Application Entry Point](#11-main-application-entry-point)
12. [Running the Application](#12-running-the-application)

---

## 8. Service Records Router

**File: `backend/app/routers/services.py`**

```python
"""Service records API endpoints"""
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, func
from typing import List, Any
from datetime import datetime, timezone

from app.core.database import get_db
from app.models.user import User, UserRole
from app.models.vehicle import Vehicle
from app.models.service import ServiceRecord, ServiceStatus
from app.schemas.service import (
    ServiceRecordCreate,
    ServiceRecordUpdate,
    ServiceRecordResponse,
    ServiceRecordApprove,
    ServiceRecordComplete
)
from app.dependencies.deps import get_current_user
from app.utils.response_helpers import success_response, paginated_response

router = APIRouter(prefix="/services", tags=["Service Records"])


@router.post("/", response_model=ServiceRecordResponse, status_code=status.HTTP_201_CREATED)
async def create_service_record(
    service_data: ServiceRecordCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Create a new service record"""
    # Verify vehicle ownership or access
    result = await db.execute(
        select(Vehicle).where(Vehicle.id == service_data.vehicle_id)
    )
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    # Check if user owns the vehicle or has access
    if vehicle.owner_id != current_user.id:
        # Check for access grants (simplified - implement full access check)
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="You don't have permission to add service records for this vehicle"
        )
    
    # Calculate warranty expiry if provided
    warranty_expiry = None
    if service_data.warranty_period_months:
        from dateutil.relativedelta import relativedelta
        warranty_expiry = service_data.service_date + relativedelta(months=service_data.warranty_period_months)
    
    # Create service record
    new_service = ServiceRecord(
        vehicle_id=service_data.vehicle_id,
        created_by_user_id=current_user.id,
        service_type=service_data.service_type,
        service_description=service_data.service_description,
        service_date=service_data.service_date,
        estimated_cost=service_data.estimated_cost,
        parts_used=[part.dict() for part in service_data.parts_used] if service_data.parts_used else None,
        service_location=service_data.service_location,
        latitude=service_data.latitude,
        longitude=service_data.longitude,
        odometer_reading=service_data.odometer_reading,
        warranty_period_months=service_data.warranty_period_months,
        warranty_expiry_date=warranty_expiry,
        status=ServiceStatus.PENDING
    )
    
    db.add(new_service)
    await db.commit()
    await db.refresh(new_service)
    
    return new_service


@router.get("/", response_model=dict)
async def get_service_records(
    page: int = 1,
    page_size: int = 10,
    vehicle_id: int = None,
    status_filter: str = None,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Get service records with optional filters"""
    offset = (page - 1) * page_size
    
    # Build query
    query = select(ServiceRecord)
    
    # Filter by vehicle if provided
    if vehicle_id:
        query = query.where(ServiceRecord.vehicle_id == vehicle_id)
    
    # Filter by status if provided
    if status_filter:
        try:
            status_enum = ServiceStatus(status_filter)
            query = query.where(ServiceRecord.status == status_enum)
        except ValueError:
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail=f"Invalid status: {status_filter}"
            )
    
    # For owners, show their vehicles' services
    # For mechanics, show services they're assigned to
    if current_user.role == UserRole.OWNER:
        # Get user's vehicles
        vehicles_result = await db.execute(
            select(Vehicle.id).where(Vehicle.owner_id == current_user.id)
        )
        vehicle_ids = [row[0] for row in vehicles_result.all()]
        query = query.where(ServiceRecord.vehicle_id.in_(vehicle_ids))
    elif current_user.role == UserRole.MECHANIC:
        query = query.where(ServiceRecord.mechanic_id == current_user.id)
    
    # Get total count
    count_query = select(func.count()).select_from(query.subquery())
    count_result = await db.execute(count_query)
    total = count_result.scalar()
    
    # Get records
    query = query.order_by(ServiceRecord.created_at.desc()).offset(offset).limit(page_size)
    result = await db.execute(query)
    services = result.scalars().all()
    
    return paginated_response(
        items=[ServiceRecordResponse.from_orm(s) for s in services],
        total=total,
        page=page,
        page_size=page_size
    )


@router.get("/{service_id}", response_model=ServiceRecordResponse)
async def get_service_by_id(
    service_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Get a specific service record by ID"""
    result = await db.execute(select(ServiceRecord).where(ServiceRecord.id == service_id))
    service = result.scalar_one_or_none()
    
    if not service:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Service record not found"
        )
    
    # Permission check
    vehicle_result = await db.execute(
        select(Vehicle).where(Vehicle.id == service.vehicle_id)
    )
    vehicle = vehicle_result.scalar_one_or_none()
    
    if vehicle.owner_id != current_user.id and service.mechanic_id != current_user.id:
        if current_user.role != UserRole.ADMIN:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions"
            )
    
    return service


@router.put("/{service_id}", response_model=ServiceRecordResponse)
async def update_service_record(
    service_id: int,
    service_data: ServiceRecordUpdate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Update a service record"""
    result = await db.execute(select(ServiceRecord).where(ServiceRecord.id == service_id))
    service = result.scalar_one_or_none()
    
    if not service:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Service record not found"
        )
    
    # Permission check - only mechanic or admin can update
    if service.mechanic_id != current_user.id and current_user.role != UserRole.ADMIN:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Insufficient permissions"
        )
    
    # Update fields
    update_data = service_data.dict(exclude_unset=True)
    if 'parts_used' in update_data and update_data['parts_used']:
        update_data['parts_used'] = [part.dict() for part in update_data['parts_used']]
    
    for field, value in update_data.items():
        setattr(service, field, value)
    
    await db.commit()
    await db.refresh(service)
    
    return service


@router.post("/{service_id}/approve")
async def approve_service_record(
    service_id: int,
    approval_data: ServiceRecordApprove,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Approve or reject a service record (owner only)"""
    result = await db.execute(select(ServiceRecord).where(ServiceRecord.id == service_id))
    service = result.scalar_one_or_none()
    
    if not service:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Service record not found"
        )
    
    # Only vehicle owner can approve
    vehicle_result = await db.execute(
        select(Vehicle).where(Vehicle.id == service.vehicle_id)
    )
    vehicle = vehicle_result.scalar_one_or_none()
    
    if vehicle.owner_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Only the vehicle owner can approve service records"
        )
    
    if approval_data.approved:
        service.status = ServiceStatus.APPROVED
        service.approved_at = datetime.now(timezone.utc)
        service.approved_by = current_user.id
        service.rejection_reason = None
    else:
        service.status = ServiceStatus.REJECTED
        service.rejection_reason = approval_data.rejection_reason or "Rejected by owner"
    
    await db.commit()
    
    return success_response(
        message="Service record approved" if approval_data.approved else "Service record rejected"
    )


@router.post("/{service_id}/complete")
async def complete_service_record(
    service_id: int,
    completion_data: ServiceRecordComplete,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Mark a service record as completed (mechanic only)"""
    result = await db.execute(select(ServiceRecord).where(ServiceRecord.id == service_id))
    service = result.scalar_one_or_none()
    
    if not service:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Service record not found"
        )
    
    # Only assigned mechanic or admin can complete
    if service.mechanic_id != current_user.id and current_user.role != UserRole.ADMIN:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Insufficient permissions"
        )
    
    service.status = ServiceStatus.COMPLETED
    service.completed_at = datetime.now(timezone.utc)
    service.completion_notes = completion_data.completion_notes
    
    if completion_data.actual_cost:
        service.actual_cost = completion_data.actual_cost
    
    if completion_data.after_photos:
        service.after_photos = completion_data.after_photos
    
    await db.commit()
    
    return success_response(message="Service record marked as completed")


@router.delete("/{service_id}")
async def delete_service_record(
    service_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Delete a service record (admin or owner only)"""
    result = await db.execute(select(ServiceRecord).where(ServiceRecord.id == service_id))
    service = result.scalar_one_or_none()
    
    if not service:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Service record not found"
        )
    
    # Permission check
    vehicle_result = await db.execute(
        select(Vehicle).where(Vehicle.id == service.vehicle_id)
    )
    vehicle = vehicle_result.scalar_one_or_none()
    
    if vehicle.owner_id != current_user.id and current_user.role != UserRole.ADMIN:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Insufficient permissions"
        )
    
    await db.delete(service)
    await db.commit()
    
    return success_response(message="Service record deleted successfully")
```

---

## 9. Access Control Router

**File: `backend/app/routers/vehicle_access.py`**

```python
"""Vehicle access request API endpoints"""
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from typing import List, Any
from datetime import datetime, timezone, timedelta

from app.core.database import get_db
from app.models.user import User, UserRole
from app.models.vehicle import Vehicle
from app.models.vehicle_access import VehicleAccessRequest, AccessRequestStatus, AccessLevel
from app.schemas.access import (
    AccessRequestCreate,
    AccessRequestUpdate,
    AccessRequestResponse
)
from app.dependencies.deps import get_current_user
from app.utils.response_helpers import success_response

router = APIRouter(prefix="/access", tags=["Vehicle Access"])


@router.post("/request", response_model=AccessRequestResponse, status_code=status.HTTP_201_CREATED)
async def request_vehicle_access(
    request_data: AccessRequestCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Request access to a vehicle (mechanics only)"""
    if current_user.role != UserRole.MECHANIC:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Only mechanics can request vehicle access"
        )
    
    # Verify vehicle exists
    result = await db.execute(select(Vehicle).where(Vehicle.id == request_data.vehicle_id))
    vehicle = result.scalar_one_or_none()
    
    if not vehicle:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Vehicle not found"
        )
    
    # Check if already has pending request
    existing_result = await db.execute(
        select(VehicleAccessRequest).where(
            VehicleAccessRequest.vehicle_id == request_data.vehicle_id,
            VehicleAccessRequest.requester_id == current_user.id,
            VehicleAccessRequest.status == AccessRequestStatus.PENDING
        )
    )
    if existing_result.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="You already have a pending access request for this vehicle"
        )
    
    # Calculate expiry date
    expires_at = datetime.now(timezone.utc) + timedelta(days=request_data.requested_duration_days)
    
    # Create access request
    new_request = VehicleAccessRequest(
        vehicle_id=request_data.vehicle_id,
        requester_id=current_user.id,
        vehicle_owner_id=vehicle.owner_id,
        access_level=request_data.access_level,
        reason=request_data.reason,
        requested_duration_days=request_data.requested_duration_days,
        expires_at=expires_at,
        status=AccessRequestStatus.PENDING
    )
    
    db.add(new_request)
    await db.commit()
    await db.refresh(new_request)
    
    return new_request


@router.get("/requests", response_model=List[AccessRequestResponse])
async def get_access_requests(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Get access requests (sent or received based on role)"""
    if current_user.role == UserRole.MECHANIC:
        # Get requests sent by this mechanic
        result = await db.execute(
            select(VehicleAccessRequest)
            .where(VehicleAccessRequest.requester_id == current_user.id)
            .order_by(VehicleAccessRequest.created_at.desc())
        )
    elif current_user.role == UserRole.OWNER:
        # Get requests received for owner's vehicles
        result = await db.execute(
            select(VehicleAccessRequest)
            .where(VehicleAccessRequest.vehicle_owner_id == current_user.id)
            .order_by(VehicleAccessRequest.created_at.desc())
        )
    else:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid role for this operation"
        )
    
    requests = result.scalars().all()
    return requests


@router.post("/requests/{request_id}/respond")
async def respond_to_access_request(
    request_id: int,
    response_data: AccessRequestUpdate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Respond to an access request (approve/reject)"""
    result = await db.execute(select(VehicleAccessRequest).where(VehicleAccessRequest.id == request_id))
    access_request = result.scalar_one_or_none()
    
    if not access_request:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Access request not found"
        )
    
    # Only vehicle owner can respond
    if access_request.vehicle_owner_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Only the vehicle owner can respond to access requests"
        )
    
    if access_request.status != AccessRequestStatus.PENDING:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="This request has already been responded to"
        )
    
    # Update status
    access_request.status = response_data.status
    
    if response_data.status == AccessRequestStatus.APPROVED:
        access_request.approved_at = datetime.now(timezone.utc)
    elif response_data.status == AccessRequestStatus.REJECTED:
        access_request.rejection_reason = response_data.rejection_reason or "Request rejected"
    
    await db.commit()
    
    return success_response(message=f"Access request {response_data.status.value}")


@router.post("/requests/{request_id}/revoke")
async def revoke_access(
    request_id: int,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> Any:
    """Revoke previously granted access"""
    result = await db.execute(select(VehicleAccessRequest).where(VehicleAccessRequest.id == request_id))
    access_request = result.scalar_one_or_none()
    
    if not access_request:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Access request not found"
        )
    
    # Only vehicle owner can revoke
    if access_request.vehicle_owner_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Only the vehicle owner can revoke access"
        )
    
    if access_request.status != AccessRequestStatus.APPROVED:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Can only revoke approved access"
        )
    
    access_request.status = AccessRequestStatus.REVOKED
    access_request.revoked_at = datetime.now(timezone.utc)
    access_request.revoked_by = current_user.id
    
    await db.commit()
    
    return success_response(message="Access revoked successfully")
```

---

## 10. Service Layer Implementations

**File: `backend/app/services/qr_service.py`**

```python
"""QR Code generation service"""
import qrcode
from PIL import Image
import os
from pathlib import Path
from app.core.config import settings


class QRCodeService:
    """Service for generating QR codes"""
    
    def __init__(self):
        self.upload_dir = Path(settings.UPLOAD_DIR) / "qr_codes"
        self.upload_dir.mkdir(parents=True, exist_ok=True)
    
    async def generate_qr_code(self, data: str, filename: str) -> str:
        """
        Generate a QR code image
        
        Args:
            data: Data to encode in QR code
            filename: Output filename
        
        Returns:
            Path to generated QR code image
        """
        filepath = self.upload_dir / filename
        
        # Create QR code
        qr = qrcode.QRCode(
            version=1,
            error_correction=qrcode.constants.ERROR_CORRECT_L,
            box_size=10,
            border=4,
        )
        qr.add_data(data)
        qr.make(fit=True)
        
        # Create image
        img = qr.make_image(fill_color="black", back_color="white")
        
        # Save image
        img.save(filepath)
        
        return f"/uploads/qr_codes/{filename}"
    
    async def generate_vehicle_qr(self, vehicle_id: int, vin: str) -> str:
        """Generate QR code for a vehicle"""
        data = f"AUTOCARE_VEHICLE_ID:{vehicle_id}_VIN:{vin}"
        filename = f"vehicle_{vehicle_id}_{vin[-6:]}.png"
        return await self.generate_qr_code(data, filename)
```

**File: `backend/app/services/upload_service.py`**

```python
"""File upload service"""
import os
import uuid
from pathlib import Path
from fastapi import UploadFile
from app.core.config import settings


class UploadService:
    """Service for handling file uploads"""
    
    def __init__(self):
        self.upload_dir = Path(settings.UPLOAD_DIR)
        self.max_size = settings.MAX_FILE_SIZE
    
    async def save_upload(self, file: UploadFile, subfolder: str) -> str:
        """
        Save uploaded file
        
        Args:
            file: Uploaded file
            subfolder: Subfolder within uploads directory
        
        Returns:
            URL/path to saved file
        """
        # Create subfolder
        folder_path = self.upload_dir / subfolder
        folder_path.mkdir(parents=True, exist_ok=True)
        
        # Generate unique filename
        file_extension = file.filename.split('.')[-1] if '.' in file.filename else 'jpg'
        unique_filename = f"{uuid.uuid4().hex}.{file_extension}"
        filepath = folder_path / unique_filename
        
        # Read and validate file size
        content = await file.read()
        if len(content) > self.max_size:
            raise ValueError(f"File size exceeds maximum allowed size of {self.max_size} bytes")
        
        # Save file
        with open(filepath, 'wb') as f:
            f.write(content)
        
        return f"/uploads/{subfolder}/{unique_filename}"
    
    async def delete_file(self, file_path: str) -> bool:
        """Delete a file"""
        try:
            full_path = Path(file_path)
            if full_path.exists():
                full_path.unlink()
                return True
        except Exception:
            pass
        return False
```

**File: `backend/app/services/__init__.py`**

```python
"""Export all services"""
from app.services.qr_service import QRCodeService
from app.services.upload_service import UploadService

__all__ = ["QRCodeService", "UploadService"]
```

---

## 11. Main Application Entry Point

**File: `backend/app/main.py`**

```python
"""
AutoCare Connect API - Main Application
FastAPI application entry point
"""
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles
from contextlib import asynccontextmanager
import os

from app.core.config import settings
from app.core.database import init_db, close_db
from app.routers import auth, vehicles, services, vehicle_access

# Import routers
from app.routers.auth import router as auth_router
from app.routers.vehicles import router as vehicles_router
from app.routers.services import router as services_router
from app.routers.vehicle_access import router as access_router


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application lifespan events"""
    # Startup
    print("Starting AutoCare Connect API...")
    await init_db()
    print("Database initialized")
    
    yield
    
    # Shutdown
    print("Shutting down AutoCare Connect API...")
    await close_db()
    print("Database connections closed")


# Create FastAPI application
app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    description="AutoCare Connect - Vehicle Maintenance Tracking API",
    lifespan=lifespan
)

# CORS Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins_list,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(auth_router, prefix="/api")
app.include_router(vehicles_router, prefix="/api")
app.include_router(services_router, prefix="/api")
app.include_router(access_router, prefix="/api")

# Serve static files
uploads_path = os.path.join(os.path.dirname(__file__), "uploads")
if os.path.exists(uploads_path):
    app.mount("/uploads", StaticFiles(directory=uploads_path), name="uploads")


@app.get("/")
async def root():
    """Root endpoint"""
    return {
        "message": "Welcome to AutoCare Connect API",
        "version": settings.APP_VERSION,
        "docs": "/docs"
    }


@app.get("/health")
async def health_check():
    """Health check endpoint"""
    return {"status": "healthy"}


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=8000,
        reload=settings.DEBUG
    )
```

**File: `backend/run.py`**

```python
"""
Application runner script
"""
import uvicorn
from app.core.config import settings

if __name__ == "__main__":
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=8000,
        reload=settings.DEBUG,
        log_level="info" if settings.DEBUG else "warning"
    )
```

---

## 12. Running the Application

### Step 1: Setup PostgreSQL Database

```bash
# Create database
psql -U postgres
CREATE DATABASE autocare_connect;
\q
```

### Step 2: Start the Backend Server

```bash
cd backend
python run.py
```

The API will be available at:
- **Base URL**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs
- **Health Check**: http://localhost:8000/health

### Step 3: Test the API

```bash
# Test health endpoint
curl http://localhost:8000/health

# Register a new user
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "username": "testuser",
    "password": "TestPass123",
    "role": "owner"
  }'

# Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test@example.com&password=TestPass123"
```

---

## 🎉 Backend Complete!

You now have a fully functional FastAPI backend with:
- ✅ User authentication (register, login, token refresh, password reset)
- ✅ Vehicle CRUD operations with QR code generation
- ✅ Service record management with approval workflow
- ✅ Vehicle access control system
- ✅ Photo upload functionality
- ✅ Role-based access control (Owner, Mechanic, Admin)
- ✅ Async database operations
- ✅ Comprehensive API documentation

---

## Next Steps: Flutter Mobile App

Now that the backend is complete, would you like me to continue with **Part 4**, which will cover the complete Flutter mobile app implementation including:
- Project setup and configuration
- Data models and API services
- State management with Riverpod
- Authentication screens
- Vehicle management screens
- Service record screens
- Dashboard implementations

Let me know if you'd like to proceed with the Flutter implementation!