## 1. Coding Style

A single coding style is enforced throughout the project.

- Indentation uses 2 spaces  
- Logical sections are separated using blank lines  
- Spacing is applied consistently around operators  
- Code should not be compressed or written in dense form  
- Complex expressions should be broken into readable parts  

### Good
```ts
const totalPrice = basePrice + tax;

if (totalPrice > MAX_LIMIT) {
  applyDiscount(totalPrice);
}
````

### Bad

```ts
const t=basePrice+tax;if(t>MAX_LIMIT){applyDiscount(t);}
```

---

## 2. Naming Conventions

All identifiers must be meaningful and consistent.

* Variables and functions use `camelCase`
* Components, types, and interfaces use `PascalCase`
* Prisma models use singular `PascalCase`
* Constants use `UPPER_SNAKE_CASE`

### Good

```ts
const selectedSeatIds = [];
function createBooking() {}
```

### Bad

```ts
const x = [];
function doStuff() {}
```

Meaningful naming improves readability and reduces confusion. 

---

## 3. Formatting and Tooling

Formatting and code quality are enforced using automated tools.

* Prettier is used for consistent formatting
* ESLint is used to enforce coding rules
* TypeScript strict mode is enabled

All code must pass formatting, linting, and type checks before being committed.

---

## 4. Comments

Comments are used only when necessary.

* Explain why something is done, not what the code is doing
* Avoid redundant comments
* Document assumptions and non-obvious logic

### Good

```ts
// Prevent duplicate bookings by validating inside transaction
```

### Bad

```ts
// Add 1 to count
count = count + 1;
```

Well-written code should remain largely self-explanatory. 

---

## 5. Functional Decomposition

Each function and component should have a single responsibility.

* Break large functions into smaller reusable units
* Avoid mixing business logic with UI logic
* Keep modules focused and cohesive

### Good

```ts
function calculateTotal(price: number, tax: number) {
  return price + tax;
}
```

### Bad

```ts
function processOrder(order) {
  // calculates price
  // updates UI
  // sends API request
  // logs analytics
}
```

---

## 6. Control Flow

Control flow must be simple and predictable.

* Avoid unnecessary use of `break` and `continue`
* Avoid scattered return statements
* Use early return only when it improves clarity

### Good

```ts
function isValidUser(user) {
  if (!user) {
    return false;
  }
  return user.isActive;
}
```

### Bad

```ts
function isValidUser(user) {
  if (!user) return false;
  if (user.isActive) return true;
  return false;
}
```

---

## 7. Braces and Indentation

Braces must follow a consistent structure.

* All nested blocks must be properly indented
* Braces must clearly define logical sections
* The same brace style must be used throughout

### Good

```ts
if (isAvailable) {
  bookSeat();
}
```

### Bad

```ts
if (isAvailable)
  bookSeat();
```

---

## 8. Constants and Code Reuse

The project avoids hardcoded values and duplicated logic.

* Replace repeated values with named constants
* Avoid “magic numbers”
* Reuse logic instead of duplicating code

### Good

```ts
const MAX_BOOKINGS = 5;

if (bookings.length > MAX_BOOKINGS) {
  rejectBooking();
}
```

### Bad

```ts
if (bookings.length > 5) {
  rejectBooking();
}
```

---

## 9. Technology-Specific Guidelines

### TypeScript

* Strong typing is required
* Avoid use of `any`
* Define clear types for shared structures

### Next.js

* Follow App Router conventions
* Keep page files minimal
* Delegate logic to components or services

### tRPC

* Use descriptive procedure names
* Validate all inputs
* Keep business logic separate from routing

### Prisma

* Use singular model names
* Keep queries readable and structured

---

## 10. Testing Standards

Testing is a core part of the project.

The system includes:

* Unit testing for individual functions and components
* Integration testing for interactions between modules
* Load testing for performance under high usage

### Good

```ts
it("calculates total correctly", () => {
  expect(calculateTotal(10, 2)).toBe(12);
});
```

### Bad

```ts
it("works", () => {
  expect(true).toBe(true);
});
```

All tests must pass before changes are accepted. 

---




