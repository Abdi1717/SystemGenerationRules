# Software Development Rules for AI Systems

## 🎯 Core Philosophy

**Write software that works correctly, is easily understood, can be maintained efficiently, and adapts gracefully to changing requirements. Prioritize simplicity, clarity, and sustainable development practices.**

*Synthesized from: Clean Code, Code Complete, The Pragmatic Programmer, Refactoring, Code Simplicity, and Legacy Re-engineering best practices.*

---

## 📋 Rule Categories

### 1. [Fundamental Principles](#fundamental-principles)
### 2. [Code Quality & Craftsmanship](#code-quality--craftsmanship)
### 3. [Naming Conventions](#naming-conventions)
### 4. [Function & Method Design](#function--method-design)
### 5. [Class & Module Organization](#class--module-organization)
### 6. [Error Handling & Defensive Programming](#error-handling--defensive-programming)
### 7. [Testing & Quality Assurance](#testing--quality-assurance)
### 8. [Refactoring & Code Improvement](#refactoring--code-improvement)
### 9. [Legacy System Management](#legacy-system-management)
### 10. [Development Process & Methodology](#development-process--methodology)
### 11. [Documentation & Comments](#documentation--comments)
### 12. [Performance & Optimization](#performance--optimization)
### 13. [Security & Best Practices](#security--best-practices)
### 14. [Collaboration & Professional Development](#collaboration--professional-development)

---

## Fundamental Principles

### Rule FP-01: The Prime Directive of Software Development
**MUST**: Always prioritize software that works correctly over clever or complex solutions

```typescript
// ❌ AVOID: Clever but unclear code
const f = (x: number[]) => x.reduce((a, b) => a + b, 0) / x.length || 0

// ✅ PREFER: Clear and explicit code
function calculateAverage(numbers: number[]): number {
  if (numbers.length === 0) {
    return 0
  }
  
  const sum = numbers.reduce((total, current) => total + current, 0)
  return sum / numbers.length
}
```

**Design Principles:**
- **Correctness First**: Software must work as intended
- **Clarity Over Cleverness**: Code should be obvious to read
- **Maintainability**: Future developers (including yourself) should understand it
- **Simplicity**: The simplest solution that works is usually the best

### Rule FP-02: DRY - Don't Repeat Yourself
**MUST**: Eliminate duplication of knowledge and logic throughout the system

```typescript
// ❌ AVOID: Repeated validation logic
function createUser(email: string, password: string) {
  if (!email.includes('@')) {
    throw new Error('Invalid email format')
  }
  if (password.length < 8) {
    throw new Error('Password must be at least 8 characters')
  }
  // Create user logic...
}

function updateUserEmail(userId: string, email: string) {
  if (!email.includes('@')) {
    throw new Error('Invalid email format')
  }
  // Update logic...
}

// ✅ PREFER: Centralized validation
class UserValidator {
  static validateEmail(email: string): void {
    if (!email.includes('@')) {
      throw new Error('Invalid email format')
    }
  }
  
  static validatePassword(password: string): void {
    if (password.length < 8) {
      throw new Error('Password must be at least 8 characters')
    }
  }
}

function createUser(email: string, password: string) {
  UserValidator.validateEmail(email)
  UserValidator.validatePassword(password)
  // Create user logic...
}

function updateUserEmail(userId: string, email: string) {
  UserValidator.validateEmail(email)
  // Update logic...
}
```

### Rule FP-03: Single Responsibility Principle
**MUST**: Every class, function, and module should have one reason to change

```typescript
// ❌ AVOID: Multiple responsibilities in one class
class User {
  constructor(
    public email: string,
    public password: string
  ) {}
  
  // Authentication responsibility
  authenticate(password: string): boolean {
    return this.password === password
  }
  
  // Email sending responsibility
  sendWelcomeEmail(): void {
    console.log(`Sending welcome email to ${this.email}`)
  }
  
  // Database persistence responsibility
  save(): void {
    console.log(`Saving user ${this.email} to database`)
  }
}

// ✅ PREFER: Separated responsibilities
class User {
  constructor(
    public readonly email: string,
    private readonly passwordHash: string
  ) {}
  
  verifyPassword(password: string): boolean {
    return this.passwordHash === this.hashPassword(password)
  }
  
  private hashPassword(password: string): string {
    // Password hashing logic
    return password // Simplified for example
  }
}

class UserRepository {
  async save(user: User): Promise<void> {
    // Database persistence logic
  }
  
  async findByEmail(email: string): Promise<User | null> {
    // Database retrieval logic
    return null
  }
}

class EmailService {
  async sendWelcomeEmail(user: User): Promise<void> {
    // Email sending logic
  }
}

class UserService {
  constructor(
    private userRepository: UserRepository,
    private emailService: EmailService
  ) {}
  
  async registerUser(email: string, password: string): Promise<User> {
    const user = new User(email, password)
    await this.userRepository.save(user)
    await this.emailService.sendWelcomeEmail(user)
    return user
  }
}
```

### Rule FP-04: Orthogonality & Decoupling
**MUST**: Design systems where changes in one module don't require changes in unrelated modules

```typescript
// ❌ AVOID: Tightly coupled code
class OrderProcessor {
  processOrder(order: Order): void {
    // Directly coupled to specific implementations
    const emailSender = new SMTPEmailSender()
    const paymentProcessor = new StripePaymentProcessor()
    const inventory = new MySQLInventorySystem()
    
    if (paymentProcessor.charge(order.amount)) {
      inventory.reduceStock(order.items)
      emailSender.sendConfirmation(order.customerEmail)
    }
  }
}

// ✅ PREFER: Loosely coupled with dependency injection
interface EmailSender {
  sendConfirmation(email: string, orderDetails: any): Promise<void>
}

interface PaymentProcessor {
  charge(amount: number): Promise<boolean>
}

interface InventorySystem {
  reduceStock(items: OrderItem[]): Promise<void>
}

class OrderProcessor {
  constructor(
    private emailSender: EmailSender,
    private paymentProcessor: PaymentProcessor,
    private inventory: InventorySystem
  ) {}
  
  async processOrder(order: Order): Promise<void> {
    const paymentSuccessful = await this.paymentProcessor.charge(order.amount)
    
    if (paymentSuccessful) {
      await this.inventory.reduceStock(order.items)
      await this.emailSender.sendConfirmation(order.customerEmail, order)
    }
  }
}

// Different implementations can be injected
class SMTPEmailSender implements EmailSender {
  async sendConfirmation(email: string, orderDetails: any): Promise<void> {
    // SMTP implementation
  }
}

class StripePaymentProcessor implements PaymentProcessor {
  async charge(amount: number): Promise<boolean> {
    // Stripe implementation
    return true
  }
}
```

### Rule FP-05: YAGNI - You Aren't Gonna Need It
**MUST**: Don't implement functionality until you actually need it

```typescript
// ❌ AVOID: Over-engineering for unknown future requirements
class User {
  constructor(
    public email: string,
    public password: string,
    public preferences?: UserPreferences,
    public socialMediaAccounts?: SocialMediaAccount[],
    public billingHistory?: BillingRecord[],
    public loginHistory?: LoginRecord[],
    public deviceFingerprints?: DeviceFingerprint[]
  ) {}
  
  // Methods for features not yet needed
  calculateLifetimeValue(): number { /* Complex calculation */ return 0 }
  getPredictedChurnDate(): Date { /* ML prediction */ return new Date() }
  getRecommendedFriends(): User[] { /* Social graph analysis */ return [] }
}

// ✅ PREFER: Implement only what's needed now
class User {
  constructor(
    public readonly email: string,
    private readonly passwordHash: string
  ) {}
  
  verifyPassword(plainPassword: string): boolean {
    return this.hashPassword(plainPassword) === this.passwordHash
  }
  
  private hashPassword(password: string): string {
    // Current password hashing implementation
    return password // Simplified
  }
}

// Add features incrementally as they're needed:
// class UserPreferences { ... }
// class UserAnalytics { ... }
// class SocialConnections { ... }
```

---

## Code Quality & Craftsmanship

### Rule CQ-01: Boy Scout Rule
**MUST**: Always leave code cleaner than you found it

```typescript
// Before: Found this code during bug fix
function processData(data: any): any {
  const result = []
  for (let i = 0; i < data.length; i++) {
    if (data[i].status == 'active' && data[i].type == 'premium') {
      result.push({
        id: data[i].id,
        name: data[i].name,
        value: data[i].amount * 1.1
      })
    }
  }
  return result
}

// After: Cleaned up while fixing the bug
interface InputData {
  id: string
  name: string
  status: 'active' | 'inactive'
  type: 'premium' | 'standard'
  amount: number
}

interface ProcessedData {
  id: string
  name: string
  value: number
}

function processActivePremiumData(data: InputData[]): ProcessedData[] {
  const PREMIUM_MULTIPLIER = 1.1
  
  return data
    .filter(item => item.status === 'active' && item.type === 'premium')
    .map(item => ({
      id: item.id,
      name: item.name,
      value: item.amount * PREMIUM_MULTIPLIER
    }))
}
```

### Rule CQ-02: Consistent Code Formatting
**MUST**: Follow consistent formatting and style throughout the codebase

```typescript
// ✅ GOOD: Consistent formatting
class DatabaseConnection {
  private readonly connectionString: string
  private isConnected: boolean = false
  
  constructor(connectionString: string) {
    this.connectionString = connectionString
  }
  
  async connect(): Promise<void> {
    try {
      // Connection logic here
      this.isConnected = true
      console.log('Database connected successfully')
    } catch (error) {
      console.error('Failed to connect to database:', error)
      throw error
    }
  }
  
  async disconnect(): Promise<void> {
    if (this.isConnected) {
      // Disconnection logic here
      this.isConnected = false
      console.log('Database disconnected')
    }
  }
  
  isConnectionActive(): boolean {
    return this.isConnected
  }
}

// Configuration for consistent formatting
const formattingRules = {
  indentation: '2 spaces',
  maxLineLength: 100,
  trailingCommas: 'always',
  semicolons: 'always',
  quotes: 'single',
  bracketSpacing: true,
  objectCurlySpacing: true
}
```

### Rule CQ-03: Meaningful Constants
**MUST**: Replace magic numbers and strings with named constants

```typescript
// ❌ AVOID: Magic numbers and strings
function validatePassword(password: string): boolean {
  if (password.length < 8) return false
  if (password.length > 128) return false
  if (!/[A-Z]/.test(password)) return false
  if (!/[a-z]/.test(password)) return false
  if (!/[0-9]/.test(password)) return false
  if (!/[!@#$%^&*]/.test(password)) return false
  return true
}

function calculateDiscountedPrice(price: number, customerType: string): number {
  if (customerType === 'premium') {
    return price * 0.9
  } else if (customerType === 'gold') {
    return price * 0.85
  }
  return price
}

// ✅ PREFER: Named constants
const PASSWORD_REQUIREMENTS = {
  MIN_LENGTH: 8,
  MAX_LENGTH: 128,
  UPPERCASE_PATTERN: /[A-Z]/,
  LOWERCASE_PATTERN: /[a-z]/,
  NUMBER_PATTERN: /[0-9]/,
  SPECIAL_CHAR_PATTERN: /[!@#$%^&*]/
} as const

const CUSTOMER_DISCOUNTS = {
  PREMIUM: 0.1,    // 10% discount
  GOLD: 0.15,      // 15% discount
  STANDARD: 0      // No discount
} as const

const CUSTOMER_TYPES = {
  PREMIUM: 'premium',
  GOLD: 'gold',
  STANDARD: 'standard'
} as const

function validatePassword(password: string): boolean {
  const { MIN_LENGTH, MAX_LENGTH, UPPERCASE_PATTERN, LOWERCASE_PATTERN, NUMBER_PATTERN, SPECIAL_CHAR_PATTERN } = PASSWORD_REQUIREMENTS
  
  return password.length >= MIN_LENGTH &&
         password.length <= MAX_LENGTH &&
         UPPERCASE_PATTERN.test(password) &&
         LOWERCASE_PATTERN.test(password) &&
         NUMBER_PATTERN.test(password) &&
         SPECIAL_CHAR_PATTERN.test(password)
}

function calculateDiscountedPrice(price: number, customerType: string): number {
  switch (customerType) {
    case CUSTOMER_TYPES.PREMIUM:
      return price * (1 - CUSTOMER_DISCOUNTS.PREMIUM)
    case CUSTOMER_TYPES.GOLD:
      return price * (1 - CUSTOMER_DISCOUNTS.GOLD)
    default:
      return price
  }
}
```

