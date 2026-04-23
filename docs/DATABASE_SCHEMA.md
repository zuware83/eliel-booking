# هيكل قاعدة البيانات - وكالة إيلل للحجوزات

## مخطط قاعدة البيانات

### 1. مجموعة Users (المستخدمون)

```javascript
{
  _id: ObjectId,
  firstname: String (required),
  lastname: String (required),
  email: String (required, unique),
  phone: String,
  password: String (hashed, required if not Google OAuth),
  avatar: String (URL),
  role: String (enum: ['user', 'property_owner', 'admin', 'supervisor']),
  verified: Boolean (default: false),
  verificationToken: String,
  resetPasswordToken: String,
  resetPasswordExpires: Date,
  googleId: String (unique, sparse),
  
  // معلومات شخصية
  city: String,
  address: String,
  idNumber: String,
  
  // معلومات البنك (لأصحاب العقارات)
  bankAccount: String,
  bankName: String,
  
  status: String (enum: ['active', 'inactive', 'suspended']),
  lastLogin: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 2. مجموعة Properties (العقارات)

```javascript
{
  _id: ObjectId,
  ownerId: ObjectId (ref: Users, required),
  name: String (required),
  description: String,
  type: String (enum: ['استراحة', 'شالية', 'قرية سياحية', 'إقامة', 'منتجع'], required),
  city: String (required),
  address: String (required),
  
  // الموقع الجغرافي
  location: {
    type: 'Point',
    coordinates: [longitude, latitude]
  },
  
  // الصور والتفاصيل
  images: [String], // URLs
  capacity: Number, // عدد الأشخاص
  bedrooms: Number,
  bathrooms: Number,
  amenities: [String], // المرافق والخدمات
  rules: String, // القواعس
  checkInTime: String, // مثل "14:00"
  checkOutTime: String, // مثل "11:00"
  
  // التسعير
  basePrice: Number (required), // السعر الأساسي للليلة
  minNights: Number (default: 1),
  maxNights: Number,
  depositRequired: Boolean (default: false),
  depositAmount: Number,
  
  // السياسات
  cancellationPolicy: String,
  cleaningFee: Number,
  serviceFee: Number,
  
  // الحالة
  status: String (enum: ['active', 'inactive', 'pending', 'rejected'], default: 'pending'),
  approvedBy: ObjectId (ref: Users), // الإدمن الذي وافق عليه
  rejectionReason: String,
  
  // المشرفون
  supervisors: [ObjectId], // (ref: Users)
  
  // التقييمات
  rating: Number (default: 0),
  reviews: [ObjectId], // (ref: Reviews)
  
  // قوعد التسعير
  pricing_rules: [ObjectId], // (ref: PricingRules)
  
  createdAt: Date,
  updatedAt: Date
}
```

### 3. مجموعة PricingRules (قواعد التسعير)

```javascript
{
  _id: ObjectId,
  propertyId: ObjectId (ref: Properties, required),
  type: String (enum: ['base', 'weekend', 'holiday', 'seasonal', 'specific_date'], required),
  name: String,
  
  // التسعير الأساسي
  basePrice: Number,
  
  // نهاية الأسبوع
  weekendDays: [Number], // [4, 5] للخميس والجمعة
  weekendPrice: Number,
  mustSelectBoth: Boolean (default: true), // يجب اختيار اليومين معاً
  
  // العطل الرسمية
  holidayDate: Date,
  holidayName: String,
  holidayPrice: Number,
  
  // المواسم المخصصة
  seasonName: String,
  seasonStartDate: Date,
  seasonEndDate: Date,
  seasonPrice: Number,
  
  // التواريخ المحددة
  specificDate: Date,
  specificDatePrice: Number,
  
  isActive: Boolean (default: true),
  createdAt: Date,
  updatedAt: Date
}
```

### 4. مجموعة Bookings (الحجوزات)

```javascript
{
  _id: ObjectId,
  bookingCode: String (unique), // مثل ELB20260510001
  propertyId: ObjectId (ref: Properties, required),
  userId: ObjectId (ref: Users, required),
  
  // التواريخ والضيوف
  checkInDate: Date (required),
  checkOutDate: Date (required),
  numberOfGuests: Number (required),
  numberOfNights: Number,
  
  // معلومات الضيف
  guestName: String (required),
  guestEmail: String (required),
  guestPhone: String (required),
  guestNotes: String,
  
  // التفاصيل المالية
  pricePerNight: Number,
  totalPrice: Number,
  taxAmount: Number (default: 0),
  cleaningFee: Number (default: 0),
  serviceFee: Number (default: 0),
  discountAmount: Number (default: 0),
  finalAmount: Number,
  
  // حسابات الوكالة
  agencyCommission: Number, // 10% من finalAmount
  ownerAmount: Number, // ما يستحقه صاحب العقار
  
  // الحالة
  status: String (enum: ['pending', 'confirmed', 'rejected', 'cancelled', 'completed'], default: 'pending'),
  rejectionReason: String,
  
  // الدفع
  paymentStatus: String (enum: ['pending', 'completed', 'refunded'], default: 'pending'),
  paymentMethod: String,
  transactionId: String,
  
  // الموافقة من المشرف
  supervisorId: ObjectId (ref: Users),
  supervisorApprovedAt: Date,
  
  // الفاتورة
  invoiceGenerated: Boolean (default: false),
  invoiceSentAt: Date,
  invoiceId: ObjectId (ref: Invoices),
  
  createdAt: Date,
  updatedAt: Date
}
```

### 5. مجموعة FinancialAccount (الحسابات المالية)

```javascript
{
  _id: ObjectId,
  adminId: ObjectId (ref: Users, required),
  propertyOwnerId: ObjectId (ref: Users, required),
  propertyId: ObjectId (ref: Properties, required),
  
  // فترة الحساب
  startDate: Date (required),
  endDate: Date (required),
  status: String (enum: ['open', 'closed'], default: 'open'),
  
  // التفاصيل المالية
  totalBookings: Number (default: 0),
  totalRevenue: Number (default: 0),
  totalCommission: Number (default: 0), // 10% من كل حجز
  totalOwnerAmount: Number (default: 0), // ما يستحقه صاحب العقار
  
  // الحجوزات
  bookings: [ObjectId], // (ref: Bookings)
  
  // الدفع
  paymentStatus: String (enum: ['pending', 'paid', 'partial'], default: 'pending'),
  paymentDate: Date,
  paymentAmount: Number,
  paymentMethod: String,
  
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```

### 6. مجموعة Invoices (الفواتير)

```javascript
{
  _id: ObjectId,
  bookingId: ObjectId (ref: Bookings, required),
  invoiceNumber: String (unique), // مثل INV-ELB-2026-0001
  invoiceDate: Date (required),
  
  // معلومات الضيف
  guestName: String (required),
  guestEmail: String (required),
  guestPhone: String,
  guestAddress: String,
  
  // معلومات العقار
  propertyName: String (required),
  propertyAddress: String,
  propertyImage: String, // URL
  
  // تفاصيل الحجز
  checkInDate: Date,
  checkOutDate: Date,
  numberOfNights: Number,
  numberOfGuests: Number,
  
  // التفاصيل المالية
  items: [{
    description: String,
    quantity: Number,
    unitPrice: Number,
    totalPrice: Number
  }],
  
  subtotal: Number,
  tax: Number,
  serviceFee: Number,
  cleaningFee: Number,
  discount: Number,
  totalAmount: Number,
  
  // معلومات الوكالة
  logoUrl: String,
  agencyName: String,
  agencyEmail: String,
  agencyPhone: String,
  
  // الحالة
  status: String (enum: ['draft', 'sent', 'viewed', 'paid'], default: 'draft'),
  sentAt: Date,
  viewedAt: Date,
  paidAt: Date,
  
  createdAt: Date,
  updatedAt: Date
}
```

### 7. مجموعة Reviews (التقييمات والمراجعات)

```javascript
{
  _id: ObjectId,
  propertyId: ObjectId (ref: Properties, required),
  bookingId: ObjectId (ref: Bookings),
  userId: ObjectId (ref: Users, required),
  
  // التقييم
  rating: Number (required, min: 1, max: 5),
  comment: String,
  
  // التقييمات التفصيلية
  cleanliness: Number (1-5),
  accuracy: Number (1-5),
  communication: Number (1-5),
  location: Number (1-5),
  checkIn: Number (1-5),
  value: Number (1-5),
  
  verifiedBooking: Boolean (default: false),
  createdAt: Date,
  updatedAt: Date
}
```

## العلاقات بين المجموعات

```
Users
├── Properties (ownerId)
├── Bookings (userId, supervisorId)
├── FinancialAccount (adminId, propertyOwnerId)
└── Reviews (userId)

Properties
├── Bookings (propertyId)
├── PricingRules (propertyId)
├── Reviews (propertyId)
├── FinancialAccount (propertyId)
└── Users (supervisors[])

Bookings
├── Invoices (bookingId)
├── Reviews (bookingId)
└── FinancialAccount (bookings[])

FinancialAccount
└── Bookings (bookings[])
```

## الفهارس المهمة (Indexes)

```javascript
// Users
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ googleId: 1 }, { sparse: true });
db.users.createIndex({ role: 1 });

