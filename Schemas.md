# Database Schemas - Food Subscription System

This document contains the complete database schemas based on the Entity-Relationship Diagram (ERD) for the Food Subscription Backend system.

## 📊 Entity-Relationship Overview

The system consists of 9 main entities with the following relationships:
- **User** ↔ **Role** (Many-to-One)
- **User** ↔ **Order** (One-to-Many)
- **Branch** ↔ **Order** (One-to-Many)
- **SubscriptionPlan** ↔ **Order** (One-to-Many)
- **MealType** ↔ **Order** (One-to-Many)
- **DeliveryMethod** ↔ **Order** (One-to-Many)
- **Meal** ↔ **Menu** (One-to-Many)
- **MealType** ↔ **Menu** (One-to-Many)

---

## 🏗️ Database Schemas

### 1. User Entity

**Description**: Represents individual users of the system with authentication and profile information.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    dob DATE,
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    gender VARCHAR(10),
    role_id UUID REFERENCES roles(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  password: {
    type: String,
    required: true,
    select: false
  },
  firstName: {
    type: String,
    required: true,
    trim: true,
    maxlength: 50
  },
  lastName: {
    type: String,
    required: true,
    trim: true,
    maxlength: 50
  },
  phone: {
    type: String,
    required: true,
    unique: true
  },
  dob: Date,
  isActive: {
    type: Boolean,
    default: true
  },
  isVerified: {
    type: Boolean,
    default: false
  },
  gender: {
    type: String,
    enum: ['male', 'female', 'other']
  },
  role: {
    type: ObjectId,
    ref: 'Role'
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

---

### 2. Role Entity

**Description**: Defines different roles within the system (customer, admin, delivery driver, etc.).

```sql
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  name: {
    type: String,
    required: true,
    unique: true,
    trim: true,
    maxlength: 50
  },
  description: {
    type: String,
    trim: true,
    maxlength: 200
  },
  isActive: {
    type: Boolean,
    default: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

---

### 3. Branch Entity

**Description**: Represents physical branches or locations of the food subscription service.

```sql
CREATE TABLE branches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    tax_number VARCHAR(50) UNIQUE NOT NULL,
    address TEXT NOT NULL,
    phone_number VARCHAR(20) NOT NULL,
    cell_number VARCHAR(20),
    email VARCHAR(255) UNIQUE NOT NULL,
    opening_time TIME NOT NULL,
    closing_time TIME NOT NULL
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  name: {
    type: String,
    required: true,
    trim: true,
    maxlength: 100
  },
  taxNumber: {
    type: String,
    required: true,
    unique: true,
    trim: true
  },
  address: {
    type: String,
    required: true,
    trim: true,
    maxlength: 500
  },
  phoneNumber: {
    type: String,
    required: true
  },
  cellNumber: String,
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  openingTime: {
    type: String,
    required: true
  },
  closingTime: {
    type: String,
    required: true
  }
}
```

---

### 4. SubscriptionPlan Entity

**Description**: Defines different subscription packages available to customers.

```sql
CREATE TABLE subscription_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    label VARCHAR(50) NOT NULL,
    description TEXT NOT NULL,
    duration_days INTEGER NOT NULL,
    discount DECIMAL(5,2) DEFAULT 0,
    total_price DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  name: {
    type: String,
    required: true,
    trim: true,
    maxlength: 100
  },
  label: {
    type: String,
    required: true,
    trim: true,
    maxlength: 50
  },
  description: {
    type: String,
    required: true,
    trim: true,
    maxlength: 500
  },
  durationDays: {
    type: Number,
    required: true,
    min: 1,
    max: 365
  },
  discount: {
    type: Number,
    default: 0,
    min: 0,
    max: 100
  },
  totalPrice: {
    type: Number,
    required: true,
    min: 0
  },
  status: {
    type: String,
    enum: ['active', 'inactive', 'draft'],
    default: 'draft'
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

---

### 5. MealType Entity

**Description**: Categorizes meals (breakfast, lunch, dinner, vegan, gluten-free, etc.).

```sql
CREATE TABLE meal_types (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    label VARCHAR(50) NOT NULL,
    value VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    serving_time_start TIME,
    serving_time_end TIME
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  label: {
    type: String,
    required: true,
    trim: true,
    maxlength: 50
  },
  value: {
    type: String,
    required: true,
    unique: true,
    trim: true
  },
  description: {
    type: String,
    trim: true,
    maxlength: 200
  },
  servingTimeStart: String,
  servingTimeEnd: String
}
```

---

### 6. DeliveryMethod Entity

**Description**: Specifies how orders are delivered (home delivery, pickup, etc.).

```sql
CREATE TABLE delivery_methods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) NOT NULL,
    value VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    discount DECIMAL(5,2) DEFAULT 0
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  name: {
    type: String,
    required: true,
    trim: true,
    maxlength: 50
  },
  value: {
    type: String,
    required: true,
    unique: true,
    trim: true
  },
  description: {
    type: String,
    trim: true,
    maxlength: 200
  },
  discount: {
    type: Number,
    default: 0,
    min: 0,
    max: 100
  }
}
```

---

### 7. Meal Entity

**Description**: Details about individual food items with recipes and pricing.

```sql
CREATE TABLE meals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    recipe TEXT,
    price DECIMAL(10,2) NOT NULL,
    cost DECIMAL(10,2) NOT NULL
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  name: {
    type: String,
    required: true,
    trim: true,
    maxlength: 100
  },
  description: {
    type: String,
    trim: true,
    maxlength: 500
  },
  recipe: {
    type: String,
    trim: true
  },
  price: {
    type: Number,
    required: true,
    min: 0
  },
  cost: {
    type: Number,
    required: true,
    min: 0
  }
}
```

---

### 8. Menu Entity

**Description**: Represents specific meal offerings on particular dates, linking meals to meal types.

```sql
CREATE TABLE menus (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    meal_id UUID REFERENCES meals(id),
    meal_type_id UUID REFERENCES meal_types(id),
    date DATE NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    cost DECIMAL(10,2) NOT NULL
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  mealId: {
    type: ObjectId,
    ref: 'Meal',
    required: true
  },
  mealType: {
    type: ObjectId,
    ref: 'MealType',
    required: true
  },
  date: {
    type: Date,
    required: true
  },
  price: {
    type: Number,
    required: true,
    min: 0
  },
  cost: {
    type: Number,
    required: true,
    min: 0
  }
}
```

---

### 9. Order Entity

**Description**: Represents customer orders for subscription plans with all related information.

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    branch_id UUID REFERENCES branches(id),
    subscription_plan_id UUID REFERENCES subscription_plans(id),
    meal_type_id UUID REFERENCES meal_types(id),
    delivery_method_id UUID REFERENCES delivery_methods(id),
    notes TEXT,
    number_of_person INTEGER NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    discount_per_meal DECIMAL(5,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'pending',
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**MongoDB Schema**:
```javascript
{
  _id: ObjectId,
  userId: {
    type: ObjectId,
    ref: 'User',
    required: true
  },
  branch: {
    type: ObjectId,
    ref: 'Branch',
    required: true
  },
  subscriptionPlan: {
    type: ObjectId,
    ref: 'SubscriptionPlan',
    required: true
  },
  mealType: {
    type: ObjectId,
    ref: 'MealType',
    required: true
  },
  deliveryMethod: {
    type: ObjectId,
    ref: 'DeliveryMethod',
    required: true
  },
  notes: {
    type: String,
    trim: true,
    maxlength: 500
  },
  numberOfPerson: {
    type: Number,
    required: true,
    min: 1
  },
  price: {
    type: Number,
    required: true,
    min: 0
  },
  discountPerMeal: {
    type: Number,
    default: 0,
    min: 0,
    max: 100
  },
  status: {
    type: String,
    enum: ['pending', 'confirmed', 'preparing', 'delivering', 'delivered', 'cancelled'],
    default: 'pending'
  },
  startDate: {
    type: Date,
    required: true
  },
  endDate: {
    type: Date,
    required: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

---

## 🔗 Relationships Summary

### One-to-Many Relationships:
1. **Role → User**: One role can be assigned to many users
2. **User → Order**: One user can place many orders
3. **Branch → Order**: One branch can handle many orders
4. **SubscriptionPlan → Order**: One plan can be used in many orders
5. **MealType → Order**: One meal type can be used in many orders
6. **DeliveryMethod → Order**: One delivery method can be used in many orders
7. **Meal → Menu**: One meal can appear in many menu entries
8. **MealType → Menu**: One meal type can be associated with many menu entries

### Foreign Key Constraints:
- `users.role_id` → `roles.id`
- `orders.user_id` → `users.id`
- `orders.branch_id` → `branches.id`
- `orders.subscription_plan_id` → `subscription_plans.id`
- `orders.meal_type_id` → `meal_types.id`
- `orders.delivery_method_id` → `delivery_methods.id`
- `menus.meal_id` → `meals.id`
- `menus.meal_type_id` → `meal_types.id`

---

## 📊 Recommended Indexes

### Performance Indexes:
```sql
-- User indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_role_id ON users(role_id);
CREATE INDEX idx_users_is_active ON users(is_active);

-- Order indexes
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_branch_id ON orders(branch_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_start_date ON orders(start_date);
CREATE INDEX idx_orders_end_date ON orders(end_date);

-- Menu indexes
CREATE INDEX idx_menus_date ON menus(date);
CREATE INDEX idx_menus_meal_type_id ON menus(meal_type_id);
CREATE INDEX idx_menus_meal_id ON menus(meal_id);

-- Subscription plan indexes
CREATE INDEX idx_subscription_plans_status ON subscription_plans(status);
CREATE INDEX idx_subscription_plans_name ON subscription_plans(name);
```

### MongoDB Indexes:
```javascript
// User collection
db.users.createIndex({ "email": 1 }, { unique: true });
db.users.createIndex({ "phone": 1 }, { unique: true });
db.users.createIndex({ "role": 1 });
db.users.createIndex({ "isActive": 1 });

// Order collection
db.orders.createIndex({ "userId": 1 });
db.orders.createIndex({ "branch": 1 });
db.orders.createIndex({ "status": 1 });
db.orders.createIndex({ "startDate": 1 });
db.orders.createIndex({ "endDate": 1 });

// Menu collection
db.menus.createIndex({ "date": 1 });
db.menus.createIndex({ "mealType": 1 });
db.menus.createIndex({ "mealId": 1 });
```

---

## 📝 Implementation Notes

### Data Validation:
- All required fields have NOT NULL constraints
- Email addresses are validated and stored in lowercase
- Phone numbers follow a consistent format
- Prices and costs are stored as decimal numbers
- Dates are validated for logical ranges
- Status fields use enumerated values

### Security Considerations:
- Passwords are hashed before storage
- Sensitive data (tax numbers, phone numbers) should be encrypted
- User verification status is tracked
- Role-based access control is implemented

### Business Logic:
- Order status follows a specific workflow
- Subscription plans have duration limits
- Menu items are date-specific
- Discounts are percentage-based
- Branch operating hours are enforced

### Scalability:
- Indexes are optimized for common queries
- Foreign key relationships maintain data integrity
- Timestamps track creation and updates
- Soft deletes can be implemented using status fields