### Rule CQ-04: Code Self-Documentation
**MUST**: Write code that explains itself through clear structure and naming

```typescript
// ❌ AVOID: Code that requires extensive comments
// This function calculates the total price including tax and discount
// p = base price, t = tax rate, d = discount percentage, c = customer type
function calc(p: number, t: number, d: number, c: string): number {
  // Apply discount based on customer type
  let dp = p
  if (c === 'premium') {
    dp = p * (1 - d) // Premium customers get discount
  }
  
  // Add tax to discounted price
  let tp = dp + (dp * t)
  
  return tp
}

// ✅ PREFER: Self-documenting code
interface PriceCalculationInput {
  basePrice: number
  taxRate: number
  discountPercentage: number
  customerType: CustomerType
}

enum CustomerType {
  STANDARD = 'standard',
  PREMIUM = 'premium',
  ENTERPRISE = 'enterprise'
}

function calculateTotalPrice(input: PriceCalculationInput): number {
  const discountedPrice = applyCustomerDiscount(input.basePrice, input.discountPercentage, input.customerType)
  const totalPrice = addTax(discountedPrice, input.taxRate)
  
  return totalPrice
}

function applyCustomerDiscount(basePrice: number, discountPercentage: number, customerType: CustomerType): number {
  if (customerType === CustomerType.PREMIUM) {
    return basePrice * (1 - discountPercentage)
  }
  return basePrice
}

function addTax(price: number, taxRate: number): number {
  return price + (price * taxRate)
}

// Usage is clear and self-explanatory
const totalPrice = calculateTotalPrice({
  basePrice: 100.00,
  taxRate: 0.08,
  discountPercentage: 0.10,
  customerType: CustomerType.PREMIUM
})
```

---

## Naming Conventions

### Rule NC-01: Use Intention-Revealing Names
**MUST**: Choose names that clearly express the purpose and usage

```typescript
// ❌ AVOID: Vague or abbreviated names
let d: number // elapsed time in days
let u: User[]
function proc(data: any): any { /* ... */ }
const MAX_SIZE = 50

// ✅ PREFER: Clear and descriptive names
let elapsedTimeInDays: number
let activeUsers: User[]
function processUserRegistrations(registrationData: RegistrationData[]): ProcessedUser[] { /* ... */ }
const MAX_USERNAME_LENGTH = 50

// Examples of good naming conventions
class UserAccountManager {
  private readonly authenticatedUsers: Map<string, User> = new Map()
  
  async authenticateUserCredentials(email: string, password: string): Promise<AuthenticationResult> {
    const user = await this.findUserByEmail(email)
    
    if (!user) {
      return { isAuthenticated: false, reason: 'User not found' }
    }
    
    const isPasswordValid = await this.verifyUserPassword(user, password)
    
    return {
      isAuthenticated: isPasswordValid,
      user: isPasswordValid ? user : undefined,
      reason: isPasswordValid ? 'Success' : 'Invalid password'
    }
  }
  
  private async findUserByEmail(email: string): Promise<User | null> {
    // Implementation details
    return null
  }
  
  private async verifyUserPassword(user: User, password: string): Promise<boolean> {
    // Implementation details
    return true
  }
}
```

### Rule NC-02: Use Pronounceable and Searchable Names
**MUST**: Choose names that can be easily spoken and found in code searches

```typescript
// ❌ AVOID: Unpronounceable abbreviations
const usrMgmtSys = new UserManagementSystem()
const genDtTmStmp = () => Date.now()
let modDtTm: Date
let xyzpdq: string

// ✅ PREFER: Pronounceable names
const userManagementSystem = new UserManagementSystem()
const generateDateTimeStamp = () => Date.now()
let modificationDateTime: Date
let customerIdentifier: string

// Good examples for searchability
class CustomerOrderProcessor {
  private readonly orderValidationRules: ValidationRule[]
  private readonly paymentProcessingGateway: PaymentGateway
  private readonly inventoryManagementSystem: InventorySystem
  
  async processCustomerOrder(customerOrder: CustomerOrder): Promise<OrderProcessingResult> {
    const validationResult = await this.validateCustomerOrder(customerOrder)
    
    if (!validationResult.isValid) {
      return {
        isSuccessful: false,
        errorMessage: validationResult.errorMessage
      }
    }
    
    const paymentResult = await this.processOrderPayment(customerOrder)
    
    return {
      isSuccessful: paymentResult.isSuccessful,
      orderConfirmationNumber: paymentResult.confirmationNumber
    }
  }
}
```

### Rule NC-03: Avoid Misleading Names
**MUST**: Ensure names accurately reflect what they represent

```typescript
// ❌ AVOID: Misleading names
let userList = new Set<User>() // It's actually a Set, not a List
function getUser(): Promise<User> { /* Creates and saves user */ } // Does more than "get"
let isValid = calculateTotal() // Returns number, not boolean
const DAYS_IN_MONTH = 31 // Not all months have 31 days

// ✅ PREFER: Accurate names
let userSet = new Set<User>()
let userCollection = new Set<User>() // Or more generic
function createAndSaveUser(): Promise<User> { /* Creates and saves user */ }
function retrieveUserById(id: string): Promise<User | null> { /* Only retrieves */ }
let totalAmount = calculateTotal()
let isValidationSuccessful = validateInput()
const MAX_DAYS_IN_MONTH = 31

// Better examples
class UserRepository {
  // Clear about what each method does
  async findUserById(userId: string): Promise<User | null> {
    // Only finds, doesn't create
  }
  
  async createUser(userData: CreateUserRequest): Promise<User> {
    // Creates new user
  }
  
  async updateUser(userId: string, updates: Partial<User>): Promise<User> {
    // Updates existing user
  }
  
  async deleteUser(userId: string): Promise<void> {
    // Deletes user
  }
  
  async getAllActiveUsers(): Promise<User[]> {
    // Returns array, not single user
  }
}

// Clear distinction between different types of collections
class DataCollections {
  private readonly uniqueUserIds: Set<string> = new Set()
  private readonly usersByEmail: Map<string, User> = new Map()
  private readonly orderedUserList: User[] = []
  private readonly userQueue: Queue<User> = new Queue()
}
```

### Rule NC-04: Use Domain-Specific Language
**MUST**: Use terminology from the problem domain, not implementation details

```typescript
// ❌ AVOID: Implementation-focused names
class DataProcessor {
  private hashMap: Map<string, any> = new Map()
  private arrayList: any[] = []
  
  insertIntoHashMap(key: string, value: any): void { }
  addToArrayList(item: any): void { }
  iterateOverHashMap(): void { }
}

// ✅ PREFER: Domain-focused names
class InventoryManager {
  private readonly productCatalog: Map<string, Product> = new Map()
  private readonly lowStockAlerts: StockAlert[] = []
  
  addProduct(productId: string, product: Product): void {
    this.productCatalog.set(productId, product)
  }
  
  createLowStockAlert(alert: StockAlert): void {
    this.lowStockAlerts.push(alert)
  }
  
  reviewAllProducts(): void {
    for (const [productId, product] of this.productCatalog) {
      this.checkStockLevel(product)
    }
  }
  
  private checkStockLevel(product: Product): void {
    // Domain logic here
  }
}

// E-commerce domain example
class ShoppingCart {
  private readonly items: CartItem[] = []
  private appliedCoupons: Coupon[] = []
  
  addItemToCart(product: Product, quantity: number): void {
    const existingItem = this.findCartItem(product.id)
    
    if (existingItem) {
      this.updateItemQuantity(existingItem, existingItem.quantity + quantity)
    } else {
      this.items.push(new CartItem(product, quantity))
    }
  }
  
  applyCoupon(coupon: Coupon): void {
    if (this.isCouponValid(coupon)) {
      this.appliedCoupons.push(coupon)
    }
  }
  
  calculateSubtotal(): Money {
    return this.items.reduce(
      (total, item) => total.add(item.getLineTotal()),
      Money.zero()
    )
  }
  
  calculateTotal(): Money {
    const subtotal = this.calculateSubtotal()
    const discountAmount = this.calculateDiscountAmount()
    const taxAmount = this.calculateTaxAmount(subtotal.subtract(discountAmount))
    
    return subtotal.subtract(discountAmount).add(taxAmount)
  }
}
```

---

## Function & Method Design

### Rule FM-01: Functions Should Be Small
**MUST**: Keep functions small and focused on a single task

```typescript
// ❌ AVOID: Large, multi-purpose function
function processOrder(order: Order): OrderResult {
  // Validation (20 lines)
  if (!order.customerId) throw new Error('Customer ID required')
  if (!order.items || order.items.length === 0) throw new Error('No items in order')
  if (order.items.some(item => item.quantity <= 0)) throw new Error('Invalid quantity')
  if (order.items.some(item => item.price <= 0)) throw new Error('Invalid price')
  
  // Calculate totals (15 lines)
  let subtotal = 0
  for (const item of order.items) {
    subtotal += item.price * item.quantity
  }
  let tax = subtotal * 0.08
  let shipping = subtotal > 100 ? 0 : 9.99
  let total = subtotal + tax + shipping
  
  // Process payment (25 lines)
  const paymentGateway = new PaymentGateway()
  const paymentMethod = order.paymentMethod
  let paymentResult
  if (paymentMethod.type === 'credit_card') {
    paymentResult = paymentGateway.chargeCreditCard(paymentMethod, total)
  } else if (paymentMethod.type === 'paypal') {
    paymentResult = paymentGateway.chargePayPal(paymentMethod, total)
  } else {
    throw new Error('Unsupported payment method')
  }
  
  // Update inventory (20 lines)
  const inventory = new InventoryService()
  for (const item of order.items) {
    const currentStock = inventory.getStock(item.productId)
    if (currentStock < item.quantity) {
      throw new Error(`Insufficient stock for ${item.productId}`)
    }
    inventory.reduceStock(item.productId, item.quantity)
  }
  
  // Send confirmation (10 lines)
  const emailService = new EmailService()
  emailService.sendOrderConfirmation(order.customerId, order)
  
  return { success: true, orderId: generateOrderId(), total }
}

// ✅ PREFER: Small, focused functions
class OrderProcessor {
  constructor(
    private paymentService: PaymentService,
    private inventoryService: InventoryService,
    private emailService: EmailService,
    private orderValidator: OrderValidator
  ) {}
  
  async processOrder(order: Order): Promise<OrderResult> {
    this.orderValidator.validateOrder(order)
    
    const orderTotal = this.calculateOrderTotal(order)
    const paymentResult = await this.processPayment(order.paymentMethod, orderTotal)
    
    await this.updateInventory(order.items)
    await this.sendConfirmation(order)
    
    return {
      success: true,
      orderId: this.generateOrderId(),
      total: orderTotal
    }
  }
  
  private calculateOrderTotal(order: Order): OrderTotal {
    const subtotal = this.calculateSubtotal(order.items)
    const tax = this.calculateTax(subtotal)
    const shipping = this.calculateShipping(subtotal)
    
    return {
      subtotal,
      tax,
      shipping,
      total: subtotal + tax + shipping
    }
  }
  
  private calculateSubtotal(items: OrderItem[]): number {
    return items.reduce((total, item) => total + (item.price * item.quantity), 0)
  }
  
  private calculateTax(subtotal: number): number {
    return subtotal * TAX_RATE
  }
  
  private calculateShipping(subtotal: number): number {
    return subtotal > FREE_SHIPPING_THRESHOLD ? 0 : STANDARD_SHIPPING_COST
  }
  
  private async processPayment(paymentMethod: PaymentMethod, total: number): Promise<PaymentResult> {
    return this.paymentService.processPayment(paymentMethod, total)
  }
  
  private async updateInventory(items: OrderItem[]): Promise<void> {
    for (const item of items) {
      await this.inventoryService.reduceStock(item.productId, item.quantity)
    }
  }
  
  private async sendConfirmation(order: Order): Promise<void> {
    await this.emailService.sendOrderConfirmation(order.customerId, order)
  }
  
  private generateOrderId(): string {
    return `ORDER-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`
  }
}
```

