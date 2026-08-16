# PHPUnit — Unit Testing Framework

## RideRentPro Unit Test

### Overview

[PHPUnit](https://phpunit.de/) is a unit testing framework for PHP applications used to test individual functions or small components independently.

RideRentPro uses **PHPUnit** for automated unit testing. The primary unit test target is:

`app/config/functions.php`

The tests verify that application functions return the expected results across various inputs and edge cases.

---

## Basic Example

The following example tests the `format_currency()` function:

```php
function format_currency($amount) {
    return '৳' . number_format($amount, 2);
}
```

### Test Implementation

```php
public function testFormatCurrencyWithDecimal(): void
{
    $result = format_currency(1234.56);

    $this->assertSame('৳1,234.56', $result);
}
```

The test verifies whether `format_currency()` returns exactly `৳1,234.56`. The `$this->assertSame()` assertion compares the actual result directly against the expected value.

---

## Usage

Run PHPUnit tests directly from the RideRentPro project root directory.

* **Run All Tests**
  ```bash
  vendor/bin/phpunit
  ```

* **Run Only Unit Tests**
  ```bash
  vendor/bin/phpunit tests/Unit
  ```

---

## Functions Under Test

The following core functions in `app/config/functions.php` are covered:

* `is_logged_in()` — Session authentication state
* `get_user_role()` — Role determination (Admin, Owner, Driver, Customer)
* `format_date()` — Date formatting logic
* `format_currency()` — Currency string formatting
* `upload_file()` — Validation for invalid or oversized file uploads

---

## Test Class Structure

```php
<?php

use PHPUnit\Framework\TestCase;

class FunctionsTest extends TestCase
{
    public function testFormatCurrencyWithDecimal(): void
    {
        $this->assertSame(
            '৳1,234.56',
            format_currency(1234.56)
        );
    }

    public function testFormatCurrencyWithInteger(): void
    {
        $this->assertSame(
            '৳1,000.00',
            format_currency(1000)
        );
    }

    public function testFormatDate(): void
    {
        $this->assertSame(
            'January 1, 2024',
            format_date('2024-01-01')
        );
    }

    public function testEmptySession(): void
    {
        $this->assertFalse(is_logged_in());
    }

    public function testCustomerSession(): void
    {
        $_SESSION['customer_id'] = 1;

        $this->assertTrue(is_logged_in());
        $this->assertSame('customer', get_user_role());
    }
}
```

---

## Test Cases Summary

| Function | Covered Test Cases |
| :--- | :--- |
| `is_logged_in()` | Empty session state, active user sessions |
| `get_user_role()` | Admin, owner, driver, and customer role verification |
| `format_date()` | Valid date string formats |
| `format_currency()` | Decimal, integer, zero, and single-decimal inputs |
| `upload_file()` | Missing payloads, unsupported PDF uploads, file sizes > 2 MB |
