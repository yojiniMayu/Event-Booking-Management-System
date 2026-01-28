# StarEvents Troubleshooting Guide

## Issue: "Cannot perform runtime binding on a null reference" Error

### Problem Description
The error occurs when accessing the Customer Dashboard, specifically when trying to access `ViewBag.Customer.FullName`.

### Root Causes
1. **Session Expired**: User session has expired or is invalid
2. **Database Connection Issues**: Database is not accessible or not initialized
3. **User Not Found**: Customer record doesn't exist in database
4. **Exception in Controller**: Error in the Dashboard method prevents ViewBag from being set

### Solutions Applied

#### 1. **Fixed View Null Reference Handling**
Updated `Views/Customer/Dashboard.cshtml` to handle null values gracefully:
```csharp
// Before (causing error):
@ViewBag.Customer.FullName

// After (null-safe):
@(ViewBag.Customer?.FullName ?? "User")
```

#### 2. **Enhanced Controller Error Handling**
Updated `Controllers/CustomerController.cs` to:
- Add better error handling and debugging
- Set default ViewBag values in catch blocks
- Add session validation
- Add database connection testing

#### 3. **Added Diagnostic Tools**
Created diagnostic methods to help identify issues:
- `HomeController.TestDiagnostics()` - Comprehensive system diagnostics
- `CustomerController.TestDatabase()` - Database connection test

## How to Troubleshoot

### Step 1: Test Database Connection
Navigate to: `https://localhost:44335/Home/TestDiagnostics`

This will show:
- Database connection status
- Session information
- Sample data availability

### Step 2: Test Customer Login
1. Go to the login page
2. Use sample credentials: `customer@starevents.lk` / `cust123`
3. Check if login is successful

### Step 3: Check Session
After login, verify session variables are set:
- UserRole should be "Customer"
- UserEmail should be "customer@starevents.lk"
- UserId should be set

### Step 4: Test Customer Dashboard
Navigate to: `https://localhost:44335/Customer/Dashboard`

If it still fails, check the Visual Studio Output window for debug messages.

## Common Solutions

### Solution 1: Database Not Initialized
If the diagnostic shows no users in database:
1. Navigate to the homepage first (this triggers database initialization)
2. Or manually run: `https://localhost:44335/Home/TestDatabase`

### Solution 2: Session Issues
If session variables are not set:
1. Clear browser cookies and cache
2. Restart the application
3. Try logging in again

### Solution 3: User Not Found
If customer user doesn't exist:
1. Check if database seeding ran properly
2. Manually create the customer user
3. Or register a new customer account

## Debug Information

### Debug Messages Added
The system now logs debug information to Visual Studio Output window:
- Customer email from session
- Whether customer was found in database
- Any database errors
- Order and event loading errors

### View Error Handling
All ViewBag references now use null-safe operators:
- `@(ViewBag.Customer?.FullName ?? "User")`
- `@(ViewBag.Orders?.Count ?? 0)`
- `@(ViewBag.UpcomingEvents?.Count ?? 0)`

## Testing Steps

### 1. Basic Functionality Test
```
1. Start the application
2. Navigate to homepage
3. Click "Login"
4. Use: customer@starevents.lk / cust123
5. Should redirect to Customer Dashboard
6. Dashboard should load without errors
```

### 2. Database Test
```
1. Navigate to: /Home/TestDiagnostics
2. Should show database connection success
3. Should show sample users found
4. Should show session information
```

### 3. Error Recovery Test
```
1. Clear browser session/cookies
2. Try to access /Customer/Dashboard directly
3. Should redirect to login page
4. Login and try again
5. Should work properly
```

## Prevention

### Code Changes Made
1. **Null-Safe View References**: All ViewBag access now uses null-safe operators
2. **Default Values in Catch Blocks**: Error cases set default ViewBag values
3. **Session Validation**: Check for null/empty session values
4. **Database Error Handling**: Wrap database calls in try-catch blocks
5. **Debug Logging**: Added comprehensive debug information

### Best Practices Implemented
1. Always check for null values in views
2. Set default values in error scenarios
3. Validate session data before use
4. Handle database exceptions gracefully
5. Provide meaningful error messages

## If Issues Persist

### Check These Files
1. `Web.config` - Connection string and configuration
2. `App_Data/` - Database files exist
3. `Global.asax.cs` - Application initialization
4. Visual Studio Output window - Debug messages

### Contact Information
If the issue persists after following this guide:
1. Check Visual Studio Output window for specific error messages
2. Run the diagnostic page to identify the exact issue
3. Verify database connection and sample data
4. Check session management and authentication flow

---

**Note**: The fixes applied should resolve the null reference error. The system now handles null values gracefully and provides better error reporting for troubleshooting.
