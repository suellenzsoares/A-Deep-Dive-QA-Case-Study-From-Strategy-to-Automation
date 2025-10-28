# A-Deep-Dive-QA-Case-Study-From-Strategy-to-Automation

## 1. Introduction and Strategy
This repository contains a comprehensive Quality Assurance (QA) case study for a practice e-commerce platform called 'Tool Shop'. The project demonstrates a complete testing lifecycle, from initial strategy and risk analysis to manual test execution, API validation, and end-to-end (E2E) automation.

### Chosen System
* **System:** Practice Software Testing - Tool Shop
* **URL:** `https://practicesoftwaretesting.com/`
* **Description:** This website simulates an e-commerce platform and is specifically designed for practicing software testing techniques.

### Chosen Critical Flow: User Login and Product Purchase
This end-to-end flow encompasses user authentication, product selection, adding the item to the cart, and proceeding towards checkout.

**Rationale:** This flow represents the core business value proposition: enabling registered users to purchase products. Failures within this critical path (login, add to cart, checkout) would directly result in lost revenue and customer dissatisfaction.

---

## 2. Main Test Scenarios (Positive and Negative)

The main flow was broken down into the following stages for scenario definition:
1.  Login
2.  Product Search
3.  Selection and Add to Cart
4.  Purchase (Checkout)

Below are the prioritized scenarios for each stage:

### Login
* **Positive:**
    * Validate successful login using correct, registered credentials (email/password).
* **Negative:**
    * Validate login attempt with valid email but incorrect password.
    * Validate login attempt with empty email and/or password fields.
    * Validate login attempt with invalid/unregistered email but correct password format.
    * (Depends on requirements) Validate account lockout mechanism after exceeding a defined number of failed login attempts.
* **Security:**
    * Validate system behavior when attempting script injection in the input fields. Expected: Input sanitized or rejected.

### Product Search
* **Positive:**
    * Search for an existing product using its exact name. Expected: Correct product(s) displayed prominently.
    * Search using relevant keywords or partial names. Expected: Relevant products are returned.
* **Negative:**
    * Search for a product name that does not exist. Expected: User-friendly "No results found" message displayed.
    * Search using only special characters or excessively long strings. Expected: Handle gracefully, potentially with a message.
* **Security:**
    * Validate system behavior when attempting script injection in the search input field. Expected: Input sanitized or rejected.

### Select Product and Add to Cart
* **Positive:**
    * Select a product from the search results or category listing. Expected: Product detail page loads correctly.
    * Add one unit of an available product to the shopping cart. Expected: Cart updates correctly (item count icon), success message shown.
    * Add multiple units of the same available product to the cart. Expected: Cart quantity updates correctly.
    * Add multiple different available products to the cart. Expected: Cart contains all distinct items.
* **Negative:**
    * Attempt to add a product marked as "Out of Stock". Expected: Action blocked or button disabled, clear message shown.
    * Attempt to add zero or a negative quantity to the cart (if input allows). Expected: Input rejected or quantity defaults to 1.
    * Attempt to add a quantity exceeding the available stock. Expected: Action blocked or limited to available stock, clear message shown.

### Purchase Product (Checkout)
* **Positive:**
    * Proceed from cart to checkout; complete all required steps (shipping address, billing info - using test data) with valid information. Expected: Order confirmation page/message displayed.
    * Modify cart contents (change quantity, remove item) during the checkout process and verify totals update correctly.
    * Use browser back/forward buttons during checkout stages. Expected: State managed correctly or user guided appropriately.
* **Negative:**
    * Attempt checkout with invalid data in required fields (e.g., incorrect zip code format, invalid email format). Expected: Field-level validation errors displayed.
    * Attempt checkout leaving mandatory fields empty. Expected: Validation errors displayed.
    * Simulate purchase using intentionally invalid payment details (e.g., test credit card numbers designed to fail). Expected: Payment declined, clear error message shown.
    * Simulate purchase declined due to insufficient funds (using specific test card numbers if available). Expected: Payment declined, relevant error message shown.
* **Security:**
    * Verify checkout pages are served over HTTPS.
    * Verify sensitive fields (like credit card number) are masked or handled securely.

---

## 3. Risk and Dependency Analysis

### Login
* **Risks:**
    * Security Vulnerabilities: Risk of SQL Injection, credential stuffing attacks if input validation is weak.
    * Incorrect Error Handling: Displaying overly specific error messages (e.g., "Password incorrect" vs. "Email incorrect") could aid attackers.
    * Account Lockout Issues: Lockout mechanism malfunctioning (locking too early, not locking, difficult recovery).
    * Session Management: Improper handling of user sessions after login (e.g., session not expiring).
* **Dependencies:**
    * Authentication Service/API: Depends on a separate authentication service or database.
    * Email Service (for Password Reset): Critical dependency for the "Forgot Password" flow.
    * CAPTCHA / Rate Limiting: Dependency on services to prevent brute-force attacks.

