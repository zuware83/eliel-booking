# توثيق API - وكالة إيلل للحجوزات

## معلومات الاتصال
```
Base URL: http://localhost:5000/api
Version: v1
Content-Type: application/json
```

## المصادقة
استخدم JWT Token في رأس الطلب:
```
Authorization: Bearer {token}
```

---

## نقاط النهاية (Endpoints)

### 1. المصادقة (Authentication)

#### تسجيل مستخدم جديد
```http
POST /auth/register
Content-Type: application/json

{
  "firstname": "أحمد",
  "lastname": "محمد",
  "email": "ahmad@example.com",
  "password": "password123",
  "phone": "0914442464",
  "role": "user"
}

Response (201):
{
  "success": true,
  "message": "تم التسجيل بنجاح",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "_id": "...",
    "email": "ahmad@example.com",
    "role": "user"
  }
}
```

#### تسجيل الدخول
```http
POST /auth/login
Content-Type: application/json

{
  "email": "ahmad@example.com",
  "password": "password123"
}

Response (200):
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": { ... }
}
```

#### تسجيل الدخول عبر Google
```http
POST /auth/google
Content-Type: application/json

{
  "googleToken": "google_id_token"
}

Response (200):
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": { ... }
}
```

---

### 2. المستخدمون (Users)

#### الحصول على ملف المستخدم
```http
GET /users/profile
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "user": {
    "_id": "...",
    "email": "ahmad@example.com",
    "firstname": "أحمد",
    "lastname": "محمد"
  }
}
```

#### تحديث ملف المستخدم
```http
PUT /users/profile
Authorization: Bearer {token}
Content-Type: application/json

{
  "firstname": "أحمد",
  "phone": "0914442464",
  "city": "زوارة",
  "address": "شارع المحطة"
}

Response (200):
{
  "success": true,
  "user": { ... }
}
```

---

### 3. العقارات (Properties)

#### إضافة عقار جديد
```http
POST /properties
Authorization: Bearer {token}
Content-Type: multipart/form-data

{
  "name": "شالية فاخرة بزوارة",
  "description": "شالية فاخرة على البحر مع مسبح خاص",
  "type": "شالية",
  "city": "زوارة",
  "address": "جنوب المدينة",
  "latitude": "32.7403",
  "longitude": "25.1024",
  "images": [file1, file2, ...],
  "capacity": 10,
  "bedrooms": 3,
  "bathrooms": 2,
  "amenities": ["مسبح", "واي فاي", "تكييف"],
  "basePrice": 500,
  "minNights": 1,
  "maxNights": 30,
  "checkInTime": "14:00",
  "checkOutTime": "11:00"
}

Response (201):
{
  "success": true,
  "message": "تم إضافة العقار بنجاح",
  "property": { ... }
}
```

#### الحصول على جميع العقارات
```http
GET /properties?city=زوارة&type=شالية&page=1&limit=10

Response (200):
{
  "success": true,
  "total": 50,
  "page": 1,
  "properties": [ ... ]
}
```

#### الحصول على عقار معين
```http
GET /properties/{propertyId}

Response (200):
{
  "success": true,
  "property": { ... }
}
```

#### تحديث عقار
```http
PUT /properties/{propertyId}
Authorization: Bearer {token}
Content-Type: multipart/form-data

{
  "name": "...",
  "description": "..."
}

Response (200):
{
  "success": true,
  "property": { ... }
}
```

#### حذف عقار
```http
DELETE /properties/{propertyId}
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "message": "تم حذف العقار بنجاح"
}
```

---

### 4. الحجوزات (Bookings)

#### إنشاء حجز جديد
```http
POST /bookings
Authorization: Bearer {token}
Content-Type: application/json

{
  "propertyId": "...",
  "checkInDate": "2026-05-10T14:00:00Z",
  "checkOutDate": "2026-05-15T11:00:00Z",
  "numberOfGuests": 5,
  "guestName": "أحمد محمد",
  "guestEmail": "ahmad@example.com",
  "guestPhone": "0914442464",
  "guestNotes": "لدي حيوان أليف"
}

Response (201):
{
  "success": true,
  "message": "تم إنشاء الحجز بنجاح",
  "booking": {
    "_id": "...",
    "bookingCode": "ELB20260510001",
    "totalPrice": 2500,
    "finalAmount": 2500,
    "status": "pending"
  }
}
```

