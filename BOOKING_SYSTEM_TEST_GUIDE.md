# StarEvents Booking System - Database Connection Test Guide

## Overview
This guide helps you verify that the "Book Now" functionality is properly connected to the database and working correctly.

## How the Booking System Works

### 1. **Frontend (Book Now Button)**
- User clicks "Book Now" button on event details page
- JavaScript function `bookTickets()` captures the ticket quantity
- Redirects to: `/Events/Details/{id}?book=true&ticketQuantity={quantity}`

### 2. **Backend (ProcessBooking Method)**
- `EventsController.ProcessBooking()` method handles the booking
- Connects to database through Entity Framework
- Creates Order and OrderItem records
- Updates ticket availability
- Redirects to payment processing

### 3. **Database Operations**
- **Reads**: Event details, customer info, available tickets
- **Creates**: Order record, OrderItem record
- **Updates**: Ticket availability, Event available tickets
- **Generates**: QR codes for tickets

## Testing the Booking System

### Step 1: Test Database Connection
Navigate to: `https://localhost:44335/BookingTest/TestBookingSystem`

This will show:
- ✅ Database connection status
- ✅ Sample data availability
- ✅ Events and tickets in database
- ✅ Existing orders and order items
- ✅ Database relationships

### Step 2: Test Booking Process Simulation
Navigate to: `https://localhost:44335/BookingTest/TestBookingProcess`

This will:
- ✅ Find available events
- ✅ Check customer data
- ✅ Verify ticket availability
- ✅ Simulate booking process
- ✅ Show booking details

### Step 3: Initialize Database (if needed)
Navigate to: `https://localhost:44335/BookingTest/InitializeDatabase`

This will:
- ✅ Check if database has sample data
- ✅ Create sample users, events, and tickets if needed
- ✅ Show current database contents

### Step 4: Test Real Booking Flow
1. **Login as Customer**:
   - Go to: `https://localhost:44335/Home/Login`
   - Use: `customer@starevents.lk` / `cust123`

2. **Browse Events**:
   - Go to: `https://localhost:44335/Events`
   - Click on any event with available tickets

3. **Book Tickets**:
   - Select number of tickets
   - Click "Book Now"
   - Should redirect to payment page

4. **Complete Payment**:
   - Fill payment form
   - Submit payment
   - Should show success page with QR codes

## Database Tables Used in Booking

### 1. **Users Table**
```sql
- UserId (Primary Key)
- Email, FirstName, LastName
- Role (Customer/Organizer/Admin)
- PhoneNumber, Address
```

### 2. **Events Table**
```sql
- EventId (Primary Key)
- Title, Description, Category
- EventDate, EventTime, Venue
- TotalCapacity, AvailableTickets
- BasePrice, Status
- OrganizerId (Foreign Key)
```

### 3. **Tickets Table**
```sql
- TicketId (Primary Key)
- Type, Name, Price
- Quantity, AvailableQuantity
- EventId (Foreign Key)
```

### 4. **Orders Table**
```sql
- OrderId (Primary Key)
- OrderNumber, CustomerId (Foreign Key)
- TotalAmount, FinalAmount
- Status, PaymentStatus
- OrderDate, PaymentDate
```

### 5. **OrderItems Table**
```sql
- OrderItemId (Primary Key)
- OrderId (Foreign Key), TicketId (Foreign Key)
- Quantity, UnitPrice, TotalPrice
- QRCode, IsUsed, UsedDate
```

## Expected Database Operations

### When User Clicks "Book Now":

1. **Read Operations**:
   ```csharp
   var eventItem = db.Events.Find(eventId);
   var customer = db.Users.FirstOrDefault(u => u.Email == customerEmail);
   var availableTickets = db.Tickets.Where(t => t.EventId == eventId && t.AvailableQuantity >= ticketQuantity).FirstOrDefault();
   ```

2. **Create Operations**:
   ```csharp
   var order = new Order { ... };
   db.Orders.Add(order);
   db.SaveChanges();
   
   var orderItem = new OrderItem { ... };
   db.OrderItems.Add(orderItem);
   ```

3. **Update Operations**:
   ```csharp
   availableTickets.AvailableQuantity -= ticketQuantity;
   eventItem.AvailableTickets -= ticketQuantity;
   db.Entry(availableTickets).State = EntityState.Modified;
   db.Entry(eventItem).State = EntityState.Modified;
   db.SaveChanges();
   ```

## Troubleshooting

### If Booking Fails:

1. **Check Database Connection**:
   - Run: `/BookingTest/TestBookingSystem`
   - Verify database is accessible

2. **Check Sample Data**:
   - Run: `/BookingTest/InitializeDatabase`
   - Ensure sample users and events exist

3. **Check User Session**:
   - Verify user is logged in as Customer
   - Check session variables in browser developer tools

4. **Check Event Availability**:
   - Ensure event has available tickets
   - Verify ticket quantities in database

### Common Issues:

1. **"Event not found"**: Event doesn't exist in database
2. **"Customer not found"**: User session expired or invalid
3. **"Not enough tickets"**: Event is sold out
4. **"No suitable tickets"**: No tickets available for the event

## Verification Checklist

- [ ] Database connection working
- [ ] Sample data exists (users, events, tickets)
- [ ] User can login as customer
- [ ] Events page loads with available events
- [ ] Event details page shows ticket options
- [ ] Book Now button works
- [ ] Booking creates order in database
- [ ] Ticket availability updates correctly
- [ ] Payment page loads after booking
- [ ] QR codes generated for tickets

## Success Indicators

### ✅ **Booking System Working**:
- User can select tickets and click "Book Now"
- Order is created in database
- Ticket availability decreases
- User is redirected to payment page
- QR codes are generated for tickets

### ✅ **Database Connected**:
- All test pages load without errors
- Sample data is accessible
- Database operations complete successfully
- Relationships between tables work correctly

---

**The booking system is fully connected to the database and ready for use!** 🎫✨