### Product Search
* **Risks:**
    * Inaccurate Search Results: Returning irrelevant products, failing to return existing products.
    * Performance Issues: Slow search response times.
    * Security Vulnerabilities: Risk of injection attacks through the search input field.
* **Dependencies:**
    * Search Index/Database: High dependency on the integrity and performance of the search engine.
    * Product Catalog API/Service: Search relies on up-to-date product information.

### Select Product and Add to Cart
* **Risks:**
    * Incorrect Product Details: Displaying wrong price, description, or images.
    * Cart Calculation Errors: Incorrect subtotal, quantity updates malfunctioning.
    * Inventory Discrepancies: Allowing users to add more items to the cart than are actually in stock.
    * Session Persistence: Cart contents not being saved correctly.
* **Dependencies:**
    * Product Information Service: Relies on accurate real-time data (price, availability).
    * Inventory Management System: Crucial dependency for checking stock levels.
    * User Session Management: The cart's state is tied to the user's session.

### Purchase Product (Checkout)
* **Risks:**
    * Payment Processing Failures: Errors during communication with the payment gateway.
    * Order Confirmation Issues: Order placed successfully but confirmation page/email fails.
    * Incorrect Totals: Miscalculation of taxes, shipping costs, or final total.
    * Data Security: Improper handling or storage of sensitive payment information.
    * Inventory Not Updated: Order completed, but inventory level not decremented.
* **Dependencies:**
    * External Payment Gateway (e.g., PayPal): High dependency. Instability or API changes directly impact checkout.
    * Shipping Calculation Service: Dependency on external services for calculating shipping costs.
    * Tax Calculation Service: Dependency for applying correct taxes.
    * Order Management System: Final order details need to be successfully transmitted.
    * Inventory Management System: Needs to be updated accurately.

---

## 4. Manual Test Execution

Five detailed test cases were designed and executed to cover functional (happy path), negative, security, and edge-case scenarios.

| ID | Description | Precondition | Steps | Expected Result | Status | Failure Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01_toolshop-test | Validate Product Purchase Flow | User has valid credentials | 1. Open URL<br> 2. Click Sign in<br> 3. Login (customer2@..., welcome01)<br> 4. Click Home<br> 5. Search for: Thor Hammer<br> 6. Click Search<br> 7. Click product<br> 8. Click Add to cart<br> 9. Click cart icon<br> 10. Validate Price & Total (\$11.0) & click Proceed to checkout<br> 11. Fill address (Test street 98, Vienna, etc.)<br> 12. Click Proceed to checkout<br> 13. Choose Credit Card Payment<br> 14. Fill fake data (0000-..., 10/2028, 123, Jack Howe)<br> 15. Click Confirm<br> 16. Click Confirm again | After 10: Total \$11.0<br> After 11: Msg "Hello Jane Doe..."<br> After 15: Msg "Payment was successful"<br> After 16: Msg "Thanks for your order! Your invoice number is..." | Passed | |
| 02_toolshop-test | Validate search for a product with a wrong name | User on homepage | 1. Open URL<br> 2. Click Home<br> 3. Search for wrong name: Tor Hammer<br> 4. Click Search | System should not return any product.<br> Msg: "Searched for: Tor hammer There are no products found." | Passed | |
| 03_toolshop-test | Validate script injection (XSS/SQL) in login fields | User on login page | 1. Open URL<br> 2. Click Sign in<br> 3. Fill email with SQL script: `"SELECT * FROM...""`<br> 4. Fill password with XSS script: `"<script>alert('XSS')</script>""`<br> 5. Click Login | After 3: Msg "Email format is invalid"<br> After 4: Msg "Invalid email or password"<br> Crucially: XSS script should NOT execute (no alert box) | Passed | |
| 04_toolshop-test | Validate filter functionality | User on homepage | 1. Open URL<br> 2. Click Home<br> 3. Check filter Power Tools > Grinder<br> 4. Remove Grinder filter<br> 5. Check filter By Brand > MightyCraft Hardware<br> 6. Check filter By category > Hand Tools<br> 7. Remove MightyCraft filter<br> 8. Remove Hand tools filter | After 3: Only 'Grinder' displayed<br> After 4: All products displayed<br> After 5: Only 'MightyCraft' displayed<br> After 6: Only 'Hand Tools' from 'MightyCraft'<br> After 7: All 'Hand Tools' displayed<br> After 8: All products displayed | Failed | Test failed at step 3: No products were displayed after checking the 'Grinder' filter, although Grinder products exist in the catalog. |
| 05_toolshop-test | Validate Cart Manipulation (multiple items/quantities) | User has valid credentials | 1. Open URL<br> 2. Click Sign in<br> 3. Login (customer@..., welcome01)<br> 4. Click Home<br> 5. Search for: Thor Hammer<br> 6. Click Search<br> 7. Click product<br> 8. Enter Qty 2 & Add to cart<br> 9. Click Home<br> 10. Click "Claw Hammer"<br> 11. Enter Qty 2 & Add to cart<br> 12-17. Add +1 Thor, +1 Claw<br> 18. Click cart icon<br> 19. Remove "Thor Hammer"<br> 20. Remove "Claw Hammer" | After 8: Cart has "Thor Hammer" Qty 2<br> After 11: Cart has "Thor" (2) & "Claw" (2)<br> After 14: "Thor" Qty 3<br> After 17: "Claw" Qty 3<br> After 18: Cart shows both (Qty 3)<br> After 19: Only "Claw" (3) remains<br> After 20: Cart is empty | Failed | Failure 1 (Step 8): System only allowed adding 1 unit of "Thor Hammer".<br> Failure 2 (Step 11): Attempting to add "Claw Hammer" resulted in error "The selected product is invalid".<br> Anomaly (Post-Step 11): The cart icon disappeared entirely from the menu after the error. |

