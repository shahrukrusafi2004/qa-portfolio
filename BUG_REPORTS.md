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
