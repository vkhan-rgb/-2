# QR Code Management System - API Documentation

## 🔐 Authentication

All API endpoints (except register/login) require JWT token in Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

## 🎯 QR Code API Endpoints

### 1. Create QR Code
**POST** `/api/qr-codes`

Creates a new QR code with full customization options.

**Request Body:**
```json
{
  "name": "My QR Code",
  "destinationUrl": "https://example.com",
  "category": "website",
  "logo": "data:image/png;base64,...", // Optional base64 encoded logo
  
  // Pattern customization
  "dotsColor": "#000000",
  "dotsType": "square", // square, rounded, classy, classy-rounded, extra-rounded, dots
  
  // Background
  "backgroundColorSolid": "#FFFFFF",
  "backgroundGradientType": "linear", // linear, radial (optional)
  "backgroundGradientColor1": "#FF0000", // Optional gradient color 1
  "backgroundGradientColor2": "#0000FF", // Optional gradient color 2
  
  // Corner squares (outer eye patterns)
  "cornerSquareColor": "#000000",
  "cornerSquareType": "square", // square, extra-rounded, dot
  "cornerSquareGradientType": "linear", // Optional
  "cornerSquareGradientColor1": "#FF0000", // Optional
  "cornerSquareGradientColor2": "#0000FF", // Optional
  
  // Corner dots (inner eye patterns)
  "cornerDotColor": "#000000",
  "cornerDotType": "square", // square, dot, rounded
  "cornerDotGradientType": "radial", // Optional
  "cornerDotGradientColor1": "#FF0000", // Optional
  "cornerDotGradientColor2": "#0000FF", // Optional
  
  // Error correction and logo settings
  "errorCorrectionLevel": "M", // L, M, Q, H
  "logoSize": 50, // Logo size in percentage (0-100)
  "logoBackgroundColor": "#FFFFFF",
  "logoMargin": 0, // Logo margin in pixels
  "removeLogoBg": false, // Remove logo background
  
  // Dimensions
  "width": 300,
  "height": 300,
  "margin": 0
}
```

**Response:**
```json
{
  "id": "8f089b00-5430-4230-b413-d100649827d8",
  "userId": "fc1bf65b-7442-456c-a39f-a27585401ff5",
  "name": "My QR Code",
  "destinationUrl": "https://example.com",
  "shortCode": "8f089b00",
  "category": "website",
  "scanCount": 0,
  "isActive": true,
  "createdAt": "2024-01-01T00:00:00Z",
  // ... all styling properties
}
```

### 2. Update QR Code (Full Update)
**PUT** `/api/qr-codes/:id`

Updates all fields of an existing QR code.

**Request Body:** Same as create request
**Response:** Updated QR code object

### 3. Update QR Code (Partial Update)
**PATCH** `/api/qr-codes/:id`

Updates specific fields of an existing QR code.

**Request Body (Example):**
```json
{
  "name": "Updated QR Code Name",
  "dotsColor": "#FF0000",
  "backgroundColorSolid": "#00FF00"
}
```

### 4. Get User's QR Codes
**GET** `/api/qr-codes`

Returns all QR codes for the authenticated user.

**Response:**
```json
[
  {
    "id": "8f089b00-5430-4230-b413-d100649827d8",
    "name": "My QR Code",
    "destinationUrl": "https://example.com",
    "shortCode": "8f089b00",
    "scanCount": 42,
    "isActive": true,
    "createdAt": "2024-01-01T00:00:00Z"
    // ... all styling properties
  }
]
```

### 5. Delete QR Code
**DELETE** `/api/qr-codes/:id`

Deletes a QR code (user must own it).

**Response:**
```json
{
  "message": "QR code deleted successfully"
}
```

### 6. QR Code Access (Public)
**GET** `/qr/:shortCode`

Public endpoint for QR code scanning - redirects to destination URL.

## 🔧 QR Code Styling Options

### Dots Type Options:
- `square` - Standard square dots
- `rounded` - Rounded corners
- `classy` - Elegant style
- `classy-rounded` - Elegant with rounded corners
- `extra-rounded` - Maximum rounding
- `dots` - Circular dots

### Corner Square Types:
- `square` - Standard square corners
- `extra-rounded` - Heavily rounded corners
- `dot` - Circular corner squares

### Corner Dot Types:
- `square` - Square inner dots
- `dot` - Circular inner dots
- `rounded` - Rounded inner dots

### Error Correction Levels:
- `L` - Low (~7% recovery)
- `M` - Medium (~15% recovery) - **Default**
- `Q` - Quartile (~25% recovery)
- `H` - High (~30% recovery)

### Gradient Types:
- `linear` - Linear gradient
- `radial` - Radial gradient

## 👤 User Authentication & Management