// Properties
db.properties.createIndex({ ownerId: 1 });
db.properties.createIndex({ city: 1 });
db.properties.createIndex({ type: 1 });
db.properties.createIndex({ status: 1 });
db.properties.createIndex({ 'location': '2dsphere' });

// Bookings
db.bookings.createIndex({ propertyId: 1 });
db.bookings.createIndex({ userId: 1 });
db.bookings.createIndex({ bookingCode: 1 }, { unique: true });
db.bookings.createIndex({ checkInDate: 1, checkOutDate: 1 });
db.bookings.createIndex({ status: 1 });
db.bookings.createIndex({ paymentStatus: 1 });

// Invoices
db.invoices.createIndex({ bookingId: 1 });
db.invoices.createIndex({ invoiceNumber: 1 }, { unique: true });
db.invoices.createIndex({ guestEmail: 1 });

// FinancialAccount
db.financialAccount.createIndex({ propertyOwnerId: 1 });
db.financialAccount.createIndex({ propertyId: 1 });
db.financialAccount.createIndex({ status: 1 });

// Reviews
db.reviews.createIndex({ propertyId: 1 });
db.reviews.createIndex({ userId: 1 });
db.reviews.createIndex({ bookingId: 1 });
```

## ملاحظات مهمة

1. **الحفاظ على السجل**: جميع التواريخ والعمليات مسجلة
2. **الأمان**: كلمات المرور والبيانات الحساسة مشفرة
3. **الأداء**: الفهارس موضوعة على الحقول المستخدمة بكثرة
4. **التوافقية**: دعم العملات والمناطق الزمنية
5. **المرونة**: سهولة إضافة حقول جديدة في المستقبل