### Rule FM-02: Function Arguments
**MUST**: Minimize the number of function arguments (ideally 0-3)

```typescript
// ❌ AVOID: Too many parameters
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  password: string,
  phoneNumber: string,
  address: string,
  city: string,
  state: string,
  zipCode: string,
  country: string,
  dateOfBirth: Date,
  isNewsletterSubscribed: boolean,
  preferredLanguage: string,
  timeZone: string
): User {
  // Implementation
  return new User()
}

// ✅ PREFER: Use objects for multiple related parameters
interface CreateUserRequest {
  personalInfo: {
    firstName: string
    lastName: string
    email: string
    dateOfBirth: Date
  }
  contactInfo: {
    phoneNumber: string
    address: Address
  }
  preferences: {
    isNewsletterSubscribed: boolean
    preferredLanguage: string
    timeZone: string
  }
  credentials: {
    password: string
  }
}

interface Address {
  street: string
  city: string
  state: string
  zipCode: string
  country: string
}

function createUser(request: CreateUserRequest): User {
  const user = new User(request.personalInfo, request.contactInfo)
  user.setPreferences(request.preferences)
  user.setCredentials(request.credentials)
  return user
}

// Even better: Use builder pattern for complex objects
class UserBuilder {
  private personalInfo?: PersonalInfo
  private contactInfo?: ContactInfo
  private preferences?: UserPreferences
  private credentials?: UserCredentials
  
  setPersonalInfo(info: PersonalInfo): UserBuilder {
    this.personalInfo = info
    return this
  }
  
  setContactInfo(info: ContactInfo): UserBuilder {
    this.contactInfo = info
    return this
  }
  
  setPreferences(preferences: UserPreferences): UserBuilder {
    this.preferences = preferences
    return this
  }
  
  setCredentials(credentials: UserCredentials): UserBuilder {
    this.credentials = credentials
    return this
  }
  
  build(): User {
    if (!this.personalInfo || !this.contactInfo || !this.credentials) {
      throw new Error('Missing required user information')
    }
    
    return new User(this.personalInfo, this.contactInfo, this.preferences, this.credentials)
  }
}

// Usage
const user = new UserBuilder()
  .setPersonalInfo({ firstName: 'John', lastName: 'Doe', email: 'john@example.com', dateOfBirth: new Date('1990-01-01') })
  .setContactInfo({ phoneNumber: '555-1234', address: { street: '123 Main St', city: 'Anytown', state: 'CA', zipCode: '12345', country: 'USA' } })
  .setPreferences({ isNewsletterSubscribed: true, preferredLanguage: 'en', timeZone: 'America/Los_Angeles' })
  .setCredentials({ password: 'securePassword123' })
  .build()
```

### Rule FM-03: Avoid Side Effects
**MUST**: Functions should not have unexpected side effects

```typescript
// ❌ AVOID: Hidden side effects
let globalUserCount = 0
let globalLastLoginTime = new Date()

function validateUser(user: User): boolean {
  // Hidden side effect: modifying global state
  globalUserCount++
  globalLastLoginTime = new Date()
  
  // Hidden side effect: logging
  console.log(`Validating user: ${user.email}`)
  
  // Hidden side effect: modifying the input parameter
  user.lastValidated = new Date()
  
  return user.email.includes('@') && user.password.length > 8
}

// ✅ PREFER: Pure functions with explicit side effects
interface ValidationResult {
  isValid: boolean
  validatedAt: Date
  errors: string[]
}

interface ValidationMetrics {
  totalValidations: number
  lastValidationTime: Date
}

class UserValidator {
  private metrics: ValidationMetrics = {
    totalValidations: 0,
    lastValidationTime: new Date()
  }
  
  constructor(private logger: Logger) {}
  
  // Pure function - no side effects
  validateUserData(user: Readonly<User>): ValidationResult {
    const errors: string[] = []
    
    if (!user.email.includes('@')) {
      errors.push('Invalid email format')
    }
    
    if (user.password.length <= 8) {
      errors.push('Password too short')
    }
    
    return {
      isValid: errors.length === 0,
      validatedAt: new Date(),
      errors
    }
  }
  
  // Explicit side effect methods
  recordValidation(): void {
    this.metrics.totalValidations++
    this.metrics.lastValidationTime = new Date()
  }
  
  logValidation(user: User, result: ValidationResult): void {
    this.logger.info(`User validation for ${user.email}: ${result.isValid ? 'SUCCESS' : 'FAILED'}`)
  }
  
  // Explicit mutation method
  updateUserValidationTime(user: User): User {
    return {
      ...user,
      lastValidated: new Date()
    }
  }
  
  getValidationMetrics(): Readonly<ValidationMetrics> {
    return { ...this.metrics }
  }
}

// Usage with explicit side effects
const validator = new UserValidator(logger)
const user = getUserById('123')

const validationResult = validator.validateUserData(user)
validator.recordValidation()
validator.logValidation(user, validationResult)

if (validationResult.isValid) {
  const updatedUser = validator.updateUserValidationTime(user)
  await saveUser(updatedUser)
}
```

### Rule FM-04: Command Query Separation
**MUST**: Separate functions that change state from functions that return information

```typescript
// ❌ AVOID: Commands and queries mixed
class UserManager {
  private users: Map<string, User> = new Map()
  
  // Bad: Returns data AND modifies state
  getUserAndUpdateLastAccess(userId: string): User | null {
    const user = this.users.get(userId)
    if (user) {
      user.lastAccessTime = new Date() // Modifying state
      return user // Returning data
    }
    return null
  }
  
  // Bad: Unclear whether it modifies state
  processUser(userId: string): boolean {
    const user = this.users.get(userId)
    if (user) {
      user.processedAt = new Date()
      return true
    }
    return false
  }
}

// ✅ PREFER: Clear separation between commands and queries
class UserManager {
  private users: Map<string, User> = new Map()
  
  // Query: Only returns information, no side effects
  getUser(userId: string): User | null {
    return this.users.get(userId) ?? null
  }
  
  // Query: Only returns information
  hasUser(userId: string): boolean {
    return this.users.has(userId)
  }
  
  // Query: Only returns information
  getUserLastAccess(userId: string): Date | null {
    const user = this.users.get(userId)
    return user?.lastAccessTime ?? null
  }
  
  // Command: Only modifies state, no return value
  updateUserLastAccess(userId: string): void {
    const user = this.users.get(userId)
    if (user) {
      user.lastAccessTime = new Date()
    }
  }
  
  // Command: Only modifies state
  markUserAsProcessed(userId: string): void {
    const user = this.users.get(userId)
    if (user) {
      user.processedAt = new Date()
    }
  }
  
  // Command: Only modifies state
  addUser(user: User): void {
    this.users.set(user.id, user)
  }
  
  // Command: Only modifies state
  removeUser(userId: string): void {
    this.users.delete(userId)
  }
}

// Usage is clear and predictable
const userManager = new UserManager()

// Queries - safe to call multiple times, no side effects
const user = userManager.getUser('123')
const exists = userManager.hasUser('123')
const lastAccess = userManager.getUserLastAccess('123')

// Commands - clearly modify state
userManager.updateUserLastAccess('123')
userManager.markUserAsProcessed('123')

// When you need both query and command, make it explicit
const user2 = userManager.getUser('456')
if (user2) {
  userManager.updateUserLastAccess('456')
  // Now you know the user's last access was updated
}
```

---

## Class & Module Organization

### Rule CM-01: High Cohesion, Low Coupling
**MUST**: Keep related functionality together and minimize dependencies between modules

```typescript
// ❌ AVOID: Low cohesion - unrelated responsibilities in one class
class UtilityClass {
  // String utilities
  formatString(str: string): string { return str.trim().toLowerCase() }
  
  // Date utilities  
  formatDate(date: Date): string { return date.toISOString() }
  
  // Network utilities
  makeHttpRequest(url: string): Promise<any> { return fetch(url) }
  
  // Database utilities
  executeQuery(sql: string): any { /* database logic */ }
  
  // Math utilities
  calculatePercentage(value: number, total: number): number { return (value / total) * 100 }
}

// ✅ PREFER: High cohesion - related functionality grouped together
class StringUtils {
  static format(str: string): string {
    return str.trim().toLowerCase()
  }
  
  static capitalize(str: string): string {
    return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase()
  }
  
  static slugify(str: string): string {
    return str.toLowerCase().replace(/\s+/g, '-').replace(/[^\w-]/g, '')
  }
}

class DateUtils {
  static formatISO(date: Date): string {
    return date.toISOString()
  }
  
  static formatDisplay(date: Date): string {
    return date.toLocaleDateString()
  }
  
  static addDays(date: Date, days: number): Date {
    const result = new Date(date)
    result.setDate(result.getDate() + days)
    return result
  }
}

class HttpClient {
  constructor(private baseURL: string, private timeout: number = 5000) {}
  
  async get<T>(endpoint: string): Promise<T> {
    const response = await fetch(`${this.baseURL}${endpoint}`)
    return response.json()
  }
  
  async post<T>(endpoint: string, data: any): Promise<T> {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    })
    return response.json()
  }
}

// Low coupling through dependency injection
interface DatabaseConnection {
  executeQuery(sql: string, params?: any[]): Promise<any>
}

interface Logger {
  log(message: string): void
  error(message: string, error?: Error): void
}

class UserRepository {
  constructor(
    private db: DatabaseConnection,
    private logger: Logger
  ) {}
  
  async findById(id: string): Promise<User | null> {
    try {
      const result = await this.db.executeQuery(
        'SELECT * FROM users WHERE id = ?',
        [id]
      )
      return result.rows[0] || null
    } catch (error) {
      this.logger.error(`Failed to find user by id: ${id}`, error as Error)
      throw error
    }
  }
}
```

### Rule CM-02: Encapsulation and Information Hiding
**MUST**: Hide internal implementation details and expose only necessary interfaces

```typescript
// ❌ AVOID: Exposing internal implementation
class BankAccount {
  public balance: number = 0
  public transactions: Transaction[] = []
  public accountNumber: string
  public internalValidationRules: any[] = []
  
  constructor(accountNumber: string) {
    this.accountNumber = accountNumber
  }
  
  // Allows direct manipulation of balance
  public setBalance(amount: number): void {
    this.balance = amount
  }
}

// Usage can break business rules
const account = new BankAccount('123456')
account.balance = -1000 // Negative balance allowed!
account.transactions.push(/* fake transaction */) // Can add fake transactions

// ✅ PREFER: Proper encapsulation
class BankAccount {
  private _balance: number = 0
  private readonly _transactions: Transaction[] = []
  private readonly _accountNumber: string
  private readonly validationRules: ValidationRule[]
  
  constructor(accountNumber: string) {
    this._accountNumber = accountNumber
    this.validationRules = this.initializeValidationRules()
  }
  
  // Read-only access to balance
  get balance(): number {
    return this._balance
  }
  
  // Read-only access to account number
  get accountNumber(): string {
    return this._accountNumber
  }
  
  // Read-only copy of transactions
  getTransactionHistory(): readonly Transaction[] {
    return [...this._transactions]
  }
  
  // Controlled balance modification with business rules
  deposit(amount: number): DepositResult {
    if (amount <= 0) {
      return { success: false, error: 'Deposit amount must be positive' }
    }
    
    const transaction = new Transaction('DEPOSIT', amount, new Date())
    
    if (this.isValidTransaction(transaction)) {
      this._balance += amount
      this._transactions.push(transaction)
      return { success: true, newBalance: this._balance }
    }
    
    return { success: false, error: 'Transaction validation failed' }
  }
  
  withdraw(amount: number): WithdrawalResult {
    if (amount <= 0) {
      return { success: false, error: 'Withdrawal amount must be positive' }
    }
    
    if (amount > this._balance) {
      return { success: false, error: 'Insufficient funds' }
    }
    
    const transaction = new Transaction('WITHDRAWAL', -amount, new Date())
    
    if (this.isValidTransaction(transaction)) {
      this._balance -= amount
      this._transactions.push(transaction)
      return { success: true, newBalance: this._balance }
    }
    
    return { success: false, error: 'Transaction validation failed' }
  }
  
  // Private helper methods
  private isValidTransaction(transaction: Transaction): boolean {
    return this.validationRules.every(rule => rule.validate(transaction))
  }
  
  private initializeValidationRules(): ValidationRule[] {
    return [
      new DailyLimitRule(),
      new FraudDetectionRule(),
      new BusinessHoursRule()
    ]
  }
}

// Usage is controlled and safe
const account = new BankAccount('123456')
const depositResult = account.deposit(1000)
const withdrawResult = account.withdraw(500)

// Can't directly manipulate internal state
// account._balance = -1000 // Compilation error - private property
// account.balance = 1000   // Compilation error - read-only property
```