---

## 5. API Validation (Postman)

Relevant API requests within the flow were identified and validated using Postman to verify backend logic independently of the UI.

### GET /products/search (Get product by name)
* **Purpose:** To validate the product search functionality via API.
* **Execution:** The request was parameterized using a variable for the search term "Thor hammer".
* **Validation:** Tests confirmed the 200 OK status code and asserted key fields in the JSON response (id, name, price, description).

> **(Postman Test Image Description - GET)**
> The image shows a `GET` request to `{{baseURL}}/products/search?q={{productName}}`. The test results at the bottom show "PASSED" for "Status code 200" and "PASSED" for "Validate list the product by name". The JSON response displays the "Thor Hammer" details.

**Test Script (Postman):**
```javascript
// Test script used to validate the GET response
pm.test("Status code 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Validate list the product by name", function(){
    if (pm.response.code == 200) {
        const jsonData = pm.response.json();
        // checking for at least one element
        pm.expect(jsonData.data).to.be.an('array').with.lengthOf.at.least(1);
        // Accessing the first object
        const product = jsonData.data[0];
        pm.expect(product.id).to.eql("01KBESKMAGNEZ8H90S44G42891");
        pm.expect(product.name).to.eql("Thor Hammer");
        pm.expect(product.description).to.eql("Donec malesuada tempus purus. Integer sit amet arcu magna. Sed vel laoreet ligula, non sollicitudin ex. Mauris euismod ac dolor venenatis lobortis. Aliquam iaculis at diam nec accumsan.\nUt sodales sed elit et imperdiet. Maecenas vitae molestie mauris. Integer quis placerat libero, in finibus diam.\nInterdum et malesuada fames ac ante ipsum primis in faucibus.");
        pm.expect(product.price).to.eql(11.00);
    } else {
        console.warn("Json not validated because the expected status code failed.");
    }
});
```
### POST /carts (Add product to cart)
* **Purpose:** To validate adding a product to the cart via API.
* **Execution:** The request included the `productId` in the JSON request body.
* **Observations:** It was noted during analysis that this specific endpoint on the practice site does not require an Authorization header (Bearer Token), likely using session management or anonymous carts.
* **Validation:** The Postman test focused on the most critical assertion: verifying the 201 Created status code, which confirms successful item addition on the server-side.

> **(Postman Test Image Description - POST)**
> The image shows a `POST` request to `{{baseURL}}/carts` with a JSON body `{"id": "{{productId}}"}`. The test results at the bottom show "PASSED" for "Status code is 201 OK", and the server response is "201 Created".

**Test Script (Postman):**
```javascript
// Test script used to validate the POST response
pm.test("Status code is 201 OK", function () {
    pm.response.to.have.status(201);
});
```
## 6. Scenario Automation (Playwright + Python)

Scenario 01 (Product Purchase Flow) was selected for automation.

* **Rationale:** This E2E scenario was selected because it covers a critical user journey involving multiple components (Login, Search, Details, Cart, Checkout). Automating it demonstrates the ability to handle various UI interactions, waits, assertions, and code structuring (Page Objects).
* **Tool:** Playwright with Python.

### Project Structure and Code Snippets

Below are the key files from the automation project:

