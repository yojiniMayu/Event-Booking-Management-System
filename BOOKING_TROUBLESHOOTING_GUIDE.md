# Book Now Button - Troubleshooting Guide

## Issue: Book Now Button Not Working

### Symptoms:
- Clicking "Book Now" button doesn't navigate to next screen
- No data is saved to database
- Button shows loading state but doesn't proceed

### Step-by-Step Diagnosis

#### Step 1: Check Your Login Status
**Problem**: You might not be logged in as a customer.

**Solution**:
1. Go to: `https://localhost:44335/Home/Login`
2. Login with:
   - Email: `customer@starevents.lk`
   - Password: `cust123`
3. Verify you see "Welcome, Jane Customer" in the top right

#### Step 2: Test Database Connection
**Problem**: Database might not be accessible or empty.

**Solution**:
1. Go to: `https://localhost:44335/Home/TestBookingDatabase`
2. Check if you see:
   - ✅ Database connected
   - ✅ Sample customer found
   - ✅ Events in database
   - ✅ Tickets in database

#### Step 3: Initialize Database (if needed)
**Problem**: Database might be empty.

**Solution**:
1. Go to: `https://localhost:44335/BookingTest/InitializeDatabase`
2. This will create sample data if needed

#### Step 4: Diagnose Booking Flow
**Problem**: Something in the booking process is failing.

**Solution**:
1. Go to: `https://localhost:44335/BookingDiagnostic/TestBookingFlow`
2. This will show exactly where the booking process fails

#### Step 5: Check Browser Console
**Problem**: JavaScript errors might be preventing the booking.

**Solution**:
1. Press F12 to open Developer Tools
2. Click on "Console" tab
3. Look for any red error messages
4. Try clicking "Book Now" and watch for console messages

#### Step 6: Test Actual Booking
**Problem**: The booking process might have issues.

**Solution**:
1. Go to: `https://localhost:44335/BookingDiagnostic/TestActualBooking`
2. This will create a test booking to verify the system works

### Quick Test Page
Go to: `https://localhost:44335/Home/BookingTest`

This page has all the diagnostic tools in one place.

## Common Issues and Solutions

### Issue 1: "Please log in as a customer"
**Cause**: Not logged in or wrong user role.

**Solution**:
1. Logout if logged in
2. Go to Login page
3. Use: `customer@starevents.lk` / `cust123`
4. Make sure you see "Welcome, Jane Customer"

### Issue 2: "Event not found"
**Cause**: Event doesn't exist in database.

**Solution**:
1. Initialize database: `/BookingTest/InitializeDatabase`
2. Check available events: `/Events`

### Issue 3: "Not enough tickets available"
**Cause**: Event is sold out.

**Solution**:
1. Try a different event
2. Check event details for available tickets

### Issue 4: JavaScript Errors
**Cause**: Browser compatibility or JavaScript issues.

**Solution**:
1. Check browser console (F12)
2. Try refreshing the page
3. Try a different browser
4. Clear browser cache

### Issue 5: Database Connection Failed
**Cause**: Database not accessible.

**Solution**:
1. Check if application is running
2. Restart the application
3. Check database connection string

## Testing the Complete Flow

### 1. Login as Customer
```
URL: https://localhost:44335/Home/Login
Email: customer@starevents.lk
Password: cust123
```

### 2. Browse Events
```
URL: https://localhost:44335/Events
```

### 3. Select Event
Click on any event with available tickets (green "Available" status)

### 4. Book Tickets
1. Select number of tickets
2. Click "Book Now"
3. Confirm in popup dialog
4. Should redirect to payment page

### 5. Complete Payment
1. Fill payment form
2. Submit payment
3. Should show success page with QR codes

## Expected Behavior

### When Book Now Works:
1. ✅ Button shows loading state ("Booking...")
2. ✅ Confirmation dialog appears
3. ✅ Redirects to payment page
4. ✅ Order is created in database
5. ✅ Ticket availability decreases
6. ✅ QR codes are generated

### When Book Now Fails:
1. ❌ Button doesn't respond
2. ❌ No confirmation dialog
3. ❌ Stays on same page
4. ❌ No database changes
5. ❌ Error messages in console

## Debug Information

### Check Session Variables:
- User Role: Should be "Customer"
- User Email: Should be "customer@starevents.lk"
- User ID: Should be a number

### Check Database Tables:
- Users: Should have customer record
- Events: Should have events with available tickets
- Tickets: Should have ticket records
- Orders: Should show new orders after booking

### Check Browser Console:
- Look for "Booking tickets - Quantity: X" message
- Look for "Redirecting to: ..." message
- Look for any error messages

## Still Having Issues?

If the Book Now button still doesn't work after following these steps:

1. **Check the diagnostic page**: `/Home/BookingTest`
2. **Run the booking flow test**: `/BookingDiagnostic/TestBookingFlow`
3. **Try the actual booking test**: `/BookingDiagnostic/TestActualBooking`
4. **Check browser console for errors**
5. **Verify you're logged in as a customer**

The diagnostic tools will show exactly where the problem is occurring in the booking process.