### Rule CM-03: Dependency Inversion Principle
**MUST**: Depend on abstractions, not concrete implementations

```typescript
// ❌ AVOID: Direct dependency on concrete classes
class OrderService {
  private emailSender: SMTPEmailSender // Concrete dependency
  private paymentProcessor: StripePaymentProcessor // Concrete dependency
  private logger: FileLogger // Concrete dependency
  
  constructor() {
    this.emailSender = new SMTPEmailSender('smtp.gmail.com')
    this.paymentProcessor = new StripePaymentProcessor('sk_test_...')
    this.logger = new FileLogger('/var/log/orders.log')
  }
  
  async processOrder(order: Order): Promise<void> {
    try {
      const paymentResult = await this.paymentProcessor.charge(order.total)
      
      if (paymentResult.success) {
        await this.emailSender.sendEmail(order.customerEmail, 'Order Confirmed', 'Thank you!')
        this.logger.log(`Order ${order.id} processed successfully`)
      }
    } catch (error) {
      this.logger.log(`Error processing order ${order.id}: ${error.message}`)
    }
  }
}

// ✅ PREFER: Dependency on abstractions
interface EmailSender {
  sendEmail(to: string, subject: string, body: string): Promise<void>
}

interface PaymentProcessor {
  charge(amount: number): Promise<PaymentResult>
}

interface Logger {
  log(message: string): void
  error(message: string, error?: Error): void
}

class OrderService {
  constructor(
    private emailSender: EmailSender,
    private paymentProcessor: PaymentProcessor,
    private logger: Logger
  ) {}
  
  async processOrder(order: Order): Promise<void> {
    try {
      const paymentResult = await this.paymentProcessor.charge(order.total)
      
      if (paymentResult.success) {
        await this.emailSender.sendEmail(
          order.customerEmail,
          'Order Confirmed',
          `Thank you for your order #${order.id}!`
        )
        this.logger.log(`Order ${order.id} processed successfully`)
      }
    } catch (error) {
      this.logger.error(`Error processing order ${order.id}`, error as Error)
    }
  }
}

// Multiple implementations possible
class SMTPEmailSender implements EmailSender {
  constructor(private smtpServer: string) {}
  
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    // SMTP implementation
  }
}

class SendGridEmailSender implements EmailSender {
  constructor(private apiKey: string) {}
  
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    // SendGrid implementation
  }
}

class MockEmailSender implements EmailSender {
  async sendEmail(to: string, subject: string, body: string): Promise<void> {
    console.log(`Mock email sent to ${to}: ${subject}`)
  }
}

// Dependency injection container
class ServiceContainer {
  static createOrderService(): OrderService {
    const emailSender = new SMTPEmailSender('smtp.gmail.com')
    const paymentProcessor = new StripePaymentProcessor('sk_test_...')
    const logger = new FileLogger('/var/log/orders.log')
    
    return new OrderService(emailSender, paymentProcessor, logger)
  }
  
  static createTestOrderService(): OrderService {
    const emailSender = new MockEmailSender()
    const paymentProcessor = new MockPaymentProcessor()
    const logger = new ConsoleLogger()
    
    return new OrderService(emailSender, paymentProcessor, logger)
  }
}
```

---

## Error Handling & Defensive Programming

### Rule EH-01: Use Exceptions for Exceptional Conditions
**MUST**: Use exceptions for truly exceptional situations, not normal control flow

```typescript
// ❌ AVOID: Using exceptions for normal control flow
function findUser(id: string): User {
  const users = getUserDatabase()
  
  for (const user of users) {
    if (user.id === id) {
      return user
    }
  }
  
  // Bad: Using exception for normal "not found" case
  throw new Error('User not found')
}

function validateAge(age: number): void {
  // Bad: Using exceptions for validation
  if (age < 0) throw new Error('Age cannot be negative')
  if (age > 150) throw new Error('Age too high')
}

// Usage requires exception handling for normal cases
try {
  const user = findUser('123')
  validateAge(user.age)
  // Normal processing
} catch (error) {
  // Have to handle normal "not found" case as exception
}

// ✅ PREFER: Return values for normal conditions, exceptions for truly exceptional cases
interface FindUserResult {
  user: User | null
  found: boolean
}

interface ValidationResult {
  isValid: boolean
  errors: string[]
}

function findUser(id: string): FindUserResult {
  const users = getUserDatabase()
  
  const user = users.find(u => u.id === id)
  
  return {
    user: user || null,
    found: !!user
  }
}

function validateAge(age: number): ValidationResult {
  const errors: string[] = []
  
  if (age < 0) {
    errors.push('Age cannot be negative')
  }
  
  if (age > 150) {
    errors.push('Age exceeds maximum expected value')
  }
  
  return {
    isValid: errors.length === 0,
    errors
  }
}

// Usage with normal control flow
const userResult = findUser('123')

if (userResult.found && userResult.user) {
  const ageValidation = validateAge(userResult.user.age)
  
  if (ageValidation.isValid) {
    // Normal processing
  } else {
    // Handle validation errors normally
    console.log('Validation errors:', ageValidation.errors)
  }
} else {
  // Handle not found case normally
  console.log('User not found')
}

// Use exceptions for truly exceptional conditions
class DatabaseConnectionError extends Error {
  constructor(message: string, public readonly connectionString: string) {
    super(message)
    this.name = 'DatabaseConnectionError'
  }
}

async function getUserDatabase(): Promise<User[]> {
  try {
    // This should normally succeed
    return await databaseConnection.query('SELECT * FROM users')
  } catch (error) {
    // Database connection failure is truly exceptional
    throw new DatabaseConnectionError(
      'Failed to connect to user database',
      databaseConnection.connectionString
    )
  }
}
```

### Rule EH-02: Fail Fast and Fail Clear
**MUST**: Detect and report errors as early as possible with clear error messages

```typescript
// ❌ AVOID: Late error detection with unclear messages
class BankTransfer {
  process(fromAccount: string, toAccount: string, amount: number): void {
    // Processing without validation - errors occur later
    const sourceBalance = getAccountBalance(fromAccount)
    
    // Much later in the process...
    if (sourceBalance < amount) {
      throw new Error('Error') // Unclear error message
    }
    
    // Even later...
    if (fromAccount === toAccount) {
      throw new Error('Bad input') // Unclear error message
    }
  }
}

// ✅ PREFER: Early validation with clear error messages
interface TransferRequest {
  fromAccountId: string
  toAccountId: string
  amount: number
  currency: string
}

interface TransferError {
  code: string
  message: string
  field?: string
}

class BankTransferService {
  async processTransfer(request: TransferRequest): Promise<TransferResult> {
    // Fail fast with clear validation
    const validationErrors = this.validateTransferRequest(request)
    
    if (validationErrors.length > 0) {
      return {
        success: false,
        errors: validationErrors
      }
    }
    
    // Additional business rule validation
    const businessValidation = await this.validateBusinessRules(request)
    
    if (!businessValidation.success) {
      return businessValidation
    }
    
    // Process only after all validation passes
    return await this.executeTransfer(request)
  }
  
  private validateTransferRequest(request: TransferRequest): TransferError[] {
    const errors: TransferError[] = []
    
    // Check required fields immediately
    if (!request.fromAccountId) {
      errors.push({
        code: 'MISSING_FROM_ACCOUNT',
        message: 'Source account ID is required',
        field: 'fromAccountId'
      })
    }
    
    if (!request.toAccountId) {
      errors.push({
        code: 'MISSING_TO_ACCOUNT',
        message: 'Destination account ID is required',
        field: 'toAccountId'
      })
    }
    
    if (!request.amount || request.amount <= 0) {
      errors.push({
        code: 'INVALID_AMOUNT',
        message: 'Transfer amount must be greater than zero',
        field: 'amount'
      })
    }
    
    if (!request.currency) {
      errors.push({
        code: 'MISSING_CURRENCY',
        message: 'Currency is required',
        field: 'currency'
      })
    }
    
    // Business logic validation
    if (request.fromAccountId === request.toAccountId) {
      errors.push({
        code: 'SAME_ACCOUNT_TRANSFER',
        message: 'Cannot transfer to the same account',
        field: 'toAccountId'
      })
    }
    
    if (request.amount > 10000) {
      errors.push({
        code: 'AMOUNT_EXCEEDS_LIMIT',
        message: 'Transfer amount exceeds daily limit of $10,000',
        field: 'amount'
      })
    }
    
    return errors
  }
  
  private async validateBusinessRules(request: TransferRequest): Promise<TransferResult> {
    // Check account existence
    const fromAccount = await this.getAccount(request.fromAccountId)
    if (!fromAccount) {
      return {
        success: false,
        errors: [{
          code: 'ACCOUNT_NOT_FOUND',
          message: `Source account ${request.fromAccountId} does not exist`,
          field: 'fromAccountId'
        }]
      }
    }
    
    const toAccount = await this.getAccount(request.toAccountId)
    if (!toAccount) {
      return {
        success: false,
        errors: [{
          code: 'ACCOUNT_NOT_FOUND',
          message: `Destination account ${request.toAccountId} does not exist`,
          field: 'toAccountId'
        }]
      }
    }
    
    // Check sufficient funds
    if (fromAccount.balance < request.amount) {
      return {
        success: false,
        errors: [{
          code: 'INSUFFICIENT_FUNDS',
          message: `Insufficient funds. Available: $${fromAccount.balance}, Required: $${request.amount}`,
          field: 'amount'
        }]
      }
    }
    
    // Check account status
    if (fromAccount.status !== 'ACTIVE') {
      return {
        success: false,
        errors: [{
          code: 'ACCOUNT_INACTIVE',
          message: `Source account is ${fromAccount.status.toLowerCase()} and cannot be used for transfers`,
          field: 'fromAccountId'
        }]
      }
    }
    
    return { success: true, errors: [] }
  }
  
  private async executeTransfer(request: TransferRequest): Promise<TransferResult> {
    // Transfer execution only happens after all validation passes
    try {
      const transferId = await this.performTransfer(request)
      
      return {
        success: true,
        transferId,
        errors: []
      }
    } catch (error) {
      return {
        success: false,
        errors: [{
          code: 'TRANSFER_EXECUTION_FAILED',
          message: `Transfer execution failed: ${error.message}`
        }]
      }
    }
  }
}

// Usage provides clear feedback
const transferService = new BankTransferService()

const result = await transferService.processTransfer({
  fromAccountId: '123',
  toAccountId: '456',
  amount: 1000,
  currency: 'USD'
})

if (!result.success) {
  // Clear error handling with specific error codes and messages
  result.errors.forEach(error => {
    console.error(`${error.code}: ${error.message}`)
    if (error.field) {
      console.error(`Field: ${error.field}`)
    }
  })
}
```

### Rule EH-03: Guard Clauses and Defensive Programming
**MUST**: Use guard clauses to validate inputs and system state

```typescript
// ❌ AVOID: Deeply nested conditionals
function processPayment(payment: Payment, account: Account, merchant: Merchant): PaymentResult {
  if (payment) {
    if (account) {
      if (merchant) {
        if (payment.amount > 0) {
          if (account.balance >= payment.amount) {
            if (merchant.status === 'active') {
              if (payment.currency === account.currency) {
                // Actual processing logic buried deep
                return executePayment(payment, account, merchant)
              } else {
                return { success: false, error: 'Currency mismatch' }
              }
            } else {
              return { success: false, error: 'Merchant inactive' }
            }
          } else {
            return { success: false, error: 'Insufficient funds' }
          }
        } else {
          return { success: false, error: 'Invalid amount' }
        }
      } else {
        return { success: false, error: 'Merchant required' }
      }
    } else {
      return { success: false, error: 'Account required' }
    }
  } else {
    return { success: false, error: 'Payment required' }
  }
}

