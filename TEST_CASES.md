# Manual Test Cases: Saucedemo.com

> Practice site: https://www.saucedemo.com. Some demo users on this site (such as `problem_user`) are built with intentional defects for testing practice. Testing was done in December 2026 using Chrome on Windows.

Total: 20 test cases. Pass: 15. Fail: 5.

| ID | Title | Steps | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| TC-001 | Login with a valid username and password | 1. Open saucedemo.com<br>2. Enter standard_user as the username<br>3. Enter secret_sauce as the password<br>4. Click the Login button | The products page opens | The products page opened | Pass |
| TC-002 | Login with a valid username and a wrong password | 1. Open saucedemo.com<br>2. Enter standard_user as the username<br>3. Enter wrong123 as the password<br>4. Click the Login button | Login is blocked and an error message says the username and password do not match any user | Epic sadface: Username and password do not match any user in this service | Pass |
| TC-003 | Login with an empty username and a valid password | 1. Open saucedemo.com<br>2. Leave the username field empty<br>3. Enter secret_sauce as the password<br>4. Click the Login button | Login is blocked and an error message says the username is required | Epic sadface: Username is required | Pass |
| TC-004 | Login with a valid username and an empty password | 1. Open saucedemo.com<br>2. Enter standard_user as the username<br>3. Leave the password field empty<br>4. Click the Login button | Login is blocked and an error message says the password is required | Epic sadface: Password is required | Pass |
| TC-005 | Login with a locked out user | 1. Open saucedemo.com<br>2. Enter locked_out_user as the username<br>3. Enter secret_sauce as the password<br>4. Click the Login button | Login is blocked and an error message says the user has been locked out | Epic sadface: Sorry, this user has been locked out. | Pass |
| TC-006 | Login with the username typed in capital letters | 1. Open saucedemo.com<br>2. Enter Standard_User as the username<br>3. Enter secret_sauce as the password<br>4. Click the Login button | Login is blocked and an error message says the username and password do not match any user, because usernames are case sensitive | Epic sadface: Username and password do not match any user in this service | Pass |
| TC-007 | Password characters are hidden while typing | 1. Open saucedemo.com<br>2. Click the password field<br>3. Type secret_sauce | The typed characters are hidden (shown as dots or stars) | The typed characters were hidden | Pass |
| TC-008 | Login with the Enter key | 1. Open saucedemo.com<br>2. Enter standard_user as the username<br>3. Enter secret_sauce as the password<br>4. Press the Enter key instead of clicking Login | Login works and the products page opens | Pressing Enter logged in successfully | Pass |
| TC-009 | Back button after logout | 1. Log in as standard_user<br>2. Log out from the menu<br>3. Click the browser Back button | The products page does not open and the user cannot see the logged in pages | The products page opened again after pressing Back | Fail |
| TC-010 | Close the error message with the X button | 1. Open saucedemo.com<br>2. Click Login with empty fields so that an error message appears<br>3. Click the X button next to the error message | The error message disappears | The error message disappeared | Pass |
| TC-011 | Add one product to the cart | 1. Open saucedemo.com and log in as standard_user<br>2. On the Products page, click Add to cart on one product<br>3. Look at the cart icon | The cart count shows 1 | The cart count became 1 | Pass |
| TC-012 | Add more than one product to the cart | 1. Log in as standard_user<br>2. Click Add to cart on two or more products one by one<br>3. Look at the cart icon after each click | The cart count goes up by one for every product added | The cart count increased with every product added | Pass |
| TC-013 | Remove a product from the cart page | 1. Log in as standard_user and add two or more products<br>2. Open the cart page<br>3. Click Remove on one product | The product disappears from the cart and the cart count goes down by one | The product was removed and the cart count went down | Pass |
| TC-014 | Cart keeps its products after visiting another page | 1. Log in as standard_user and add a product to the cart<br>2. Open another page of the site<br>3. Return and open the cart page | The product is still in the cart | The product stayed in the cart | Pass |
| TC-015 | Checkout with empty first name, last name and postal code | 1. Log in as standard_user and add a product<br>2. Open the cart page and click Checkout<br>3. Leave first name, last name and postal code empty<br>4. Click Continue | Checkout does not continue and an error message says the information is required | Error: First Name is required | Pass |
| TC-016 | Complete an order with valid details | 1. Log in as standard_user and add a product<br>2. Open the cart page and click Checkout<br>3. Enter a first name, last name and postal code<br>4. Click Continue, then Finish | The order is completed and a Thank you for your order message is shown | The Thank you for your order message was shown. A receipt also appeared and could be downloaded as a PDF | Pass |
| TC-017 | Checkout with an empty cart | 1. Log in as standard_user<br>2. Make sure the cart is empty (use Reset App State if needed)<br>3. Open the cart page and click Checkout<br>4. Enter a first name, last name and postal code, then click Continue<br>5. Click Finish | Checkout is blocked, or an error message says the cart is empty | Checkout opened and the order was completed and confirmed with the total showing 0 | Fail |
| TC-018 | Product pictures with problem_user | 1. Open saucedemo.com<br>2. Log in as problem_user<br>3. Look at the products on the All Items page | Every product shows its own correct picture | The correct product pictures are not shown. A picture of a dog with a ball appears instead | Fail |
| TC-019 | Remove a product from the Products page with problem_user | 1. Log in as problem_user<br>2. Click Add to cart on a product<br>3. Click Remove on the same product on the Products page | The product is removed from the cart and the button changes back to Add to cart | The product is not removed from the Products page. It can only be removed from the cart page | Fail |
| TC-020 | Enter the last name in
cat > BUG_REPORTS.md << 'EOF'
# Bug Reports: Saucedemo.com