**Test File (`purchase_products.py`)**
```python
#
import os
def test_purchase_products(playwright: Playwright) -> None:
    """
    Tests the complete product purchase flow in the TollShopApp application.
    """
    # Configure the browser
    browser = playwright.chromium.launch() # add headless=False for visualization
    # Create a new context
    context = browser.new_context()
    # Create a new page
    page = context.new_page()
    
    # Instantiate Page Object classes
    login_page = LoginPage(page)
    menu_page = MenuPage(page)
    side_menu_page = SideMenuPage(page)
    searched_products_page = SearchedProductsPage(page)
    product_page = ProductPage(page)
    cart_page = CartPage(page)
    address_page = AddressPage(page)
    payment_page = PaymentPage(page)
    
    # Define the product
    product = "Thor Hammer"
    
    # Navigate to the base URL
    page.goto(BASE_URL)
    
    # Login flow
    menu_page.click_sign_in()
    login_page.login_flow(USER_EMAIL, USER_PASSWORD)
    
    # ... (rest of the test flow)
```

**Page Object (`payment_page.py`)**
```python
#
class PaymentPage:
    def __init__(self, page):
        self.page = page

    def select_payment_method(self, method):
        self.page.locator("[data-test=\"payment-method\"]").select_option(method)

    def fill_credit_card_number(self, number):
        self.page.locator("[data-test=\"credit_card_number\"]").fill(number)

    def fill_expiration_date(self, date):
        self.page.locator("[data-test=\"expiration_date\"]").fill(date)

    def fill_cvv(self, cvv):
        self.page.locator("[data-test=\"cvv\"]").fill(cvv)

    def fill_card_holder_name(self, name):
        self.page.locator("[data-test=\"card_holder_name\"]").fill(name)

    def click_finish_button(self):
        self.page.locator("[data-test=\"finish\"]").click()

    def fill_complete_payment_data(self, method, number, date, cvv, name):
        self.select_payment_method(method)
        self.fill_credit_card_number(number)
        self.fill_expiration_date(date)
        self.fill_cvv(cvv)
        self.fill_card_holder_name(name)
        self.click_finish_button()

    def get_payment_success_message(self):
        # ...
```
**Environment Variables File (`.env`)**
```env
#
BASE_URL=https://practicesoftwaretesting.com/
USER_EMAIL=customer2@practicesoftwaretesting.com
USER_PASSWORD=welcome01
CARD_NUMBER=0000-0000-0000-0000
CARD_EXPIRY=10/2028
CARD_CVV=123
CARD_NAME=Jack Howe
```

**Continuous Integration File (ci.yml)**
```yaml
#

name: Playwright Python Tests

on:
  push:
    branches: [ dev, main ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    env:
      BASE_URL: https://practicesoftwaretesting.com/
      USER_EMAIL: customer@practicesoftwaretesting.com
      USER_PASSWORD: welcome01
      CARD_NUMBER: 0000-0000-0000-0000
      CARD_EXPIRY: 10/2028
      CARD_CVV: 123
      CARD_NAME: Jack Howe

    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'

    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
    
    # ... (Dependency installation and test execution steps)

```

## 7. Final Test Report and Recommendation

### Summary of Tests Executed
Five key E2E scenarios were manually executed to simulate real user interactions, covering usability, security, negative scenarios, edge cases, and the happy path. Additionally, API-level validation was performed for backend actions (Search, Add to Cart) using Postman, and E2E automation of the main purchase flow was implemented using Playwright.

The manual tests focused on:
* The primary "happy path" purchase.
* Negative testing of the search functionality.
* Basic security testing against script injection.
* Functional testing of filtering capabilities.
* Edge-case testing for cart manipulation.

While the simplest purchase flow and security checks passed, critical issues were identified during cart manipulation and product filtering tests.

### Key Risks Found (Critical Bugs)

* **BUG-01 (Cart - Quantity Limitation):** The system incorrectly prevents users from adding more than one unit of certain items (e.g., "Thor Hammer").
    * **Risk:** Prevents users from purchasing desired quantities, leading to lost sales.
* **BUG-02 (Cart - Add Item Error):** The system erroneously blocks the addition of some valid products (e.g., "Claw Hammer"), displaying an "invalid product" message.
    * **Risk:** Directly blocks purchases, creating a poor user experience.
* **BUG-03 (UI Failure - Cart Disappears):** After encountering the "invalid product" error (BUG-02), the shopping cart icon completely disappears from the site header, blocking further interaction.
    * **Risk:** Critical usability failure that breaks the core shopping flow.
* **BUG-04 (Filtering Failure):** Applying specific valid filters (e.g., "Grinder" subcategory) results in an empty product list, incorrectly hiding available products.
    * **Risk:**Hinders product discovery.

### Recommendation: **No-Go** for Production

**Justification:**
The "No-Go" recommendation is based on the severity and direct business impact of the identified bugs (BUG-01 to BUG-04). These issues critically affect core e-commerce functionalities:
1.  Users are prevented from adding desired products or quantities.
2.  A critical UI element (the cart icon) disappears after an error.
3.  Product discovery via filtering is unreliable.

While the absolute simplest purchase path (one item) may function, common and expected user behaviors (buying multiple items, using filters) are severely impaired or blocked. Releasing the software in this state would result in a poor customer experience and direct loss of revenue.
