# RideRent Pro

## Programming Documentation Tools

**Premium Transport Solution**

> "Rent Smart. Ride Safe. Drive Easy."

---

## Documentation Tool: phpDocumentor (For PHP)

### Installation Process:

Follow the official installation guide below:

### Official Website:

[https://www.phpdoc.org/](https://www.phpdoc.org/)

### Installation using Composer

```bash
composer require --dev phpdocumentor/phpdocumentor
```

### Verify installation:

```bash
phpdoc --version
```

### Using phpDocumentor:

Generate documentation from your PHP source code:

```bash
phpdoc -d src -t docs
```

Where:

- `src` = PHP source code folder
- `docs` = Generated HTML documentation

After completion, open:

```text
docs/index.html
```

to view the documentation.

---

## Source Code Documentation Example:

### PHP Source Code

```php
<?php

/**
 * Booking Service
 *
 * Handles booking operations for RideRent Pro.
 *
 * @author Team RideRent
 * @version 1.0
 */
class BookingService
{
    /**
     * Calculate total rental cost.
     *
     * @param float $pricePerDay
     * @param int $days
     * @return float
     */
    public function calculateTotal(float $pricePerDay, int $days): float
    {
        return $pricePerDay * $days;
    }
}
```

### Generated HTML Documentation

The generated documentation includes:

- Class List
- Function List
- Parameters
- Return Types
- Author Information
- Version History
- Namespace Structure
- Search Function
- Navigation Sidebar

### Output:

```text
RideRent Pro Documentation

Classes
 └─ BookingService

Methods
 ├─ calculateTotal()

Parameters
 ├─ pricePerDay : float
 └─ days : int

Returns
 └─ float
```

---

## Documentation Tool for Database:

Since RideRent Pro uses MySQL, use **MySQL Workbench**.

It automatically documents:

- ER Diagram
- Tables
- Relationships
- Keys
- Constraints

Export as PDF or PNG.

---

## Documentation Tool for Flutter: DartDoc

### Installation:

```bash
flutter pub global activate dartdoc
```

### Generate documentation:

```bash
dart doc
```

### Open:

```text
doc/api/index.html
```

### Source code for DartDoc:

```dart
class BookingService {
  /// Calculates the total rental cost.
  ///
  /// Parameters:
  /// * [pricePerDay] - Rental price for one day.
  /// * [days] - Number of rental days.
  ///
  /// Returns:
  /// Total rental amount.
  double calculateTotal(double pricePerDay, int days) {
    return pricePerDay * days;
  }

  /// Calculates discount amount.
  ///
  /// Parameters:
  /// * [totalAmount] - Original rental amount.
  /// * [discountPercent] - Discount percentage.
  ///
  /// Returns:
  /// Discounted total amount.
  double applyDiscount(double totalAmount, double discountPercent) {
    return totalAmount - (totalAmount * discountPercent / 100);
  }
}
```

---

## Documentation Tool Summary:

| Component | Documentation Tool |
|---|---|
| **PHP Backend** | **phpDocumentor** |
| **Flutter App** | **DartDoc** |
| **Database** | **MySQL Workbench** |
| **API** | **Swagger (OpenAPI)** |
| **Project Documentation** | **GitHub Wiki** |