# 📄 Understanding YAML Flows

**[← Your First Flow](Your-First-Flow)** | **[Home](Home)** | **[YAML Flow Structure →](YAML-Flow-Structure)**

YAML flows are the heart of Laravel Flowpipe. This page explains how to read, write, and understand YAML workflow definitions.

## 🧠 Core Concept

Laravel Flowpipe transforms business processes into declarative YAML files. Instead of writing procedural code, you describe **what** should happen, and Laravel Flowpipe handles **how** it happens.

### Traditional Approach vs. Flowpipe
```php
// Traditional Laravel Code
public function registerUser(Request $request)
{
    $validated = $request->validate([...]);
    
    if (User::where('email', $validated['email'])->exists()) {
        throw new Exception('Email exists');
    }
    
    $user = User::create($validated);
    Mail::to($user)->send(new WelcomeEmail($user));
    
    return $user;
}
```

```yaml
# Laravel Flowpipe YAML
flow: user-registration
description: Register a new user

steps:
  - type: action
    class: ValidateInputStep
  - type: action  
    class: CheckEmailUniqueStep
  - type: action
    class: CreateUserStep
  - type: action
    class: SendWelcomeEmailStep
```

## 📋 Basic YAML Structure

Every YAML flow file has this basic structure:

```yaml
# Flow metadata
flow: flow-name
description: What this flow does

# Initial data (optional)
send:
  key: value
  another_key: another_value

# The workflow steps
steps:
  - type: action
    name: step-name
    class: StepClassName
    description: What this step does
```

## 🔧 Flow Metadata

### Required Fields
```yaml
flow: user-registration           # Unique flow identifier
description: Register new users   # Human-readable description
```

### Optional Fields
```yaml
version: "1.0"                   # Flow version
tags: [user, registration]       # Categories/tags
timeout: 300                     # Max execution time (seconds)
```

## 📦 Initial Data (send)

The `send` section defines the data that flows through your workflow:

```yaml
send:
  # Simple values
  name: "John Doe"
  email: "john@example.com"
  
  # Complex data
  user_data:
    profile:
      age: 30
      country: "US"
    preferences:
      newsletter: true
      notifications: false
  
  # Arrays
  items:
    - name: "Product A"
      price: 25.99
    - name: "Product B"  
      price: 15.50
```

## 🏗️ Step Types

Laravel Flowpipe supports several step types:

### 1. Action Steps
Execute PHP classes that implement `FlowStep`:

```yaml
steps:
  - type: action
    name: validate-input
    class: App\Steps\ValidateInputStep
    description: Validate user input
```

### 2. Closure Steps
Execute inline PHP closures:

```yaml
steps:
  - type: closure
    name: transform-data
    action: uppercase_name
    description: Convert name to uppercase
```

### 3. Group Steps
Execute reusable step collections:

```yaml
steps:
  - type: group
    name: user-validation
    description: Validate user data
```

### 4. Nested Steps
Create sub-workflows:

```yaml
steps:
  - type: nested
    name: payment-processing
    description: Process payment securely
    steps:
      - type: action
        class: ValidatePaymentStep
      - type: action
        class: ChargeCardStep
```

## 🔀 Conditional Execution

Add conditional logic to your flows:

```yaml
steps:
  - type: action
    class: ProcessOrderStep
    
  - condition:
      field: order_total
      operator: greater_than
      value: 100
    then:
      - type: action
        class: ApplyDiscountStep
    else:
      - type: action
        class: AddShippingFeeStep
```

### Available Operators
- `equals`, `not_equals`
- `greater_than`, `less_than`
- `greater_than_or_equal`, `less_than_or_equal`
- `contains`, `not_contains`
- `in`, `not_in`
- `exists`, `not_exists`

## 🔄 Loops and Iteration

Process arrays of data:

```yaml
steps:
  - type: foreach
    name: process-items
    array: items
    steps:
      - type: action
        class: ValidateItemStep
      - type: action
        class: ProcessItemStep
```