### Register
**POST** `/api/auth/register`
```json
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

### Login
**POST** `/api/auth/login`
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Get Current User
**GET** `/api/auth/me`

### Update Profile
**PUT** `/api/auth/profile`
```json
{
  "fullName": "John Updated",
  "email": "john.updated@example.com"
}
```

### Change Password
**PUT** `/api/auth/change-password`
```json
{
  "currentPassword": "oldpassword",
  "newPassword": "newpassword123"
}
```

### Logout
**POST** `/api/auth/logout`

## 🔑 Admin Endpoints (Requires Admin Role)

### User Management

#### Get All Users
**GET** `/api/admin/users`

#### Update User
**PUT** `/api/admin/users/:userId`
```json
{
  "fullName": "Updated Name",
  "email": "new@email.com",
  "role": "admin", // user or admin
  "qrCodeQuota": 50
}
```

#### Delete User
**DELETE** `/api/admin/users/:userId`

#### Reset User Password
**POST** `/api/admin/users/:userId/reset-password`

### Activation Keys Management

#### Get Activation Keys
**GET** `/api/admin/activation-keys`

#### Create Activation Key
**POST** `/api/admin/activation-keys`
```json
{
  "qrCodeQuantity": 25,
  "expiresAt": "2024-12-31T23:59:59Z" // Optional
}
```

### Notifications Management

#### Create Notification
**POST** `/api/admin/notifications`
```json
{
  "title": "System Maintenance",
  "message": "Scheduled maintenance tonight at 2 AM",
  "type": "warning", // info, success, warning, error
  "isGlobal": true, // true for all users, false for specific user
  "userId": "user-id" // Required if isGlobal is false
}
```

#### Delete Notification
**DELETE** `/api/admin/notifications/:id`

### Admin Monitoring & Security

#### Get Admin Activity Logs
**GET** `/api/admin/activity-logs?adminId=<id>&limit=100`

Returns detailed logs of all admin activities:
```json
[
  {
    "id": "log-id",
    "adminId": "admin-user-id",
    "adminName": "Admin Name",
    "adminEmail": "admin@example.com",
    "sessionId": "session-id",
    "action": "create", // login, logout, create, update, delete, view, reset_password
    "resource": "activation_keys", // users, activation_keys, notifications, auth
    "resourceId": "resource-id",
    "details": {
      "method": "POST",
      "path": "/api/admin/activation-keys",
      "device": "Desktop",
      "browser": "Chrome",
      "os": "Windows"
    },
    "ipAddress": "192.168.1.1",
    "userAgent": "Mozilla/5.0...",
    "createdAt": "2024-01-01T00:00:00Z"
  }
]
```

#### Get Active Admin Sessions
**GET** `/api/admin/sessions?adminId=<id>`

Returns active admin sessions:
```json
[
  {
    "id": "session-id",
    "adminId": "admin-user-id",
    "sessionToken": "jwt-token",
    "ipAddress": "192.168.1.1",
    "userAgent": "Mozilla/5.0...",
    "country": "USA",
    "city": "New York",
    "device": "Desktop",
    "browser": "Chrome",
    "os": "Windows",
    "isActive": true,
    "lastActivity": "2024-01-01T00:30:00Z",
    "createdAt": "2024-01-01T00:00:00Z"
  }
]
```

#### Get Admin Statistics
**GET** `/api/admin/admin-stats`

Returns admin monitoring statistics:
```json
{
  "totalSessions": 15,
  "activeSessions": 3,
  "recentActivities": 42, // Last 24 hours
  "uniqueAdmins": 5
}
```

### System Statistics

#### Get System Stats
**GET** `/api/admin/stats`
```json
{
  "totalUsers": 150,
  "totalQrCodes": 1250,
  "totalScans": 5420,
  "totalActivationKeys": 25
}
```

## 📊 Analytics Endpoints

#### Get User Analytics Dashboard
**GET** `/api/analytics/dashboard`

#### Get Chart Analytics
**GET** `/api/analytics/charts/:period` (7d, 30d, 90d)

#### Get QR Code Analytics
**GET** `/api/analytics/qr-code/:id`

## 📬 Notifications

#### Get User Notifications
**GET** `/api/notifications`

#### Mark Notification as Read
**PUT** `/api/notifications/:id/read`

#### Mark All Notifications as Read
**PUT** `/api/notifications/read-all`

## 🚀 Activation Keys

#### Use Activation Key
**POST** `/api/activation-keys/use`
```json
{
  "keyCode": "ABCD-1234-EFGH-5678"
}
```

## 🛡️ Security Features

### Admin Activity Tracking
- All admin actions are automatically logged
- IP address and device information tracked
- Session management with automatic logout
- Individual admin authentication monitoring

### QR Code Security
- User ownership verification for all operations
- Quota management to prevent abuse
- Activation key system for controlled access

### Authentication Security
- JWT token-based authentication
- Password hashing with bcrypt
- Session tracking for admins
- Automatic session cleanup

## 📝 Error Responses

All endpoints return consistent error responses:

```json
{
  "message": "Error description",
  "error": "Additional error details" // Optional
}
```

Common HTTP status codes:
- `200` - Success
- `400` - Bad Request / Validation Error
- `401` - Unauthorized (missing/invalid token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error