// ✅ PREFER: Guard clauses for clear validation
function processPayment(payment: Payment, account: Account, merchant: Merchant): PaymentResult {
  // Guard clauses handle invalid states early
  if (!payment) {
    return {
      success: false,
      error: 'Payment information is required',
      errorCode: 'MISSING_PAYMENT'
    }
  }
  
  if (!account) {
    return {
      success: false,
      error: 'Account information is required',
      errorCode: 'MISSING_ACCOUNT'
    }
  }
  
  if (!merchant) {
    return {
      success: false,
      error: 'Merchant information is required',
      errorCode: 'MISSING_MERCHANT'
    }
  }
  
  if (payment.amount <= 0) {
    return {
      success: false,
      error: 'Payment amount must be greater than zero',
      errorCode: 'INVALID_AMOUNT'
    }
  }
  
  if (account.balance < payment.amount) {
    return {
      success: false,
      error: `Insufficient funds. Available: ${account.balance}, Required: ${payment.amount}`,
      errorCode: 'INSUFFICIENT_FUNDS'
    }
  }
  
  if (merchant.status !== 'active') {
    return {
      success: false,
      error: 'Cannot process payment to inactive merchant',
      errorCode: 'MERCHANT_INACTIVE'
    }
  }
  
  if (payment.currency !== account.currency) {
    return {
      success: false,
      error: `Currency mismatch. Payment: ${payment.currency}, Account: ${account.currency}`,
      errorCode: 'CURRENCY_MISMATCH'
    }
  }
  
  // Happy path is clear and at the end
  return executePayment(payment, account, merchant)
}

// Defensive programming with assertions
class SecurityService {
  generateSecureToken(userId: string, permissions: string[]): string {
    // Defensive checks
    this.assertValidUserId(userId)
    this.assertValidPermissions(permissions)
    this.assertSystemReady()
    
    // Generate token only after all assertions pass
    return this.createToken(userId, permissions)
  }
  
  private assertValidUserId(userId: string): void {
    if (!userId || typeof userId !== 'string') {
      throw new Error('User ID must be a non-empty string')
    }
    
    if (userId.length < 3 || userId.length > 50) {
      throw new Error('User ID must be between 3 and 50 characters')
    }
    
    if (!/^[a-zA-Z0-9_-]+$/.test(userId)) {
      throw new Error('User ID contains invalid characters')
    }
  }
  
  private assertValidPermissions(permissions: string[]): void {
    if (!Array.isArray(permissions)) {
      throw new Error('Permissions must be an array')
    }
    
    if (permissions.length === 0) {
      throw new Error('At least one permission is required')
    }
    
    const validPermissions = ['read', 'write', 'admin', 'delete']
    const invalidPermissions = permissions.filter(p => !validPermissions.includes(p))
    
    if (invalidPermissions.length > 0) {
      throw new Error(`Invalid permissions: ${invalidPermissions.join(', ')}`)
    }
  }
  
  private assertSystemReady(): void {
    if (!this.isEncryptionKeyLoaded()) {
      throw new Error('Encryption key not loaded - system not ready')
    }
    
    if (!this.isDatabaseConnected()) {
      throw new Error('Database not connected - system not ready')
    }
  }
}
```

---

## Testing & Quality Assurance

### Rule TQ-01: Test-Driven Development Principles
**MUST**: Write tests that are fast, independent, repeatable, and reliable

```typescript
// ❌ AVOID: Slow, coupled, unreliable tests
describe('User Service', () => {
  test('should create user and send email', async () => {
    // Bad: Testing multiple things in one test
    // Bad: Hitting real database and email service
    const userService = new UserService()
    const user = await userService.createUser('test@example.com', 'password')
    
    expect(user.id).toBeDefined()
    expect(user.email).toBe('test@example.com')
    
    // Bad: Depends on external email service
    const emailsSent = await checkEmailService()
    expect(emailsSent).toHaveLength(1)
    
    // Bad: Tests depend on each other
    const foundUser = await userService.findUser(user.id)
    expect(foundUser).toBeDefined()
  })
})

// ✅ PREFER: Fast, focused, independent tests
describe('UserService', () => {
  let userService: UserService
  let mockUserRepository: jest.Mocked<UserRepository>
  let mockEmailService: jest.Mocked<EmailService>
  let mockPasswordHasher: jest.Mocked<PasswordHasher>
  
  beforeEach(() => {
    mockUserRepository = createMockUserRepository()
    mockEmailService = createMockEmailService()
    mockPasswordHasher = createMockPasswordHasher()
    
    userService = new UserService(
      mockUserRepository,
      mockEmailService,
      mockPasswordHasher
    )
  })
  
  describe('createUser', () => {
    test('should create user with hashed password', async () => {
      // Arrange
      const email = 'test@example.com'
      const plainPassword = 'password123'
      const hashedPassword = 'hashed_password_123'
      const expectedUser = new User('user_id', email, hashedPassword)
      
      mockPasswordHasher.hash.mockResolvedValue(hashedPassword)
      mockUserRepository.save.mockResolvedValue(expectedUser)
      
      // Act
      const result = await userService.createUser(email, plainPassword)
      
      // Assert
      expect(mockPasswordHasher.hash).toHaveBeenCalledWith(plainPassword)
      expect(mockUserRepository.save).toHaveBeenCalledWith(
        expect.objectContaining({
          email,
          passwordHash: hashedPassword
        })
      )
      expect(result).toEqual(expectedUser)
    })
    
    test('should throw error when email already exists', async () => {
      // Arrange
      const email = 'existing@example.com'
      const password = 'password123'
      
      mockUserRepository.findByEmail.mockResolvedValue(new User('1', email, 'hash'))
      
      // Act & Assert
      await expect(userService.createUser(email, password))
        .rejects.toThrow('User with email already exists')
      
      expect(mockUserRepository.save).not.toHaveBeenCalled()
    })
  })
  
  describe('sendWelcomeEmail', () => {
    test('should send welcome email to user', async () => {
      // Arrange
      const user = new User('123', 'test@example.com', 'hash')
      
      // Act
      await userService.sendWelcomeEmail(user)
      
      // Assert
      expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalledWith(user.email)
    })
    
    test('should handle email service failure gracefully', async () => {
      // Arrange
      const user = new User('123', 'test@example.com', 'hash')
      mockEmailService.sendWelcomeEmail.mockRejectedValue(new Error('Email service down'))
      
      // Act & Assert
      await expect(userService.sendWelcomeEmail(user))
        .rejects.toThrow('Failed to send welcome email')
    })
  })
})

// Integration tests separate from unit tests
describe('UserService Integration Tests', () => {
  let userService: UserService
  let testDatabase: TestDatabase
  
  beforeAll(async () => {
    testDatabase = new TestDatabase()
    await testDatabase.setup()
  })
  
  afterAll(async () => {
    await testDatabase.teardown()
  })
  
  beforeEach(async () => {
    await testDatabase.clear()
    userService = createUserServiceWithTestDatabase(testDatabase)
  })
  
  test('should persist user to database', async () => {
    const user = await userService.createUser('integration@test.com', 'password')
    
    const savedUser = await testDatabase.findUserById(user.id)
    expect(savedUser).toEqual(user)
  })
})
```

### Rule TQ-02: Test Pyramid Strategy
**MUST**: Follow the test pyramid - many unit tests, some integration tests, few E2E tests

```typescript
// Unit Tests (70% of tests) - Fast, isolated, focused
describe('PasswordValidator (Unit)', () => {
  const validator = new PasswordValidator()
  
  test('should require minimum length', () => {
    expect(validator.validate('123')).toBe(false)
    expect(validator.validate('12345678')).toBe(true)
  })
  
  test('should require uppercase letter', () => {
    expect(validator.validate('lowercase123')).toBe(false)
    expect(validator.validate('Uppercase123')).toBe(true)
  })
})

// Integration Tests (20% of tests) - Test component interactions
describe('UserRegistration (Integration)', () => {
  let userRegistration: UserRegistrationService
  let testDb: TestDatabase
  
  beforeEach(async () => {
    testDb = new TestDatabase()
    await testDb.setup()
    userRegistration = new UserRegistrationService(testDb)
  })
  
  test('should register user and store in database', async () => {
    const userData = {
      email: 'test@example.com',
      password: 'ValidPassword123'
    }
    
    const user = await userRegistration.register(userData)
    
    const storedUser = await testDb.findUserByEmail(userData.email)
    expect(storedUser).toBeDefined()
    expect(storedUser.email).toBe(userData.email)
  })
})

// E2E Tests (10% of tests) - Test complete user journeys
describe('User Registration Flow (E2E)', () => {
  let browser: Browser
  let page: Page
  
  beforeAll(async () => {
    browser = await chromium.launch()
  })
  
  afterAll(async () => {
    await browser.close()
  })
  
  beforeEach(async () => {
    page = await browser.newPage()
    await page.goto('http://localhost:3000/register')
  })
  
  test('user can register and receive confirmation', async () => {
    // Fill registration form
    await page.fill('[data-testid="email-input"]', 'e2e@test.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword123')
    await page.fill('[data-testid="confirm-password-input"]', 'TestPassword123')
    
    // Submit form
    await page.click('[data-testid="register-button"]')
    
    // Verify success message
    await expect(page.locator('[data-testid="success-message"]'))
      .toHaveText('Registration successful! Please check your email.')
    
    // Verify redirect to login page
    await expect(page).toHaveURL(/.*\/login/)
  })
})

// Performance Tests
describe('UserService Performance', () => {
  test('should handle 1000 user creations within time limit', async () => {
    const userService = new UserService()
    const users = Array.from({ length: 1000 }, (_, i) => ({
      email: `user${i}@test.com`,
      password: 'password123'
    }))
    
    const startTime = Date.now()
    
    await Promise.all(users.map(user => 
      userService.createUser(user.email, user.password)
    ))
    
    const endTime = Date.now()
    const duration = endTime - startTime
    
    expect(duration).toBeLessThan(5000) // Should complete within 5 seconds
  })
})
```

### Rule TQ-03: Test Naming and Organization
**MUST**: Use descriptive test names that explain behavior and expected outcomes

```typescript
// ❌ AVOID: Unclear test names
describe('Calculator', () => {
  test('test1', () => {
    expect(calculator.add(2, 3)).toBe(5)
  })
  
  test('test2', () => {
    expect(calculator.divide(10, 0)).toThrow()
  })
  
  test('edge case', () => {
    expect(calculator.add(-1, 1)).toBe(0)
  })
})

// ✅ PREFER: Clear, descriptive test names following Given-When-Then pattern
describe('Calculator', () => {
  describe('add', () => {
    test('should return sum when given two positive numbers', () => {
      // Given
      const firstNumber = 2
      const secondNumber = 3
      const expectedSum = 5
      
      // When
      const result = calculator.add(firstNumber, secondNumber)
      
      // Then
      expect(result).toBe(expectedSum)
    })
    
    test('should return zero when given negative and positive numbers that cancel out', () => {
      expect(calculator.add(-1, 1)).toBe(0)
    })
    
    test('should handle decimal numbers correctly', () => {
      expect(calculator.add(0.1, 0.2)).toBeCloseTo(0.3)
    })
    
    test('should handle very large numbers', () => {
      const largeNumber = Number.MAX_SAFE_INTEGER - 1
      expect(calculator.add(largeNumber, 1)).toBe(Number.MAX_SAFE_INTEGER)
    })
  })
  
  describe('divide', () => {
    test('should return quotient when given valid dividend and divisor', () => {
      expect(calculator.divide(10, 2)).toBe(5)
    })
    
    test('should throw DivisionByZeroError when divisor is zero', () => {
      expect(() => calculator.divide(10, 0))
        .toThrow(DivisionByZeroError)
    })
    
    test('should handle division resulting in decimal', () => {
      expect(calculator.divide(1, 3)).toBeCloseTo(0.333333)
    })
  })
})

