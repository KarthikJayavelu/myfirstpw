# SauceDemo login plan

## Application Overview

Explore the SauceDemo login page and define a Playwright test plan covering successful login, locked user error, empty username, empty password, and invalid credentials scenarios.

## Test Scenarios

### 1. saucedemo-login

**Seed:** `tests/seed.spec.ts`

#### 1.1. successful login with standard user

**File:** `tests/saucedemo-login/successful-login.spec.ts`

**Steps:**
  1. Open https://www.saucedemo.com.
    - expect: The login page is displayed with username, password, and login fields.
  2. Enter standard_user in the username field and secret_sauce in the password field.
    - expect: The entered values are visible in their respective fields.
  3. Click the Login button.
    - expect: The user is redirected to the inventory page.
    - expect: The page title remains Swag Labs.

#### 1.2. locked out user shows error

**File:** `tests/saucedemo-login/locked-out-user.spec.ts`

**Steps:**
  1. Open https://www.saucedemo.com.
    - expect: The login page is displayed.
  2. Enter locked_out_user in the username field and secret_sauce in the password field.
    - expect: The entered values are visible in their respective fields.
  3. Click the Login button.
    - expect: An error message is shown: Epic sadface: Sorry, this user has been locked out.
  4. Confirm the user remains on the login page.
    - expect: The login form remains available for another attempt.

#### 1.3. empty username submission

**File:** `tests/saucedemo-login/empty-username.spec.ts`

**Steps:**
  1. Open https://www.saucedemo.com.
    - expect: The login page is displayed.
  2. Leave the username field empty, enter secret_sauce in the password field, and click Login.
    - expect: An error message is shown: Epic sadface: Username is required.

#### 1.4. empty password submission

**File:** `tests/saucedemo-login/empty-password.spec.ts`

**Steps:**
  1. Open https://www.saucedemo.com.
    - expect: The login page is displayed.
  2. Enter standard_user in the username field, leave the password empty, and click Login.
    - expect: An error message is shown: Epic sadface: Password is required.

#### 1.5. invalid credentials show error

**File:** `tests/saucedemo-login/invalid-credentials.spec.ts`

**Steps:**
  1. Open https://www.saucedemo.com.
    - expect: The login page is displayed.
  2. Enter standard_user in the username field and a wrong password such as wrong_password in the password field.
    - expect: The entered values are visible in their respective fields.
  3. Click the Login button.
    - expect: An error message is shown: Epic sadface: Username and password do not match any user in this service.