## 🎛️ Step Configuration

Customize step behavior:

```yaml
steps:
  - type: action
    name: api-call
    class: ApiCallStep
    description: Call external API
    
    # Step-specific configuration
    config:
      timeout: 30
      retry_attempts: 3
      endpoint: "https://api.example.com"
    
    # Error handling
    on_error: continue  # or "stop", "retry"
    
    # Conditional execution
    when:
      field: api_enabled
      operator: equals
      value: true
```

## 📊 Real-World Example

Here's a complete e-commerce order processing flow:

```yaml
flow: ecommerce-order-processing
description: Complete order processing workflow
version: "2.1"
tags: [ecommerce, orders, payment]

send:
  order_id: 12345
  items:
    - sku: "PROD-001"
      quantity: 2
      price: 29.99
    - sku: "PROD-002"
      quantity: 1
      price: 15.50
  customer:
    id: 67890
    email: "customer@example.com"
  payment_method: "credit_card"

steps:
  # Validation phase
  - type: group
    name: order-validation
    description: Validate order data and inventory
  
  # Inventory check
  - type: foreach
    name: check-inventory
    array: items
    steps:
      - type: action
        class: CheckStockStep
        config:
          reserve_items: true
  
  # Payment processing
  - type: nested
    name: payment-processing
    description: Secure payment processing
    steps:
      - type: action
        class: ValidatePaymentMethodStep
        
      - type: action
        class: CalculateChargesStep
        
      - condition:
          field: order_total
          operator: greater_than
          value: 0
        then:
          - type: action
            class: ProcessPaymentStep
            config:
              timeout: 45
              retry_attempts: 2
  
  # Fulfillment
  - condition:
      field: payment_status
      operator: equals
      value: "successful"
    then:
      - type: action
        class: CreateShipmentStep
      - type: action
        class: SendConfirmationEmailStep
    else:
      - type: action
        class: CancelOrderStep
      - type: action
        class: SendFailureNotificationStep
```

## 🎯 Best Practices

### 1. Use Descriptive Names
```yaml
# Good
- type: action
  name: validate-user-email
  class: ValidateEmailStep
  description: Check email format and domain

# Avoid
- type: action
  name: step1
  class: Step1
```

### 2. Group Related Steps
```yaml
# Use groups for related functionality
- type: group
  name: user-validation
  description: Complete user data validation

- type: group  
  name: payment-processing
  description: Handle payment workflow
```

### 3. Add Meaningful Descriptions
```yaml
steps:
  - type: action
    name: check-inventory
    class: InventoryCheckStep
    description: Verify product availability and reserve items for 10 minutes
```

### 4. Handle Edge Cases
```yaml
- type: action
  class: ApiCallStep
  on_error: retry
  config:
    retry_attempts: 3
    timeout: 30
  when:
    field: api_enabled
    operator: equals
    value: true
```

## 🔍 YAML Tips

### Comments
```yaml
# This is a comment
flow: my-flow  # Inline comment
description: >
  Multi-line description
  that spans several lines
```

### Multi-line Strings
```yaml
description: |
  This is a literal multi-line string.
  Line breaks are preserved.
  
query: >
  This is a folded multi-line string.
  Line breaks become spaces.
```

### Anchors and References
```yaml
# Define reusable configuration
default_timeout: &timeout 30

steps:
  - type: action
    class: Step1
    config:
      timeout: *timeout  # References the anchor
      
  - type: action
    class: Step2  
    config:
      timeout: *timeout  # Reuses the same value
```

## 🎯 What's Next?

Now that you understand YAML flows, explore these advanced topics:

- **[YAML Flow Structure](YAML-Flow-Structure)** - Complete YAML reference
- **[PHP Steps](PHP-Steps)** - Creating custom step classes
- **[Step Groups](Step-Groups)** - Organizing reusable components
- **[Conditions & Branching](Conditions-Branching)** - Advanced conditional logic