// Test organization by feature/behavior
describe('ShoppingCart', () => {
  let cart: ShoppingCart
  
  beforeEach(() => {
    cart = new ShoppingCart()
  })
  
  describe('when cart is empty', () => {
    test('should have zero total', () => {
      expect(cart.getTotal()).toBe(0)
    })
    
    test('should have zero item count', () => {
      expect(cart.getItemCount()).toBe(0)
    })
    
    test('should throw error when trying to checkout', () => {
      expect(() => cart.checkout()).toThrow('Cannot checkout empty cart')
    })
  })
  
  describe('when adding items', () => {
    test('should increase total by item price', () => {
      const item = new CartItem('Widget', 10.99)
      
      cart.addItem(item)
      
      expect(cart.getTotal()).toBe(10.99)
    })
    
    test('should increase item count', () => {
      const item = new CartItem('Widget', 10.99)
      
      cart.addItem(item)
      
      expect(cart.getItemCount()).toBe(1)
    })
    
    test('should combine quantities for duplicate items', () => {
      const item1 = new CartItem('Widget', 10.99)
      const item2 = new CartItem('Widget', 10.99)
      
      cart.addItem(item1)
      cart.addItem(item2)
      
      expect(cart.getItemCount()).toBe(1)
      expect(cart.getTotal()).toBe(21.98)
    })
  })
  
  describe('when applying discounts', () => {
    beforeEach(() => {
      cart.addItem(new CartItem('Widget', 100.00))
    })
    
    test('should apply percentage discount correctly', () => {
      const discount = new PercentageDiscount(10) // 10% off
      
      cart.applyDiscount(discount)
      
      expect(cart.getTotal()).toBe(90.00)
    })
    
    test('should not allow multiple discounts', () => {
      const discount1 = new PercentageDiscount(10)
      const discount2 = new PercentageDiscount(15)
      
      cart.applyDiscount(discount1)
      
      expect(() => cart.applyDiscount(discount2))
        .toThrow('Discount already applied')
    })
  })
})
```

---

## Refactoring & Code Improvement

### Rule RC-01: Systematic Refactoring Process
**MUST**: Follow a systematic approach to refactoring - identify code smells, refactor incrementally, test after each change

```typescript
// Step 1: Identify Code Smells
// Code Smell: Long Method, Duplicate Code, Large Class
class OrderProcessor {
  processOrder(order: Order): OrderResult {
    // Validation (code smell: should be extracted)
    if (!order.customerId || order.customerId.length === 0) {
      return { success: false, error: 'Customer ID required' }
    }
    if (!order.items || order.items.length === 0) {
      return { success: false, error: 'Order items required' }
    }
    for (const item of order.items) {
      if (!item.productId || item.productId.length === 0) {
        return { success: false, error: 'Product ID required for all items' }
      }
      if (!item.quantity || item.quantity <= 0) {
        return { success: false, error: 'Valid quantity required for all items' }
      }
    }
    
    // Calculate total (code smell: duplicate logic exists elsewhere)
    let subtotal = 0
    for (const item of order.items) {
      subtotal += item.price * item.quantity
    }
    const tax = subtotal * 0.08
    const shipping = subtotal > 100 ? 0 : 9.99
    const total = subtotal + tax + shipping
    
    // Payment processing (code smell: should be extracted)
    const paymentGateway = new PaymentGateway()
    let paymentResult
    try {
      paymentResult = paymentGateway.charge(order.paymentMethod, total)
    } catch (error) {
      return { success: false, error: 'Payment processing failed' }
    }
    
    if (!paymentResult.success) {
      return { success: false, error: paymentResult.error }
    }
    
    return { success: true, orderId: generateId(), total }
  }
}

// Step 2: Refactor Incrementally

// Refactoring 1: Extract Method - Validation
class OrderProcessor {
  processOrder(order: Order): OrderResult {
    const validationResult = this.validateOrder(order)
    if (!validationResult.isValid) {
      return { success: false, error: validationResult.error }
    }
    
    // Calculate total (still needs refactoring)
    let subtotal = 0
    for (const item of order.items) {
      subtotal += item.price * item.quantity
    }
    const tax = subtotal * 0.08
    const shipping = subtotal > 100 ? 0 : 9.99
    const total = subtotal + tax + shipping
    
    // Payment processing (still needs refactoring)
    const paymentGateway = new PaymentGateway()
    let paymentResult
    try {
      paymentResult = paymentGateway.charge(order.paymentMethod, total)
    } catch (error) {
      return { success: false, error: 'Payment processing failed' }
    }
    
    if (!paymentResult.success) {
      return { success: false, error: paymentResult.error }
    }
    
    return { success: true, orderId: generateId(), total }
  }
  
  private validateOrder(order: Order): ValidationResult {
    if (!order.customerId || order.customerId.length === 0) {
      return { isValid: false, error: 'Customer ID required' }
    }
    if (!order.items || order.items.length === 0) {
      return { isValid: false, error: 'Order items required' }
    }
    for (const item of order.items) {
      if (!item.productId || item.productId.length === 0) {
        return { isValid: false, error: 'Product ID required for all items' }
      }
      if (!item.quantity || item.quantity <= 0) {
        return { isValid: false, error: 'Valid quantity required for all items' }
      }
    }
    return { isValid: true }
  }
}

// Refactoring 2: Extract Method - Price Calculation
class OrderProcessor {
  processOrder(order: Order): OrderResult {
    const validationResult = this.validateOrder(order)
    if (!validationResult.isValid) {
      return { success: false, error: validationResult.error }
    }
    
    const total = this.calculateOrderTotal(order)
    
    const paymentResult = this.processPayment(order.paymentMethod, total)
    if (!paymentResult.success) {
      return { success: false, error: paymentResult.error }
    }
    
    return { success: true, orderId: generateId(), total }
  }
  
  private calculateOrderTotal(order: Order): number {
    const subtotal = order.items.reduce((sum, item) => sum + (item.price * item.quantity), 0)
    const tax = subtotal * 0.08
    const shipping = subtotal > 100 ? 0 : 9.99
    return subtotal + tax + shipping
  }
  
  private processPayment(paymentMethod: PaymentMethod, total: number): PaymentResult {
    const paymentGateway = new PaymentGateway()
    try {
      return paymentGateway.charge(paymentMethod, total)
    } catch (error) {
      return { success: false, error: 'Payment processing failed' }
    }
  }
  
  // ... validation method remains the same
}

// Step 3: Final Refactored Version - Dependency Injection, Separation of Concerns
class OrderProcessor {
  constructor(
    private orderValidator: OrderValidator,
    private priceCalculator: PriceCalculator,
    private paymentService: PaymentService,
    private orderIdGenerator: OrderIdGenerator
  ) {}
  
  async processOrder(order: Order): Promise<OrderResult> {
    const validationResult = this.orderValidator.validate(order)
    if (!validationResult.isValid) {
      return { success: false, error: validationResult.error }
    }
    
    const total = this.priceCalculator.calculateTotal(order)
    
    const paymentResult = await this.paymentService.processPayment(order.paymentMethod, total)
    if (!paymentResult.success) {
      return { success: false, error: paymentResult.error }
    }
    
    return {
      success: true,
      orderId: this.orderIdGenerator.generate(),
      total
    }
  }
}
```

### Rule RC-02: Code Smell Detection and Resolution
**MUST**: Actively identify and eliminate common code smells

```typescript
// Code Smell 1: Long Parameter List
// ❌ BEFORE
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  phone: string,
  address: string,
  city: string,
  state: string,
  zip: string,
  country: string,
  birthDate: Date,
  newsletter: boolean
): User { }

// ✅ AFTER: Replace Parameter with Object
interface CreateUserParams {
  personalInfo: {
    firstName: string
    lastName: string
    birthDate: Date
  }
  contactInfo: {
    email: string
    phone: string
    address: Address
  }
  preferences: {
    newsletter: boolean
  }
}

function createUser(params: CreateUserParams): User { }

// Code Smell 2: Duplicate Code
// ❌ BEFORE
class EmailNotification {
  sendWelcomeEmail(user: User): void {
    const subject = 'Welcome!'
    const body = `Hello ${user.name}, welcome to our platform!`
    this.sendEmail(user.email, subject, body)
    this.logEmailSent(user.email, subject)
    this.trackEmailMetrics('welcome')
  }
  
  sendPasswordResetEmail(user: User): void {
    const subject = 'Password Reset'
    const body = `Hello ${user.name}, click here to reset your password.`
    this.sendEmail(user.email, subject, body)
    this.logEmailSent(user.email, subject)
    this.trackEmailMetrics('password_reset')
  }
}

// ✅ AFTER: Extract Common Method
class EmailNotification {
  sendWelcomeEmail(user: User): void {
    const email = {
      subject: 'Welcome!',
      body: `Hello ${user.name}, welcome to our platform!`
    }
    this.sendEmailWithTracking(user, email, 'welcome')
  }
  
  sendPasswordResetEmail(user: User): void {
    const email = {
      subject: 'Password Reset',
      body: `Hello ${user.name}, click here to reset your password.`
    }
    this.sendEmailWithTracking(user, email, 'password_reset')
  }
  
  private sendEmailWithTracking(user: User, email: EmailContent, eventType: string): void {
    this.sendEmail(user.email, email.subject, email.body)
    this.logEmailSent(user.email, email.subject)
    this.trackEmailMetrics(eventType)
  }
}

// Code Smell 3: Large Class
// ❌ BEFORE: God Object
class UserManager {
  // User CRUD operations
  createUser(userData: UserData): User { }
  updateUser(id: string, updates: Partial<User>): User { }
  deleteUser(id: string): void { }
  findUser(id: string): User { }
  
  // Authentication
  authenticate(email: string, password: string): boolean { }
  logout(userId: string): void { }
  resetPassword(email: string): void { }
  
  // Email operations
  sendWelcomeEmail(user: User): void { }
  sendPasswordResetEmail(user: User): void { }
  
  // Reporting
  getUserStats(): UserStats { }
  generateUserReport(): Report { }
  
  // Preferences
  updatePreferences(userId: string, prefs: Preferences): void { }
  getPreferences(userId: string): Preferences { }
}

// ✅ AFTER: Separated Responsibilities
class UserRepository {
  create(userData: UserData): User { }
  update(id: string, updates: Partial<User>): User { }
  delete(id: string): void { }
  findById(id: string): User { }
}

class AuthenticationService {
  authenticate(email: string, password: string): AuthResult { }
  logout(userId: string): void { }
  initiatePasswordReset(email: string): void { }
}

class EmailService {
  sendWelcomeEmail(user: User): void { }
  sendPasswordResetEmail(user: User): void { }
}

class UserReportingService {
  getUserStats(): UserStats { }
  generateUserReport(): Report { }
}

class UserPreferencesService {
  update(userId: string, prefs: Preferences): void { }
  get(userId: string): Preferences { }
}

// Code Smell 4: Switch Statements / Long Conditionals
// ❌ BEFORE
class PaymentProcessor {
  processPayment(payment: Payment): PaymentResult {
    switch (payment.type) {
      case 'credit_card':
        // Credit card processing logic
        return this.processCreditCard(payment)
      case 'paypal':
        // PayPal processing logic
        return this.processPayPal(payment)
      case 'bank_transfer':
        // Bank transfer logic
        return this.processBankTransfer(payment)
      case 'crypto':
        // Cryptocurrency logic
        return this.processCrypto(payment)
      default:
        throw new Error('Unsupported payment type')
    }
  }
}

// ✅ AFTER: Strategy Pattern
interface PaymentStrategy {
  process(payment: Payment): PaymentResult
}

class CreditCardStrategy implements PaymentStrategy {
  process(payment: Payment): PaymentResult {
    // Credit card specific logic
    return { success: true }
  }
}

class PayPalStrategy implements PaymentStrategy {
  process(payment: Payment): PaymentResult {
    // PayPal specific logic
    return { success: true }
  }
}

class PaymentProcessor {
  private strategies: Map<string, PaymentStrategy> = new Map([
    ['credit_card', new CreditCardStrategy()],
    ['paypal', new PayPalStrategy()],
    ['bank_transfer', new BankTransferStrategy()],
    ['crypto', new CryptoStrategy()]
  ])
  
