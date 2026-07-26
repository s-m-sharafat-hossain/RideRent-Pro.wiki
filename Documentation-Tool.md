<html>
<body>
<!--StartFragment--><p data-pm-slice="1 3 []"><span>&lt;div align="center"&gt;</span></p><h1><span>RideRent Pro</span></h1><h2><span>Programming Documentation Tools</span></h2><p><em><span>Premium Transport Solution</span></em></p><p><em><span>"Rent Smart. Ride Safe. Drive Easy."</span></em></p><p><span>&lt;/div&gt;</span></p><p><span>&lt;br&gt;</span></p><h2><span>Documentation Tool: phpDocumentor (For PHP)</span></h2><h3><span>Installation Process:</span></h3><p><span>Follow the official installation guide below:</span></p><p><strong><span>Official Website:</span></strong></p><p><a href="https://www.phpdoc.org/"><span>https://www.phpdoc.org/</span></a></p><p><strong><span>Installation using Composer</span></strong></p><pre dir="ltr"><code dir="ltr"><span>composer require --dev phpdocumentor/phpdocumentor</span></code></pre><p><strong><span>Verify installation:</span></strong></p><pre dir="ltr"><code dir="ltr"><span>phpdoc --version</span></code></pre><h3><span>Using phpDocumentor:</span></h3><p><span>Generate documentation from your PHP source code:</span></p><pre dir="ltr"><code dir="ltr"><span>phpdoc -d src -t docs</span></code></pre><p><span>Where</span></p><ul data-spread="false"><li><p><strong><span>src</span></strong><span> = PHP source code folder</span></p></li><li><p><strong><span>docs</span></strong><span> = Generated HTML documentation</span></p></li></ul><p><span>After completion, open</span></p><pre dir="ltr"><code dir="ltr"><span>docs/index.html</span></code></pre><p><span>to view the documentation.</span></p><div><hr></div><h2><span>Source Code Documentation Example:</span></h2><h3><span>PHP Source Code</span></h3><pre dir="ltr"><code dir="ltr"><span>&lt;?php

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
}</span></code></pre><h3><span>Generated HTML Documentation</span></h3><p><span>The generated documentation includes:</span></p><ul data-spread="false"><li><p><span>Class List</span></p></li><li><p><span>Function List</span></p></li><li><p><span>Parameters</span></p></li><li><p><span>Return Types</span></p></li><li><p><span>Author Information</span></p></li><li><p><span>Version History</span></p></li><li><p><span>Namespace Structure</span></p></li><li><p><span>Search Function</span></p></li><li><p><span>Navigation Sidebar</span></p></li></ul><p><strong><span>Output:</span></strong></p><pre dir="ltr"><code dir="ltr"><span>RideRent Pro Documentation

Classes
 └─ BookingService

Methods
 ├─ calculateTotal()

Parameters
 ├─ pricePerDay : float
 └─ days : int

Returns
 └─ float</span></code></pre><div><hr></div><h2><span>Documentation Tool for Database:</span></h2><p><span>Since RideRent Pro uses MySQL, use </span><strong><span>MySQL Workbench</span></strong><span>.</span></p><p><span>It automatically documents:</span></p><ul data-spread="false"><li><p><span>ER Diagram</span></p></li><li><p><span>Tables</span></p></li><li><p><span>Relationships</span></p></li><li><p><span>Keys</span></p></li><li><p><span>Constraints</span></p></li></ul><p><span>Export as PDF or PNG.</span></p><div><hr></div><h2><span>Documentation Tool for Flutter: DartDoc</span></h2><h3><span>Installation:</span></h3><pre dir="ltr"><code dir="ltr"><span>flutter pub global activate dartdoc</span></code></pre><p><span>Generate documentation:</span></p><pre dir="ltr"><code dir="ltr"><span>dart doc</span></code></pre><p><span>Open:</span></p><pre dir="ltr"><code dir="ltr"><span>doc/api/index.html</span></code></pre><h3><span>Source code for DartDoc:</span></h3><pre dir="ltr"><code dir="ltr"><span>class BookingService {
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
}</span></code></pre><div><hr></div><h2><span>Documentation Tool Summary:</span></h2>
Component | Documentation Tool
-- | --
PHP Backend | phpDocumentor
Flutter App | DartDoc
Database | MySQL Workbench
API | Swagger (OpenAPI)
Project Documentation | GitHub Wiki

<!--EndFragment-->
</body>
</html>