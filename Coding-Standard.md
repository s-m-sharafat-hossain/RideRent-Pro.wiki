# Coding Standards
# Naming Conventions

Standardized naming conventions help ensure that every RideRent Pro team member can easily read, maintain, and extend code written by others.

| Artifact Type | Naming Convention | Example |
|---------------|-------------------|---------|
| Classes | **UpperCamelCase** | `RentalCard`, `BookingManager`, `UserProfileController` |
| Functions & Methods | **lowerCamelCase** | `calculateTotalFare()`, `fetchAvailableRides()` |
| Variables | **lowerCamelCase** | `isVehicleAvailable`, `totalAmount`, `useLocalStorage()` |
| Files & Folders | **snake_case** | `ride_details_card.jsx`, `booking_service.php` |
| Database Tables & Columns | **snake_case** | `rented_rides`, `registration_number` |
# PHP Coding Guidelines

## Rules

- Use **camelCase** for variables and method names.
- Use **PascalCase** for class names.
- Place the opening brace `{` of **classes** and **methods** on a **new line**.
- Use **4 spaces** for indentation.
- Always include `declare(strict_types=1);` at the top of every PHP file.

---

## Example

```php
<?php

declare(strict_types=1);

namespace App\Services;

class BookingService
{
    private const MAX_RETRIES = 3;

    public function processBooking(int $userId, float $totalAmount): bool
    {
        if ($totalAmount <= 0) {
            return false;
        }

        return true;
    }
}
```

# MySQL Guidelines
*   SQL keywords in UPPERCASE (SELECT, FROM, WHERE, JOIN). 
*   Plural snake_case for tables (rented_rides); singular for columns (registration_number). 
*   Primary key = id, Foreign key = singular_table_name_id (user_id). 

### Table Schema (DDL)

```sql
CREATE TABLE rented_rides (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    registration_number VARCHAR(20) NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    is_active TINYINT(1) DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```
## Flutter / Dart Guidelines

- Use `lowerCamelCase` for variables, functions, and constants.
- Use `UpperCamelCase` for Widgets/Classes and `lower_snake_case.dart` for filenames.
- Use 2 spaces for indentation and **ALWAYS** use trailing commas after widget parameters.

```dart
import 'package:flutter/material.dart';

class RentalCard extends StatelessWidget {
  final String rideTitle;
  final double fareAmount;

  const RentalCard({
    super.key,
    required this.rideTitle,
    required this.fareAmount,
  });

  Widget build(BuildContext context) {
    return ListTile(
      title: Text(rideTitle),
      subtitle: Text('\$$fareAmount'),
    );
  }
}
```

### Column Description

| Column | Data Type | Description |
|---------|-----------|-------------|
| `id` | BIGINT UNSIGNED | Unique rental record ID (Primary Key). |
| `user_id` | BIGINT UNSIGNED | ID of the user who rented the ride. |
| `registration_number` | VARCHAR(20) | Vehicle registration number. |
| `total_amount` | DECIMAL(10,2) | Total rental payment. |
| `is_active` | TINYINT(1) | Rental status (`1` = Active, `0` = Inactive). |
| `created_at` | TIMESTAMP | Record creation timestamp. |

