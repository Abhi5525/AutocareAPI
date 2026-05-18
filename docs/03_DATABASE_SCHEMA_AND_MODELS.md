# Database Schema & Models - Complete Design Guide

## 📋 Table of Contents
1. [Database Overview](#database-overview)
2. [Entity Relationship Diagram](#entity-relationship-diagram)
3. [Detailed Table Schemas](#detailed-table-schemas)
4. [Indexes & Performance](#indexes--performance)
5. [Relationships & Foreign Keys](#relationships--foreign-keys)
6. [Migration Strategy](#migration-strategy)

---

## 🗄️ Database Overview

### Technology Choice
- **Database**: PostgreSQL 15+ (Production-ready, ACID compliant)
- **ORM**: SQLAlchemy 2.0 with AsyncSession
- **Migrations**: Alembic for schema versioning
- **Connection Pool**: asyncpg with optimized pool settings

### Why PostgreSQL?
- ✅ Full ACID compliance
- ✅ Advanced indexing (GIN, GiST, BRIN)
- ✅ JSONB support for flexible data
- ✅ Excellent async driver (asyncpg)
- ✅ Row-level security
- ✅ Partitioning for large tables
- ✅ Full-text search
- ✅ Geospatial queries (PostGIS extension)

---

## 🔗 Entity Relationship Diagram

```
┌──────────────┐       ┌─────────────────┐       ┌──────────────────┐
│    USERS     │       │    VEHICLES     │       │ SERVICE_RECORDS  │
├──────────────┤       ├─────────────────┤       ├──────────────────┤
│ id (PK)      │──┐    │ id (PK)         │──┐    │ id (PK)          │
│ email        │  └───▶│ owner_id (FK)   │  └───▶│ vehicle_id (FK)  │
│ phone        │       │ registration_no │       │ mechanic_id (FK) │
│ full_name    │       │ make            │       │ approver_id (FK) │
│ password_hash│       │ model           │       │ service_type     │
│ role         │       │ year            │       │ description      │
│ is_active    │       │ color           │       │ cost_estimate    │
│ is_verified  │       │ vehicle_type    │       │ final_cost       │
│ is_approved  │       │ fuel_type       │       │ status           │
│ profile_pic  │       │ transmission    │       │ service_date     │
│ address      │       │ vin             │       │ completion_date  │
│ city         │       │ engine_number   │       │ odometer_reading │
│ state        │       │ current_odometer│       │ voice_transcript │
│ citizen_no   │       │ insurance_expiry│       │ ai_parsed_data   │
│ garage_reg   │       │ pollution_expiry│       │ confidence_score │
│ pan_number   │       │ qr_code_url     │       │ created_at       │
│ garage_addr  │       │ created_at      │       │ updated_at       │
│ workshop_name│       │ updated_at      │       │ approved_at      │
│ approved_by  │       └─────────────────┘       └──────────────────┘
│ approved_at  │                │                        │
│ reset_token  │                │                        │
│ created_at   │                ▼                        ▼
│ updated_at   │       ┌─────────────────┐       ┌──────────────────┐
└──────────────┘       │ VEHICLE_PHOTOS  │       │  SERVICE_PARTS   │
                       ├─────────────────┤       ├──────────────────┤
                       │ id (PK)         │       │ id (PK)          │
                       │ vehicle_id (FK) │       │ service_id (FK)  │
                       │ photo_url       │       │ part_name        │
                       │ caption         │       │ part_number      │
                       │ is_primary      │       │ quantity         │
                       │ file_size       │       │ unit_price       │
                       │ file_type       │       │ total_price      │
                       │ width           │       │ installed_by(FK) │
                       │ height          │       │ warranty_months  │
                       │ uploaded_by(FK) │       │ created_at       │
                       │ uploaded_at     │       └──────────────────┘
                       └─────────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
          ┌─────────────────┐     ┌──────────────────┐
          │ ACCESS_REQUESTS │     │ NOTIFICATIONS    │
          ├─────────────────┤     ├──────────────────┤
          │ id (PK)         │     │ id (PK)          │
          │ mechanic_id(FK) │     │ user_id (FK)     │
          │ vehicle_id (FK) │     │ title            │
          │ owner_id (FK)   │     │ message          │
          │ status          │     │ type             │
          │ message         │     │ is_read          │
          │ created_at      │     │ fcm_token        │
          │ approved_at     │     │ created_at       │
          └─────────────────┘     └──────────────────┘
```

---

## 📊 Detailed Table Schemas

### 1. Users Table

**Purpose**: Store all user accounts (owners, mechanics, admins)

```sql
CREATE TABLE users (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Authentication
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    
    -- Basic Info
    full_name VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'owner',
    
    -- Status Flags
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    is_approved BOOLEAN DEFAULT TRUE,
    
    -- Profile Information
    profile_pic_url VARCHAR(500),
    address VARCHAR(500),
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(20),
    municipality VARCHAR(100),
    ward_no VARCHAR(50),
    
    -- Mechanic-Specific Fields
    citizen_number VARCHAR(50) UNIQUE,
    garage_registration VARCHAR(50) UNIQUE,
    pan_number VARCHAR(50) UNIQUE,
    mechanic_certificate_url VARCHAR(500),
    garage_address VARCHAR(500),
    workshop_name VARCHAR(255),
    approved_by INTEGER REFERENCES users(id),
    approved_at TIMESTAMP WITH TIME ZONE,
    
    -- Password Reset
    reset_token_hash VARCHAR(255),
    reset_token_expires_at TIMESTAMP WITH TIME ZONE,
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_role CHECK (role IN ('owner', 'mechanic', 'admin')),
    CONSTRAINT chk_phone_format CHECK (phone ~ '^98\d{8}$')
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_is_approved ON users(is_approved) WHERE role = 'mechanic';
CREATE INDEX idx_users_citizen ON users(citizen_number) WHERE citizen_number IS NOT NULL;
```

**Key Points:**
- Single table for all roles (polymorphic design)
- Unique constraints on email, phone, and mechanic credentials
- Self-referencing FK for approval tracking
- Check constraints for data validation
- Partial indexes for performance

---

### 2. Vehicles Table

**Purpose**: Store vehicle information and ownership

```sql
CREATE TABLE vehicles (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Key
    owner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Basic Vehicle Info
    registration_number VARCHAR(50) UNIQUE NOT NULL,
    make VARCHAR(100) NOT NULL,
    model VARCHAR(100) NOT NULL,
    year INTEGER NOT NULL,
    color VARCHAR(50) NOT NULL,
    
    -- Vehicle Specifications
    vehicle_type VARCHAR(50) DEFAULT 'car',
    fuel_type VARCHAR(50) DEFAULT 'petrol',
    transmission VARCHAR(50) DEFAULT 'manual',
    
    -- Identification Numbers
    vin VARCHAR(17),
    engine_number VARCHAR(100),
    
    -- Electric Vehicle Specs
    battery_capacity_kwh DECIMAL(10,2),
    electric_range_km INTEGER,
    charging_port_type VARCHAR(50),
    fast_charging_supported BOOLEAN,
    motor_power_kw DECIMAL(10,2),
    
    -- Fuel Vehicle Specs
    engine_displacement_cc INTEGER,
    fuel_tank_capacity_l DECIMAL(10,2),
    mileage_kmpl DECIMAL(10,2),
    emission_standard VARCHAR(20),
    
    -- Odometer Tracking
    current_odometer INTEGER DEFAULT 0,
    
    -- Document Expiry Dates
    insurance_expiry DATE,
    pollution_expiry DATE,
    
    -- Photos
    primary_photo_url VARCHAR(500),
    
    -- Service Tracking
    last_service_date DATE,
    last_service_km INTEGER,
    next_service_date DATE,
    next_service_km INTEGER,
    
    -- QR Code
    qr_code_url VARCHAR(500),
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_year CHECK (year >= 1900 AND year <= EXTRACT(YEAR FROM NOW()) + 1),
    CONSTRAINT chk_vehicle_type CHECK (vehicle_type IN ('car', 'bike', 'scooter', 'truck', 'suv', 'other')),
    CONSTRAINT chk_fuel_type CHECK (fuel_type IN ('petrol', 'diesel', 'electric', 'hybrid', 'cng')),
    CONSTRAINT chk_transmission CHECK (transmission IN ('manual', 'automatic', 'cvt')),
    CONSTRAINT chk_odometer CHECK (current_odometer >= 0)
);

-- Indexes
CREATE INDEX idx_vehicles_owner ON vehicles(owner_id);
CREATE INDEX idx_vehicles_registration ON vehicles(registration_number);
CREATE INDEX idx_vehicles_vin ON vehicles(vin) WHERE vin IS NOT NULL;
CREATE INDEX idx_vehicles_type ON vehicles(vehicle_type);
CREATE INDEX idx_vehicles_fuel ON vehicles(fuel_type);
CREATE INDEX idx_vehicles_insurance_expiry ON vehicles(insurance_expiry) WHERE insurance_expiry IS NOT NULL;
CREATE INDEX idx_vehicles_next_service ON vehicles(next_service_date) WHERE next_service_date IS NOT NULL;
```

**Key Points:**
- Supports both EV and fuel vehicles
- Automatic document expiry tracking
- Service reminder system
- QR code integration
- Cascade delete when owner deleted

---

### 3. Service Records Table

**Purpose**: Track all vehicle service history

```sql
CREATE TABLE service_records (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Keys
    vehicle_id INTEGER NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    mechanic_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
    approver_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
    
    -- Service Details
    service_type VARCHAR(50) NOT NULL DEFAULT 'regular_service',
    description TEXT NOT NULL,
    service_notes TEXT,
    
    -- Costs
    cost_estimate DECIMAL(10,2),
    final_cost DECIMAL(10,2),
    payment_status VARCHAR(50) DEFAULT 'pending',
    
    -- Status Workflow
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    
    -- Dates
    service_date DATE,
    completion_date DATE,
    
    -- Odometer at Service
    odometer_reading INTEGER,
    
    -- Voice Processing
    voice_transcript TEXT,
    ai_parsed_data JSONB,
    confidence_score DECIMAL(5,4),
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    approved_at TIMESTAMP WITH TIME ZONE,
    
    -- Constraints
    CONSTRAINT chk_service_type CHECK (service_type IN (
        'regular_service', 'repair', 'inspection', 'warranty', 'emergency', 'custom'
    )),
    CONSTRAINT chk_status CHECK (status IN (
        'draft', 'pending_approval', 'approved', 'rejected', 'completed'
    )),
    CONSTRAINT chk_payment_status CHECK (payment_status IN (
        'pending', 'partial', 'paid', 'cancelled'
    )),
    CONSTRAINT chk_confidence CHECK (confidence_score >= 0 AND confidence_score <= 1)
);

-- Indexes
CREATE INDEX idx_services_vehicle ON service_records(vehicle_id);
CREATE INDEX idx_services_mechanic ON service_records(mechanic_id);
CREATE INDEX idx_services_status ON service_records(status);
CREATE INDEX idx_services_date ON service_records(service_date DESC);
CREATE INDEX idx_services_created ON service_records(created_at DESC);
CREATE INDEX idx_services_vehicle_status ON service_records(vehicle_id, status);
CREATE INDEX idx_services_ai_data ON service_records USING GIN(ai_parsed_data);
```

**Key Points:**
- Multi-stage workflow (draft → pending → approved/rejected → completed)
- JSONB for flexible AI-parsed data
- Voice transcript storage
- Cost tracking (estimate vs final)
- Payment status management

---

### 4. Service Parts Table

**Purpose**: Track parts used in services

```sql
CREATE TABLE service_parts (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Keys
    service_id INTEGER NOT NULL REFERENCES service_records(id) ON DELETE CASCADE,
    installed_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
    
    -- Part Details
    part_name VARCHAR(255) NOT NULL,
    part_number VARCHAR(100),
    quantity INTEGER NOT NULL DEFAULT 1,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    
    -- Installation Notes
    installation_notes TEXT,
    
    -- Warranty
    warranty_months INTEGER,
    warranty_start_date DATE,
    
    -- Timestamp
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_quantity CHECK (quantity > 0),
    CONSTRAINT chk_price CHECK (unit_price >= 0 AND total_price >= 0)
);

-- Indexes
CREATE INDEX idx_parts_service ON service_parts(service_id);
CREATE INDEX idx_parts_installed_by ON service_parts(installed_by);
```

**Key Points:**
- Linked to service records
- Warranty tracking
- Price calculation (unit × quantity)
- Installer attribution

---

### 5. Vehicle Photos Table

**Purpose**: Store vehicle photo metadata

```sql
CREATE TABLE vehicle_photos (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Keys
    vehicle_id INTEGER NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    uploaded_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
    
    -- Photo Details
    photo_url VARCHAR(500) NOT NULL,
    caption VARCHAR(500),
    is_primary BOOLEAN DEFAULT FALSE,
    
    -- File Metadata
    file_size BIGINT,
    file_type VARCHAR(100),
    width INTEGER,
    height INTEGER,
    
    -- Timestamp
    uploaded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_file_size CHECK (file_size > 0),
    CONSTRAINT chk_dimensions CHECK (width > 0 AND height > 0)
);

-- Indexes
CREATE INDEX idx_photos_vehicle ON vehicle_photos(vehicle_id);
CREATE INDEX idx_photos_primary ON vehicle_photos(vehicle_id, is_primary) WHERE is_primary = TRUE;
CREATE INDEX idx_photos_uploaded_at ON vehicle_photos(uploaded_at DESC);
```

**Key Points:**
- Multiple photos per vehicle
- Primary photo flag
- File metadata storage
- Automatic cleanup on vehicle deletion

---

### 6. Vehicle Access Requests Table

**Purpose**: Manage mechanic access to customer vehicles

```sql
CREATE TABLE vehicle_access_requests (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Keys
    mechanic_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    vehicle_id INTEGER NOT NULL REFERENCES vehicles(id) ON DELETE CASCADE,
    owner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Request Details
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    message VARCHAR(500),
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    approved_at TIMESTAMP WITH TIME ZONE,
    
    -- Constraints
    CONSTRAINT chk_access_status CHECK (status IN ('pending', 'approved', 'rejected')),
    CONSTRAINT unique_access_request UNIQUE (mechanic_id, vehicle_id)
);

-- Indexes
CREATE INDEX idx_access_mechanic ON vehicle_access_requests(mechanic_id);
CREATE INDEX idx_access_vehicle ON vehicle_access_requests(vehicle_id);
CREATE INDEX idx_access_owner ON vehicle_access_requests(owner_id);
CREATE INDEX idx_access_status ON vehicle_access_requests(status);
CREATE INDEX idx_access_pending ON vehicle_access_requests(owner_id, status) 
    WHERE status = 'pending';
```

**Key Points:**
- Unique constraint prevents duplicate requests
- Three-way relationship (mechanic, vehicle, owner)
- Status tracking
- Optional message from mechanic

---

### 7. Notifications Table

**Purpose**: Store push notification tokens and history

```sql
CREATE TABLE notifications (
    -- Primary Key
    id SERIAL PRIMARY KEY,
    
    -- Foreign Key
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Notification Details
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    type VARCHAR(50) NOT NULL,
    
    -- Status
    is_read BOOLEAN DEFAULT FALSE,
    
    -- FCM Token (for push)
    fcm_token VARCHAR(500),
    
    -- Metadata
    metadata JSONB,
    
    -- Timestamp
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_notification_type CHECK (type IN (
        'service_approved', 'service_rejected', 'access_request',
        'document_expiry', 'payment_received', 'general'
    ))
);

-- Indexes
CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_unread ON notifications(user_id, is_read) WHERE is_read = FALSE;
CREATE INDEX idx_notifications_created ON notifications(created_at DESC);
CREATE INDEX idx_notifications_type ON notifications(type);
```

**Key Points:**
- Notification history
- Read/unread tracking
- FCM token for push delivery
- JSONB for flexible metadata

---

### 8. FCM Tokens Table (Optional - Separate for scalability)

```sql
CREATE TABLE fcm_tokens (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(500) NOT NULL UNIQUE,
    device_type VARCHAR(50),  -- ios, android
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_used_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT unique_user_device UNIQUE (user_id, device_type)
);

CREATE INDEX idx_fcm_user ON fcm_tokens(user_id);
CREATE INDEX idx_fcm_active ON fcm_tokens(is_active) WHERE is_active = TRUE;
```

---

## 🚀 Indexes & Performance

### Critical Indexes Summary

```sql
-- User lookups
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);

-- Vehicle searches
CREATE INDEX idx_vehicles_registration ON vehicles(registration_number);
CREATE INDEX idx_vehicles_owner ON vehicles(owner_id);

-- Service queries
CREATE INDEX idx_services_vehicle ON service_records(vehicle_id);
CREATE INDEX idx_services_status ON service_records(status);
CREATE INDEX idx_services_date ON service_records(service_date DESC);

-- Access requests
CREATE INDEX idx_access_pending ON vehicle_access_requests(owner_id, status) 
    WHERE status = 'pending';

-- Notifications
CREATE INDEX idx_notifications_unread ON notifications(user_id, is_read) 
    WHERE is_read = FALSE;
```

### Composite Indexes for Common Queries

```sql
-- Owner viewing their vehicles with status
CREATE INDEX idx_vehicles_owner_created ON vehicles(owner_id, created_at DESC);

-- Mechanic viewing their services by date
CREATE INDEX idx_services_mechanic_date ON service_records(mechanic_id, service_date DESC);

-- Pending access requests for owner
CREATE INDEX idx_access_owner_pending ON vehicle_access_requests(owner_id, created_at DESC)
    WHERE status = 'pending';

-- Approved services for vehicle history
CREATE INDEX idx_services_vehicle_approved ON service_records(vehicle_id, service_date DESC)
    WHERE status = 'approved';
```

### Partial Indexes for Filtered Queries

```sql
-- Only index active mechanics
CREATE INDEX idx_mechanics_approved ON users(id) 
    WHERE role = 'mechanic' AND is_approved = TRUE;

-- Only index unexpired documents
CREATE INDEX idx_vehicles_insurance_expiring ON vehicles(insurance_expiry)
    WHERE insurance_expiry > NOW() AND insurance_expiry < NOW() + INTERVAL '90 days';

-- Only index draft services
CREATE INDEX idx_draft_services ON service_records(mechanic_id, created_at DESC)
    WHERE status = 'draft';
```

### GIN Indexes for JSONB

```sql
-- Fast queries on AI-parsed service data
CREATE INDEX idx_services_ai_parsed ON service_records USING GIN(ai_parsed_data);

-- Example query using GIN index:
SELECT * FROM service_records
WHERE ai_parsed_data @> '{"service_type": "oil_change"}';
```

---

## 🔗 Relationships & Foreign Keys

### Relationship Diagram

```
Users (1) ────── (M) Vehicles
  │                    │
  │                    │
  │                    └── (M) VehiclePhotos
  │                    │
  │                    └── (M) ServiceRecords
  │                           │
  │                           └── (M) ServiceParts
  │
  └── (M) ServiceRecords (as mechanic)
  │
  └── (M) ServiceRecords (as approver)
  │
  └── (M) AccessRequests (as mechanic)
  │
  └── (M) AccessRequests (as owner)
  │
  └── (M) Notifications
```

### Cascade Rules

| Parent | Child | On Delete | Reason |
|--------|-------|-----------|--------|
| User | Vehicles | CASCADE | Remove all vehicles when user deleted |
| User | ServiceRecords | SET NULL | Preserve history, remove mechanic link |
| Vehicle | ServiceRecords | CASCADE | Services meaningless without vehicle |
| Vehicle | VehiclePhotos | CASCADE | Photos belong to vehicle |
| Vehicle | AccessRequests | CASCADE | Access tied to vehicle |
| ServiceRecord | ServiceParts | CASCADE | Parts belong to service |

---

## 🔄 Migration Strategy

### Using Alembic for Migrations

#### 1. Initialize Alembic

```bash
cd backend
alembic init alembic
```

#### 2. Configure alembic.ini

```ini
[alembic]
script_location = alembic
sqlalchemy.url = postgresql+asyncpg://user:pass@localhost/autocare_db

[loggers]
keys = root,sqlalchemy,alembic
```

#### 3. Create Migration Script

```python
# alembic/versions/001_create_initial_tables.py
"""Create initial tables

Revision ID: 001
Revises: 
Create Date: 2026-04-26

"""
from alembic import op
import sqlalchemy as sa

def upgrade():
    # Create users table
    op.create_table('users',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('email', sa.String(255), unique=True, nullable=False),
        sa.Column('phone', sa.String(20), unique=True, nullable=False),
        sa.Column('password_hash', sa.String(255), nullable=False),
        sa.Column('full_name', sa.String(255), nullable=False),
        sa.Column('role', sa.String(50), nullable=False, server_default='owner'),
        sa.Column('is_active', sa.Boolean, server_default='true'),
        sa.Column('is_verified', sa.Boolean, server_default='false'),
        sa.Column('is_approved', sa.Boolean, server_default='true'),
        sa.Column('profile_pic_url', sa.String(500)),
        sa.Column('address', sa.String(500)),
        sa.Column('city', sa.String(100)),
        sa.Column('state', sa.String(100)),
        sa.Column('citizen_number', sa.String(50), unique=True),
        sa.Column('garage_registration', sa.String(50), unique=True),
        sa.Column('pan_number', sa.String(50), unique=True),
        sa.Column('garage_address', sa.String(500)),
        sa.Column('workshop_name', sa.String(255)),
        sa.Column('approved_by', sa.Integer, sa.ForeignKey('users.id')),
        sa.Column('approved_at', sa.DateTime(timezone=True)),
        sa.Column('reset_token_hash', sa.String(255)),
        sa.Column('reset_token_expires_at', sa.DateTime(timezone=True)),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
    )
    
    # Create vehicles table
    op.create_table('vehicles',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('owner_id', sa.Integer, sa.ForeignKey('users.id', ondelete='CASCADE'), nullable=False),
        sa.Column('registration_number', sa.String(50), unique=True, nullable=False),
        sa.Column('make', sa.String(100), nullable=False),
        sa.Column('model', sa.String(100), nullable=False),
        sa.Column('year', sa.Integer, nullable=False),
        sa.Column('color', sa.String(50), nullable=False),
        sa.Column('vehicle_type', sa.String(50), server_default='car'),
        sa.Column('fuel_type', sa.String(50), server_default='petrol'),
        sa.Column('transmission', sa.String(50), server_default='manual'),
        sa.Column('vin', sa.String(17)),
        sa.Column('engine_number', sa.String(100)),
        sa.Column('battery_capacity_kwh', sa.Numeric(10, 2)),
        sa.Column('electric_range_km', sa.Integer),
        sa.Column('charging_port_type', sa.String(50)),
        sa.Column('fast_charging_supported', sa.Boolean),
        sa.Column('motor_power_kw', sa.Numeric(10, 2)),
        sa.Column('engine_displacement_cc', sa.Integer),
        sa.Column('fuel_tank_capacity_l', sa.Numeric(10, 2)),
        sa.Column('mileage_kmpl', sa.Numeric(10, 2)),
        sa.Column('emission_standard', sa.String(20)),
        sa.Column('current_odometer', sa.Integer, server_default='0'),
        sa.Column('insurance_expiry', sa.Date),
        sa.Column('pollution_expiry', sa.Date),
        sa.Column('primary_photo_url', sa.String(500)),
        sa.Column('last_service_date', sa.Date),
        sa.Column('last_service_km', sa.Integer),
        sa.Column('next_service_date', sa.Date),
        sa.Column('next_service_km', sa.Integer),
        sa.Column('qr_code_url', sa.String(500)),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
    )
    
    # Create service_records table
    op.create_table('service_records',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('vehicle_id', sa.Integer, sa.ForeignKey('vehicles.id', ondelete='CASCADE'), nullable=False),
        sa.Column('mechanic_id', sa.Integer, sa.ForeignKey('users.id', ondelete='SET NULL')),
        sa.Column('approver_id', sa.Integer, sa.ForeignKey('users.id', ondelete='SET NULL')),
        sa.Column('service_type', sa.String(50), nullable=False, server_default='regular_service'),
        sa.Column('description', sa.Text, nullable=False),
        sa.Column('service_notes', sa.Text),
        sa.Column('cost_estimate', sa.Numeric(10, 2)),
        sa.Column('final_cost', sa.Numeric(10, 2)),
        sa.Column('payment_status', sa.String(50), server_default='pending'),
        sa.Column('status', sa.String(50), nullable=False, server_default='draft'),
        sa.Column('service_date', sa.Date),
        sa.Column('completion_date', sa.Date),
        sa.Column('odometer_reading', sa.Integer),
        sa.Column('voice_transcript', sa.Text),
        sa.Column('ai_parsed_data', sa.JSON),
        sa.Column('confidence_score', sa.Numeric(5, 4)),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column('approved_at', sa.DateTime(timezone=True)),
    )
    
    # Create indexes
    op.create_index('idx_users_email', 'users', ['email'])
    op.create_index('idx_users_phone', 'users', ['phone'])
    op.create_index('idx_vehicles_owner', 'vehicles', ['owner_id'])
    op.create_index('idx_vehicles_registration', 'vehicles', ['registration_number'])
    op.create_index('idx_services_vehicle', 'service_records', ['vehicle_id'])
    op.create_index('idx_services_status', 'service_records', ['status'])

def downgrade():
    op.drop_index('idx_services_status')
    op.drop_index('idx_services_vehicle')
    op.drop_index('idx_vehicles_registration')
    op.drop_index('idx_vehicles_owner')
    op.drop_index('idx_users_phone')
    op.drop_index('idx_users_email')
    op.drop_table('service_records')
    op.drop_table('vehicles')
    op.drop_table('users')
```

#### 4. Run Migrations

```bash
# Generate migration automatically
alembic revision --autogenerate -m "Create initial tables"

# Apply migration
alembic upgrade head

# Rollback one version
alembic downgrade -1

# View migration history
alembic history
```

---

## 📈 Database Optimization Tips

### 1. Connection Pooling

```python
# Optimize pool settings
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,              # Persistent connections
    max_overflow=10,           # Burst capacity
    pool_timeout=30,           # Wait timeout
    pool_recycle=3600,         # Recycle after 1 hour
    pool_pre_ping=True,        # Health check
)
```

### 2. Query Optimization

```python
# Use eager loading to avoid N+1
result = await db.execute(
    select(Vehicle)
    .options(
        selectinload(Vehicle.owner),
        selectinload(Vehicle.photos),
        joinedload(Vehicle.service_records)
    )
    .where(Vehicle.owner_id == user_id)
)
```

### 3. Batch Operations

```python
# Bulk insert
db.add_all([Vehicle(**data) for data in vehicles_data])
await db.commit()

# Bulk update
await db.execute(
    update(Vehicle)
    .where(Vehicle.id.in_(vehicle_ids))
    .values(updated_at=datetime.utcnow())
)
```

### 4. Caching Strategy

```python
# Cache frequently accessed data
@cache.cached(timeout=300, key_prefix='vehicle_{vehicle_id}')
async def get_vehicle_details(vehicle_id: int):
    # Fetch from database
    pass
```

### 5. Read Replicas (Future Scaling)

```python
# Separate read/write databases
write_engine = create_async_engine(WRITE_DB_URL)
read_engine = create_async_engine(READ_DB_URL)

# Use write_engine for mutations
# Use read_engine for queries
```

---

## 🔒 Security Considerations

### 1. SQL Injection Prevention
- ✅ Always use ORM (SQLAlchemy)
- ✅ Never concatenate SQL strings
- ✅ Use parameterized queries

### 2. Data Validation
- ✅ Check constraints in database
- ✅ Validate in Pydantic schemas
- ✅ Sanitize inputs

### 3. Access Control
- ✅ Row-level security policies
- ✅ Validate ownership in queries
- ✅ Use foreign keys for referential integrity

### 4. Encryption
- ✅ Encrypt sensitive data at rest
- ✅ Use HTTPS for data in transit
- ✅ Hash passwords with bcrypt/argon2

---

## 📊 Monitoring & Maintenance

### 1. Database Metrics to Track

```sql
-- Connection count
SELECT count(*) FROM pg_stat_activity;

-- Slow queries
SELECT query, mean_time, calls
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Table sizes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS size
FROM pg_tables
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;

-- Index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

### 2. Regular Maintenance Tasks

```bash
# Vacuum analyze (update statistics)
VACUUM ANALYZE;

# Reindex if needed
REINDEX DATABASE autocare_db;

# Check for bloat
SELECT * FROM pg_stat_user_tables WHERE n_dead_tup > 1000;
```

### 3. Backup Strategy

```bash
# Daily backup
pg_dump -h localhost -U user -d autocare_db -F c -f backup_$(date +%Y%m%d).dump

# Restore
pg_restore -h localhost -U user -d autocare_db backup_20260426.dump
```

---

## ✅ Database Checklist

Before going live:

- [ ] All tables created with proper constraints
- [ ] Indexes added for critical queries
- [ ] Foreign keys configured with correct cascade rules
- [ ] Migrations tested (upgrade and downgrade)
- [ ] Connection pooling configured
- [ ] Backup strategy in place
- [ ] Monitoring queries set up
- [ ] Test data seeded
- [ ] Performance tested with realistic data volumes
- [ ] Security audit completed

---

**Next Step**: Review [04_Authentication_And_Authorization.md](./04_Authentication_And_Authorization.md) for complete auth system implementation.