#### الحصول على حجوزات المستخدم
```http
GET /bookings/my-bookings
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "bookings": [ ... ]
}
```

#### تأكيد الحجز
```http
PUT /bookings/{bookingId}/confirm
Authorization: Bearer {token}
Content-Type: application/json

{
  "paymentStatus": "completed",
  "transactionId": "TXN-123456"
}

Response (200):
{
  "success": true,
  "booking": { ... },
  "message": "سيتم إرسال الفاتورة إلى بريدك الإلكتروني"
}
```

#### رفض الحجز
```http
PUT /bookings/{bookingId}/reject
Authorization: Bearer {token}
Content-Type: application/json

{
  "rejectionReason": "العقار غير متاح في هذا التاريخ"
}

Response (200):
{
  "success": true,
  "booking": { ... }
}
```

---

### 5. قاعدة التسعير (Pricing Rules)

#### إضافة قاعدة تسعير
```http
POST /pricing-rules
Authorization: Bearer {token}
Content-Type: application/json

{
  "propertyId": "...",
  "type": "weekend",
  "weekendDays": [4, 5],
  "weekendPrice": 800,
  "mustSelectBoth": true
}

Response (201):
{
  "success": true,
  "pricingRule": { ... }
}
```

#### الحصول على قواعد التسعير
```http
GET /pricing-rules/{propertyId}
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "pricingRules": [ ... ]
}
```

---

### 6. لوحة تحكم الإدمن (Admin Dashboard)

#### إحصائيات عامة
```http
GET /admin/statistics
Authorization: Bearer {admin_token}

Response (200):
{
  "success": true,
  "statistics": {
    "totalUsers": 500,
    "totalProperties": 150,
    "totalBookings": 1000,
    "totalRevenue": 50000,
    "pendingApprovals": 10
  }
}
```

#### الموافقة على عقار
```http
PUT /admin/properties/{propertyId}/approve
Authorization: Bearer {admin_token}
Content-Type: application/json

Response (200):
{
  "success": true,
  "property": { ... }
}
```

#### الحسابات المالية
```http
GET /admin/financial-accounts?status=open&page=1&limit=10
Authorization: Bearer {admin_token}

Response (200):
{
  "success": true,
  "accounts": [ ... ]
}
```

#### إغلاق الحساب المالي
```http
PUT /admin/financial-accounts/{accountId}/close
Authorization: Bearer {admin_token}
Content-Type: application/json

{
  "paymentMethod": "bank_transfer",
  "paymentAmount": 10000,
  "notes": "تم الدفع"
}

Response (200):
{
  "success": true,
  "account": { ... }
}
```

---

### 7. الفواتير (Invoices)

#### الحصول على فاتورة
```http
GET /invoices/{invoiceId}
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "invoice": { ... }
}
```

#### إعادة إرسال الفاتورة
```http
POST /invoices/{invoiceId}/resend
Authorization: Bearer {token}

Response (200):
{
  "success": true,
  "message": "تم إرسال الفاتورة بنجاح"
}
```

---

## رموز الأخطاء (Error Codes)

| الكود | الرسالة | الحل |
|------|--------|------|
| 400 | طلب غير صحيح | تحقق من صحة البيانات المرسلة |
| 401 | غير مصرح | قم بتسجيل الدخول أولاً |
| 403 | محظور | لا توجد صلاحيات كافية |
| 404 | لم يتم العثور عليه | تحقق من المعرفات |
| 409 | تضارب | البيانات موجودة بالفعل |
| 429 | عدد الطلبات كثير جداً | انتظر قبل إرسال طلب جديد |
| 500 | خطأ في الخادم | حاول مرة أخرى لاحقاً |

## أمثلة الأخطاء

```javascript
// خطأ في التحقق
{
  "success": false,
  "message": "البريد الإلكتروني مطلوب",
  "errors": [
    {
      "field": "email",
      "message": "البريد الإلكتروني غير صحيح"
    }
  ]
}

// خطأ في المصادقة
{
  "success": false,
  "message": "بيانات الدخول غير صحيحة"
}

// خطأ في الصلاحيات
{
  "success": false,
  "message": "ليس لديك صلاحيات لتنفيذ هذا الإجراء"
}
```