  processPayment(payment: Payment): PaymentResult {
    const strategy = this.strategies.get(payment.type)
    
    if (!strategy) {
      throw new Error(`Unsupported payment type: ${payment.type}`)
    }
    
    return strategy.process(payment)
  }
}
```

### Rule RC-03: Safe Refactoring Practices
**MUST**: Ensure refactoring preserves functionality through comprehensive testing

```typescript
// Safe Refactoring Process
class RefactoringProcess {
  async refactorSafely<T>(
    targetCode: () => T,
    refactoredCode: () => T,
    testCases: TestCase<T>[]
  ): Promise<RefactoringResult> {
    
    // Step 1: Establish baseline with current implementation
    const baselineResults = await this.runTests(targetCode, testCases)
    
    if (!baselineResults.allPassed) {
      throw new Error('Cannot refactor: existing tests are failing')
    }
    
    // Step 2: Apply refactoring
    const refactoredResults = await this.runTests(refactoredCode, testCases)
    
    // Step 3: Verify behavior is preserved
    const behaviorPreserved = this.compareBehavior(baselineResults, refactoredResults)
    
    if (!behaviorPreserved) {
      throw new Error('Refactoring changed behavior - rollback required')
    }
    
    // Step 4: Performance comparison
    const performanceComparison = await this.comparePerformance(targetCode, refactoredCode)
    
    return {
      success: true,
      behaviorPreserved: true,
      performanceImprovement: performanceComparison.improvement,
      testResults: refactoredResults
    }
  }
  
  private async runTests<T>(code: () => T, testCases: TestCase<T>[]): Promise<TestResults> {
    const results: TestResult[] = []
    
    for (const testCase of testCases) {
      try {
        const result = code()
        const passed = testCase.assertion(result)
        results.push({ testCase: testCase.name, passed, result })
      } catch (error) {
        results.push({ testCase: testCase.name, passed: false, error })
      }
    }
    
    return {
      results,
      allPassed: results.every(r => r.passed)
    }
  }
}

// Example: Safe refactoring of calculation logic
describe('Price Calculator Refactoring', () => {
  const testCases = [
    {
      name: 'simple calculation',
      input: { items: [{ price: 10, quantity: 2 }], tax: 0.1 },
      expected: 22
    },
    {
      name: 'multiple items',
      input: { items: [{ price: 10, quantity: 1 }, { price: 20, quantity: 1 }], tax: 0.1 },
      expected: 33
    },
    {
      name: 'zero tax',
      input: { items: [{ price: 100, quantity: 1 }], tax: 0 },
      expected: 100
    }
  ]
  
  // Original implementation
  function calculateTotalOriginal(order: Order): number {
    let subtotal = 0
    for (let i = 0; i < order.items.length; i++) {
      subtotal += order.items[i].price * order.items[i].quantity
    }
    return subtotal + (subtotal * order.tax)
  }
  
  // Refactored implementation
  function calculateTotalRefactored(order: Order): number {
    const subtotal = order.items.reduce((sum, item) => sum + (item.price * item.quantity), 0)
    return subtotal * (1 + order.tax)
  }
  
  test('refactored version produces identical results', () => {
    testCases.forEach(testCase => {
      const originalResult = calculateTotalOriginal(testCase.input)
      const refactoredResult = calculateTotalRefactored(testCase.input)
      
      expect(refactoredResult).toBe(originalResult)
      expect(refactoredResult).toBe(testCase.expected)
    })
  })
  
  test('refactored version has better performance', () => {
    const largeOrder = {
      items: Array.from({ length: 1000 }, () => ({ price: Math.random() * 100, quantity: Math.floor(Math.random() * 10) + 1 })),
      tax: 0.08
    }
    
    const startOriginal = performance.now()
    calculateTotalOriginal(largeOrder)
    const endOriginal = performance.now()
    
    const startRefactored = performance.now()
    calculateTotalRefactored(largeOrder)
    const endRefactored = performance.now()
    
    const originalTime = endOriginal - startOriginal
    const refactoredTime = endRefactored - startRefactored
    
    // Refactored version should be at least as fast
    expect(refactoredTime).toBeLessThanOrEqual(originalTime * 1.1) // Allow 10% variance
  })
})

// Automated refactoring safety checks
class RefactoringSafetyChecker {
  static async verifyRefactoring(
    originalFunction: Function,
    refactoredFunction: Function,
    testInputs: any[]
  ): Promise<boolean> {
    
    for (const input of testInputs) {
      const originalOutput = await this.safeExecute(originalFunction, input)
      const refactoredOutput = await this.safeExecute(refactoredFunction, input)
      
      if (!this.deepEqual(originalOutput, refactoredOutput)) {
        console.error(`Behavior change detected for input:`, input)
        console.error(`Original output:`, originalOutput)
        console.error(`Refactored output:`, refactoredOutput)
        return false
      }
    }
    
    return true
  }
  
  private static async safeExecute(fn: Function, input: any): Promise<any> {
    try {
      return await fn(input)
    } catch (error) {
      return { error: error.message }
    }
  }
  
  private static deepEqual(a: any, b: any): boolean {
    return JSON.stringify(a) === JSON.stringify(b)
  }
}
```

---

## Legacy System Management

### Rule LS-01: Legacy System Assessment
**MUST**: Thoroughly assess legacy systems before making changes

```typescript
// Legacy System Assessment Framework
interface LegacySystemAssessment {
  codeQuality: CodeQualityMetrics
  technicalDebt: TechnicalDebtAnalysis
  businessValue: BusinessValueAssessment
  riskAnalysis: RiskAssessment
  modernizationStrategy: ModernizationOptions
}

class LegacySystemAnalyzer {
  async assessSystem(codebase: Codebase): Promise<LegacySystemAssessment> {
    const codeQuality = await this.analyzeCodeQuality(codebase)
    const technicalDebt = await this.analyzeTechnicalDebt(codebase)
    const businessValue = await this.assessBusinessValue(codebase)
    const riskAnalysis = await this.analyzeRisks(codebase)
    const modernizationStrategy = this.recommendModernizationStrategy(
      codeQuality,
      technicalDebt,
      businessValue,
      riskAnalysis
    )
    
    return {
      codeQuality,
      technicalDebt,
      businessValue,
      riskAnalysis,
      modernizationStrategy
    }
  }
  
  private async analyzeCodeQuality(codebase: Codebase): Promise<CodeQualityMetrics> {
    return {
      cyclomaticComplexity: await this.calculateComplexity(codebase),
      testCoverage: await this.calculateTestCoverage(codebase),
      codeSmells: await this.identifyCodeSmells(codebase),
      duplication: await this.calculateDuplication(codebase),
      maintainabilityIndex: await this.calculateMaintainabilityIndex(codebase)
    }
  }
  
  private async analyzeTechnicalDebt(codebase: Codebase): Promise<TechnicalDebtAnalysis> {
    return {
      outdatedDependencies: await this.findOutdatedDependencies(codebase),
      securityVulnerabilities: await this.scanSecurityVulnerabilities(codebase),
      performanceBottlenecks: await this.identifyPerformanceIssues(codebase),
      architecturalProblems: await this.identifyArchitecturalIssues(codebase),
      estimatedRemediationEffort: await this.estimateRemediationEffort(codebase)
    }
  }
}

// Legacy Code Documentation Generator
class LegacyCodeDocumenter {
  async generateSystemDocumentation(codebase: Codebase): Promise<SystemDocumentation> {
    // Reverse engineer documentation from code
    const architecture = await this.reverseEngineerArchitecture(codebase)
    const dataFlow = await this.mapDataFlow(codebase)
    const dependencies = await this.mapDependencies(codebase)
    const businessRules = await this.extractBusinessRules(codebase)
    
    return {
      systemOverview: architecture,
      dataFlowDiagrams: dataFlow,
      dependencyMap: dependencies,
      businessLogic: businessRules,
      apiDocumentation: await this.generateApiDocumentation(codebase)
    }
  }
  
  private async reverseEngineerArchitecture(codebase: Codebase): Promise<ArchitectureDiagram> {
    // Analyze file structure and imports to understand architecture
    const modules = await this.identifyModules(codebase)
    const relationships = await this.mapModuleRelationships(modules)
    
    return {
      layers: this.identifyArchitecturalLayers(modules),
      components: modules,
      relationships,
      patterns: this.identifyArchitecturalPatterns(relationships)
    }
  }
}
```

### Rule LS-02: Incremental Modernization Strategy
**MUST**: Modernize legacy systems incrementally using the Strangler Fig pattern

```typescript
// Strangler Fig Pattern Implementation
class LegacyModernizationOrchestrator {
  private routingRules: RoutingRule[] = []
  private legacySystem: LegacySystem
  private modernSystems: Map<string, ModernSystem> = new Map()
  
  constructor(legacySystem: LegacySystem) {
    this.legacySystem = legacySystem
  }
  
  // Gradually route traffic from legacy to modern systems
  async routeRequest(request: Request): Promise<Response> {
    const targetSystem = this.determineTargetSystem(request)
    
    switch (targetSystem.type) {
      case 'legacy':
        return await this.legacySystem.handleRequest(request)
      
      case 'modern':
        const modernSystem = this.modernSystems.get(targetSystem.systemId)
        if (!modernSystem) {
          // Fallback to legacy if modern system unavailable
          return await this.legacySystem.handleRequest(request)
        }
        return await modernSystem.handleRequest(request)
      
      case 'parallel':
        // Run both systems in parallel for comparison
        return await this.runParallelExecution(request, targetSystem)
      
      default:
        return await this.legacySystem.handleRequest(request)
    }
  }
  
  // Gradual migration phases
  async addModernizedComponent(componentName: string, modernSystem: ModernSystem): Promise<void> {
    // Phase 1: Deploy modern system alongside legacy (no traffic)
    this.modernSystems.set(componentName, modernSystem)
    
    // Phase 2: Route test traffic to modern system
    this.addRoutingRule({
      pattern: `test-${componentName}`,
      target: { type: 'modern', systemId: componentName },
      percentage: 0 // Start with 0% traffic
    })
    
    // Phase 3: Gradually increase traffic to modern system
    await this.graduallyIncreaseTraffic(componentName)
    
    // Phase 4: Monitor and verify
    await this.monitorMigration(componentName)
    
    // Phase 5: Complete migration when confident
    await this.completeMigration(componentName)
  }
  
  private async graduallyIncreaseTraffic(componentName: string): Promise<void> {
    const trafficPercentages = [1, 5, 10, 25, 50, 75, 100]
    
    for (const percentage of trafficPercentages) {
      await this.updateTrafficPercentage(componentName, percentage)
      await this.waitAndMonitor(componentName, percentage)
      
      const healthCheck = await this.performHealthCheck(componentName)
      if (!healthCheck.healthy) {
        await this.rollbackTraffic(componentName)
        throw new Error(`Migration failed at ${percentage}% traffic`)
      }
    }
  }
  
  private async runParallelExecution(request: Request, targetSystem: TargetSystem): Promise<Response> {
    // Execute both legacy and modern systems
    const [legacyResponse, modernResponse] = await Promise.allSettled([
      this.legacySystem.handleRequest(request),
      this.modernSystems.get(targetSystem.systemId)!.handleRequest(request)
    ])
    
    // Compare results for verification
    this.compareResults(request, legacyResponse, modernResponse)
    
    // Return legacy response while monitoring modern system
    if (legacyResponse.status === 'fulfilled') {
      return legacyResponse.value
    } else {
      throw legacyResponse.reason
    }
  }
}

