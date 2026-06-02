# Oladoye-Mayowa-Task-1
## 🛠️ Data Cleaning Methodology & Best Practices

To transform the raw dataset from a messy, unorganized state into a reliable asset for reporting and dashboard design, the following standard data cleaning pipeline was implemented:

### 1. Handling Missing & Null Values
* **Identification:** Used conditional formatting and filtering to locate blank cells across critical columns like `CouponCode` and `ReferralSource`.
* **Treatment:** Instead of deleting rows and losing valuable order data, missing categorical fields were filled with standard placeholders (e.g., replacing blank coupon fields with `"No Coupon"`).

### 2. Standardizing Date Formats
* **The Problem:** Raw date entries often import with mixed layouts, including varying timestamp formats or text-based anomalies (as seen in the raw `Date` entries).
* **The Fix:** Standardized all dates to a uniform `YYYY-MM-DD` structure to ensure chronological sorting, accurate time-series analysis, and smooth trend parsing.

### 3. Text Normalization & Case Consistency
* **Trimming Spaces:** Applied the `TRIM` function across text columns (like `Product`, `PaymentMethod`, and `OrderStatus`) to eliminate accidental leading or trailing spaces that disrupt string matching.
* **Case Correction:** Converted mixed-case inputs into a uniform format (e.g., forcing all coupon codes to `UPPERCASE` like `SAVE10` or `WINTER15`) so that categorical filtering tracks accurately.

### 4. Data Type Validation & Integrity Checks
* **Numeric Alignment:** Validated that numeric fields (`Quantity`, `UnitPrice`, and `TotalPrice`) were strictly formatted as numbers/currency rather than stored as text, allowing mathematical formulas to calculate perfectly.
* **Logical Audits:** Verified the mathematical integrity of the dataset by confirming that `Quantity` × `UnitPrice` correctly aligned with the `TotalPrice` column (minus any applicable coupon discounts).

### 5. Deduplication
* **Row Checks:** Ran duplicate removal checks based on unique identifiers (`OrderID`) to ensure that no single transaction was logged or counted twice, protecting the integrity of final metrics.

### Cleaned Data Showcase
![Cleaned Data](Cleaned%20data.PNG)

### Messy Data Comparison
![Messy Data](Messy%20data.PNG)

