# Database Rename Summary

## Overview
Successfully renamed the database and tables as requested:
- **Database Name**: Changed from `StarEventsDB` to `JoStarEvent`
- **Order Table**: Renamed to `Booking`
- **OrderItem Table**: Renamed to `BookingTicket`

## Changes Made

### 1. Database Connection
- **Updated**: `Web.config` - Changed connection string to use `JoStarEvent` database

### 2. Model Classes
- **Updated**: `Models/Order.cs` - Added `[Table("Booking")]` attribute
- **Updated**: `Models/OrderItem.cs` - Added `[Table("BookingTicket")]` attribute

### 3. Database Scripts
- **Created**: `Scripts/JoStarEvent_DatabaseInit.sql` - New database initialization script with updated names

## Database Schema

### New Database: JoStarEvent
- **Users** - User management (Customers, Organizers, Admins)
- **Events** - Event information and details
- **Tickets** - Ticket types and availability
- **Booking** - Order/booking information (renamed from Orders)
- **BookingTicket** - Individual ticket bookings (renamed from OrderItems)

## Sample Data
The new database includes sample data with updated email domains:
- **Admin**: admin@starevents.lk / admin123
- **Organizer**: organizer@jostarevent.lk / org123
- **Customer**: customer@jostarevent.lk / cust123

## How to Use

### Option 1: Use Entity Framework Reset (Recommended)
1. Run the application
2. Navigate to: `https://localhost:44335/Database/Reset`
3. This will create the new `JoStarEvent` database with the updated schema

### Option 2: Use SQL Script
1. Run the SQL script: `Scripts/JoStarEvent_DatabaseInit.sql`
2. This will create the database and populate it with sample data

## Benefits
- **Cleaner Naming**: More intuitive table names (Booking vs Orders)
- **Better Organization**: Clear separation between booking and ticket information
- **Updated Branding**: Database name reflects the new branding (JoStarEvent)

## Files Modified
- `Web.config` - Updated connection string
- `Models/Order.cs` - Added Table attribute
- `Models/OrderItem.cs` - Added Table attribute
- `Scripts/JoStarEvent_DatabaseInit.sql` - New database script

## Files Created
- `Scripts/JoStarEvent_DatabaseInit.sql`
- `DATABASE_RENAME_SUMMARY.md`

The application is now ready to use with the new database name and table structure!