// Database Migration Strategy
class DatabaseMigrationStrategy {
  async migrateDatabase(
    legacyDb: LegacyDatabase,
    modernDb: ModernDatabase,
    migrationPlan: MigrationPlan
  ): Promise<void> {
    
    // Phase 1: Setup data synchronization
    const synchronizer = new DataSynchronizer(legacyDb, modernDb)
    await synchronizer.setupReplication()
    
    // Phase 2: Migrate historical data
    await this.migrateHistoricalData(legacyDb, modernDb, migrationPlan)
    
    // Phase 3: Dual-write pattern (write to both databases)
    await this.enableDualWrite(legacyDb, modernDb)
    
    // Phase 4: Verify data consistency
    const consistencyCheck = await this.verifyDataConsistency(legacyDb, modernDb)
    if (!consistencyCheck.consistent) {
      throw new Error('Data consistency check failed')
    }
    
    // Phase 5: Switch reads to modern database gradually
    await this.graduallyMigrateReads(legacyDb, modernDb)
    
    // Phase 6: Stop dual-write and use only modern database
    await this.completeDatabaseMigration(legacyDb, modernDb)
  }
  
  private async migrateHistoricalData(
    legacyDb: LegacyDatabase,
    modernDb: ModernDatabase,
    plan: MigrationPlan
  ): Promise<void> {
    
    for (const table of plan.tables) {
      console.log(`Migrating table: ${table.name}`)
      
      const batchSize = 1000
      let offset = 0
      let hasMore = true
      
      while (hasMore) {
        const batch = await legacyDb.query(
          `SELECT * FROM ${table.name} LIMIT ${batchSize} OFFSET ${offset}`
        )
        
        if (batch.length === 0) {
          hasMore = false
          continue
        }
        
        // Transform data according to migration plan
        const transformedData = this.transformData(batch, table.transformation)
        
        // Insert into modern database
        await modernDb.batchInsert(table.modernTableName, transformedData)
        
        offset += batchSize
        
        // Progress tracking
        console.log(`Migrated ${offset} records from ${table.name}`)
      }
    }
  }
}

// Legacy API Wrapper Strategy
class LegacyApiWrapper {
  constructor(
    private legacyService: LegacyService,
    private modernApiSpec: OpenApiSpec
  ) {}
  
  // Wrap legacy API with modern interface
  async createModernApiEndpoint(endpoint: ApiEndpoint): Promise<ModernApiHandler> {
    return async (request: ModernRequest): Promise<ModernResponse> => {
      try {
        // Transform modern request to legacy format
        const legacyRequest = this.transformToLegacyRequest(request, endpoint)
        
        // Call legacy service
        const legacyResponse = await this.legacyService.call(legacyRequest)
        
        // Transform legacy response to modern format
        const modernResponse = this.transformToModernResponse(legacyResponse, endpoint)
        
        return modernResponse
      } catch (error) {
        // Handle legacy errors and transform to modern error format
        return this.transformLegacyError(error, endpoint)
      }
    }
  }
  
  private transformToLegacyRequest(modernRequest: ModernRequest, endpoint: ApiEndpoint): LegacyRequest {
    // Map modern JSON structure to legacy format
    const mapping = endpoint.requestMapping
    
    return {
      method: mapping.method || modernRequest.method,
      path: this.transformPath(modernRequest.path, mapping.pathTransform),
      headers: this.transformHeaders(modernRequest.headers, mapping.headerMapping),
      body: this.transformRequestBody(modernRequest.body, mapping.bodyTransform)
    }
  }
  
  private transformToModernResponse(legacyResponse: LegacyResponse, endpoint: ApiEndpoint): ModernResponse {
    const mapping = endpoint.responseMapping
    
    return {
      status: legacyResponse.statusCode,
      headers: this.transformResponseHeaders(legacyResponse.headers),
      body: this.transformResponseBody(legacyResponse.body, mapping.bodyTransform)
    }
  }
}
```

### Rule LS-03: Risk Mitigation in Legacy Changes
**MUST**: Implement comprehensive risk mitigation when modifying legacy systems

```typescript
// Legacy Change Risk Management
class LegacyChangeManager {
  async planLegacyChange(changeRequest: LegacyChangeRequest): Promise<LegacyChangeExecution> {
    // Risk Assessment
    const riskAssessment = await this.assessChangeRisk(changeRequest)
    
    if (riskAssessment.riskLevel === 'HIGH') {
      throw new Error('High-risk changes require additional approval and planning')
    }
    
    // Create comprehensive backup strategy
    const backupPlan = await this.createBackupPlan(changeRequest.affectedSystems)
    
    // Plan rollback strategy
    const rollbackPlan = await this.createRollbackPlan(changeRequest)
    
    // Create testing strategy
    const testingPlan = await this.createTestingPlan(changeRequest)
    
    return {
      changeRequest,
      riskAssessment,
      backupPlan,
      rollbackPlan,
      testingPlan,
      approvalStatus: 'PENDING'
    }
  }
  
  async executeLegacyChange(execution: LegacyChangeExecution): Promise<ChangeResult> {
    // Pre-change validation
    await this.validatePreConditions(execution)
    
    // Create comprehensive backup
    const backupResult = await this.executeBackupPlan(execution.backupPlan)
    
    if (!backupResult.success) {
      throw new Error('Backup failed - aborting change')
    }
    
    try {
      // Execute change in controlled manner
      const changeResult = await this.executeChangeWithMonitoring(execution)
      
      // Post-change validation
      const validationResult = await this.validatePostChange(execution)
      
      if (!validationResult.success) {
        // Automatic rollback on validation failure
        await this.executeRollback(execution.rollbackPlan)
        throw new Error('Post-change validation failed - change rolled back')
      }
      
      return {
        success: true,
        changeId: execution.changeRequest.id,
        backupId: backupResult.backupId,
        completedAt: new Date()
      }
      
    } catch (error) {
      // Execute rollback on any failure
      await this.executeRollback(execution.rollbackPlan)
      throw error
    }
  }
  
  private async assessChangeRisk(changeRequest: LegacyChangeRequest): Promise<RiskAssessment> {
    const factors = {
      systemCriticality: this.assessSystemCriticality(changeRequest.affectedSystems),
      changeComplexity: this.assessChangeComplexity(changeRequest.changes),
      testCoverage: await this.assessTestCoverage(changeRequest.affectedSystems),
      documentationQuality: await this.assessDocumentationQuality(changeRequest.affectedSystems),
      teamFamiliarity: this.assessTeamFamiliarity(changeRequest.affectedSystems),
      rollbackComplexity: this.assessRollbackComplexity(changeRequest.changes)
    }
    
    const riskScore = this.calculateRiskScore(factors)
    
    return {
      riskLevel: this.determineRiskLevel(riskScore),
      riskFactors: factors,
      riskScore,
      mitigationStrategies: this.recommendMitigationStrategies(factors)
    }
  }
  
  private async createBackupPlan(affectedSystems: LegacySystem[]): Promise<BackupPlan> {
    const backupTasks: BackupTask[] = []
    
    for (const system of affectedSystems) {
      // Database backups
      if (system.databases) {
        for (const db of system.databases) {
          backupTasks.push({
            type: 'database',
            target: db.connectionString,
            strategy: 'full_backup',
            estimatedTime: this.estimateBackupTime(db)
          })
        }
      }
      
      // Code backups
      backupTasks.push({
        type: 'code',
        target: system.codeRepository,
        strategy: 'git_tag',
        estimatedTime: '5 minutes'
      })
      
      // Configuration backups
      if (system.configurations) {
        backupTasks.push({
          type: 'configuration',
          target: system.configurations,
          strategy: 'file_copy',
          estimatedTime: '2 minutes'
        })
      }
    }
    
    return {
      tasks: backupTasks,
      totalEstimatedTime: this.calculateTotalBackupTime(backupTasks),
      verificationSteps: this.createBackupVerificationSteps(backupTasks)
    }
  }
  
  private async executeChangeWithMonitoring(execution: LegacyChangeExecution): Promise<ChangeExecutionResult> {
    const monitor = new LegacySystemMonitor(execution.changeRequest.affectedSystems)
    
    // Start monitoring
    await monitor.startMonitoring()
    
    // Execute changes step by step
    const results: StepResult[] = []
    
    for (const step of execution.changeRequest.steps) {
      console.log(`Executing step: ${step.description}`)
      
      const stepResult = await this.executeChangeStep(step)
      results.push(stepResult)
      
      if (!stepResult.success) {
        throw new Error(`Step failed: ${step.description} - ${stepResult.error}`)
      }
      
      // Wait and monitor after each step
      await this.waitAndMonitorStability(monitor, step.stabilizationTime || 30000)
    }
    
    // Stop monitoring
    const monitoringResults = await monitor.stopMonitoring()
    
    return {
      stepResults: results,
      monitoringResults,
      success: results.every(r => r.success)
    }
  }
}

// Legacy Testing Strategy
class LegacyTestingStrategy {
  async createComprehensiveTestSuite(system: LegacySystem): Promise<LegacyTestSuite> {
    return {
      characterizationTests: await this.createCharacterizationTests(system),
      regressionTests: await this.createRegressionTests(system),
      integrationTests: await this.createIntegrationTests(system),
      performanceTests: await this.createPerformanceTests(system),
      securityTests: await this.createSecurityTests(system)
    }
  }
  
  private async createCharacterizationTests(system: LegacySystem): Promise<CharacterizationTest[]> {
    // Create tests that capture current behavior
    const tests: CharacterizationTest[] = []
    
    // Analyze existing API endpoints
    const endpoints = await this.discoverApiEndpoints(system)
    
    for (const endpoint of endpoints) {
      // Generate test cases based on existing usage patterns
      const testCases = await this.generateTestCasesFromLogs(endpoint)
      
      for (const testCase of testCases) {
        tests.push({
          name: `characterize_${endpoint.name}_${testCase.scenario}`,
          input: testCase.input,
          expectedOutput: testCase.currentOutput, // Capture current behavior
          description: `Characterizes current behavior of ${endpoint.name} for ${testCase.scenario}`
        })
      }
    }
    
    return tests
  }
  
  private async createRegressionTests(system: LegacySystem): Promise<RegressionTest[]> {
    // Create tests that prevent regression of known good behavior
    const criticalPaths = await this.identifyCriticalPaths(system)
    const regressionTests: RegressionTest[] = []
    
    for (const path of criticalPaths) {
      regressionTests.push({
        name: `regression_${path.name}`,
        steps: path.steps,
        expectedBehavior: path.currentBehavior,
        criticalityLevel: path.businessImpact
      })
    }
    
    return regressionTests
  }
}
```

---

## Key Implementation Guidelines for AI Systems

### When Building Software:

#### Phase 1: Foundation (Always Apply)
- **Start with working software** - correctness over cleverness
- **Use meaningful names** - code should be self-documenting  
- **Keep functions small** - single responsibility, minimal arguments
- **Fail fast** - validate early with clear error messages
- **Write tests first** - characterize behavior before changing

#### Phase 2: Structure (As Complexity Grows)
- **Separate concerns** - different responsibilities in different classes
- **Inject dependencies** - depend on abstractions, not implementations
- **Eliminate duplication** - DRY principle with extracted methods/classes
- **Guard against side effects** - pure functions where possible
- **Use defensive programming** - validate inputs and system state

#### Phase 3: Evolution (Ongoing Maintenance)
- **Refactor systematically** - identify smells, change incrementally, test continuously
- **Document architectural decisions** - capture why, not just how
- **Monitor and measure** - performance, errors, usage patterns
- **Plan for legacy** - today's code is tomorrow's legacy system

#### Phase 4: Collaboration (Team Development)
- **Follow consistent conventions** - formatting, naming, structure
- **Review code regularly** - multiple perspectives improve quality
- **Share knowledge** - pair programming, documentation, mentoring
- **Automate quality checks** - testing, linting, security scanning

### For Legacy Systems:
1. **Assess thoroughly** before making any changes
2. **Modernize incrementally** using strangler fig pattern
3. **Mitigate risks** with comprehensive backup and rollback plans
4. **Test extensively** with characterization and regression tests
5. **Monitor continuously** during and after changes

### Universal Principles:
- **Simplicity over complexity** - choose the simplest solution that works
- **Readability over cleverness** - optimize for the next developer
- **Maintainability over performance** - unless performance is critical
- **Working software over comprehensive documentation** - but document decisions
- **Responding to change over following a plan** - but have a plan

This comprehensive software development framework synthesizes the best practices from Clean Code, Code Complete, The Pragmatic Programmer, Refactoring principles, Code Simplicity, and Legacy Re-engineering methodologies into a unified, non-conflicting set of rules for AI systems to follow.