> Practice site: https://www.saucedemo.com. Some demo users on this site (such as `problem_user`) are built with intentional defects for testing practice. Testing was done in December 2026 using Chrome on Windows.

Total: 7 bug reports.

| ID | Title | Severity |
|---|---|---|
| BUG-001 | After Reset App State, product buttons still show Remove although the cart is empty | Low |
| BUG-002 | The same product is shown again and again and the page never ends | Medium |
| BUG-003 | An order can be placed and confirmed with an empty cart, and the total shows 0 | Medium |
| BUG-004 | With problem_user, product pictures are replaced by a picture of a dog with a ball | Medium |
| BUG-005 | With problem_user, Remove does not work on the Products page | Medium |
| BUG-006 | With problem_user, the last name is not accepted and checkout cannot be completed | High |
| BUG-007 | The Products page opens again after Logout and the browser Back button | High |

## BUG-001: After Reset App State, product buttons still show Remove although the cart is empty

**Severity:** Low  
**Status:** New  
**Environment:** saucedemo.com, standard_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as standard_user
2. On the Products page, click Add to cart on two products (cart badge shows 2)
3. Open the menu at the top left
4. Click Reset App State
5. Without leaving the page, look at the cart icon and the product buttons

**Expected result:** The cart badge disappears and all product buttons change back to Add to cart

**Actual result:** The cart badge disappears, but the product buttons still show Remove. After opening another page and coming back, the buttons show Add to cart

---

## BUG-002: The same product is shown again and again and the page never ends

**Severity:** Medium  
**Status:** New  
**Environment:** saucedemo.com, standard_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as standard_user
2. Go to the Products page (All Items)
3. Scroll down the page
4. Keep scrolling and watch the product list

**Expected result:** Each product is shown once and the page ends after the last product

**Actual result:** The same product keeps appearing repeatedly and the page does not end, so the other products cannot be reached

---

## BUG-003: An order can be placed and confirmed with an empty cart, and the total shows 0

**Severity:** Medium  
**Status:** New  
**Environment:** saucedemo.com, standard_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as standard_user
2. Make sure the cart is empty (use Reset App State if needed)
3. Open the cart page and click Checkout
4. Enter a first name, last name and postal code, then click Continue
5. Click Finish

**Expected result:** Checkout is blocked, or an error message says the cart is empty

**Actual result:** Checkout opens, the order is completed and confirmed, and the total shows 0

---

## BUG-004: With problem_user, product pictures are replaced by a picture of a dog with a ball

**Severity:** Medium  
**Status:** New  
**Environment:** saucedemo.com, problem_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as problem_user
2. Look at the products on the All Items page

**Expected result:** Every product shows its own correct picture

**Actual result:** The correct product pictures are not shown. A picture of a dog with a ball appears instead

---

## BUG-005: With problem_user, Remove does not work on the Products page

**Severity:** Medium  
**Status:** New  
**Environment:** saucedemo.com, problem_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as problem_user
2. Click Add to cart on a product
3. Click Remove on the same product on the Products page
4. Open the cart page

**Expected result:** The product is removed, the button changes back to Add to cart and the cart count goes down

**Actual result:** The product is not removed from the Products page. It can only be removed from the cart page

---

## BUG-006: With problem_user, the last name is not accepted and checkout cannot be completed

**Severity:** High  
**Status:** New  
**Environment:** saucedemo.com, problem_user, Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as problem_user
2. Add a product to the cart
3. Open the cart page and click Checkout
4. Enter a first name, a last name and a postal code
5. Click Continue

**Expected result:** All three fields accept the typed text and checkout moves to the next step

**Actual result:** The last name is not accepted, so checkout cannot continue

---

## BUG-007: The Products page opens again after Logout and the browser Back button

**Severity:** High  
**Status:** New  
**Environment:** saucedemo.com, standard_user (same with the other users), Chrome 159.0.8154.113 on Windows, narrow window layout

**Steps to reproduce**

1. Open saucedemo.com and log in as standard_user (the same problem happens with the other users)
2. Open the menu and click Logout
3. Click the browser Back button

**Expected result:** The Products page does not open and the user stays on the login page

**Actual result:** The Products page opens again after pressing Back

---
