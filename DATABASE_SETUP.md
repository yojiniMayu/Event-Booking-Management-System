# Database Setup Instructions

## Overview
The StarEvents application has been successfully connected to a SQL Server LocalDB database with Entity Framework. All login and registration functionality now uses the database instead of hardcoded values.

## Database Configuration

### Connection String
The application uses SQL Server LocalDB with the following connection string:
```
Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True
```

### Database Location
The database file will be created in the `App_Data` folder of your application.

## Initial Setup

### Step 1: Initialize the Database
1. Run the application
2. Navigate to: `http://localhost:port/Database/Initialize`
3. This will create the database and seed it with sample data

### Step 2: Test Login
Use these sample accounts to test the system:

**Admin Account:**
- Email: admin@starevents.lk
- Password: admin123
- Access: Admin Dashboard

**Organizer Account:**
- Email: organizer@starevents.lk
- Password: org123
- Access: Organizer Dashboard

**Customer Account:**
- Email: customer@starevents.lk
- Password: cust123
- Access: Customer Dashboard

## Features Implemented

### 1. User Registration
- **General Registration**: `/Home/Register` - Creates Customer accounts
- **Customer Registration**: `/Home/CustomerRegister` - Dedicated customer signup
- **Organizer Registration**: `/Home/OrganizerRegister` - Dedicated organizer signup

### 2. User Authentication
- **Login**: `/Home/Login` - Authenticates users against database
- **Role-based Redirects**: Users are redirected to appropriate dashboards based on their role
- **Session Management**: User information stored in session variables

### 3. Database Features
- **Entity Framework**: Full ORM implementation
- **Data Validation**: Model validation attributes
- **Relationships**: Proper foreign key relationships between entities
- **Sample Data**: Pre-populated with test users and events

## Database Schema

### Users Table
- UserId (Primary Key)
- FirstName, LastName
- Email (Unique)
- Password
- PhoneNumber
- Role (Customer, Organizer, Admin)
- Address
- DisplayName (for Organizers)
- OrganizationName (for Organizers)
- LoyaltyPoints (for Customers)
- IsActive
- CreatedDate, LastLogin

### Events Table
- EventId (Primary Key)
- Title, Description
- Category, Status
- EventDate, EventTime
- Venue, Address, City
- TotalCapacity, AvailableTickets
- BasePrice, ImageUrl
- OrganizerId (Foreign Key to Users)

### Additional Tables
- Tickets
- Orders
- OrderItems

## Security Notes

⚠️ **Important**: The current implementation stores passwords in plain text for demonstration purposes. In a production environment, you should:

1. Hash passwords using BCrypt or similar
2. Implement proper password policies
3. Add password reset functionality
4. Use HTTPS for all authentication

## Troubleshooting

### Database Not Created
- Ensure SQL Server LocalDB is installed
- Check that the App_Data folder exists and is writable
- Run the Initialize action: `/Database/Initialize`

### Login Issues
- Verify the database has been initialized
- Check that sample users exist in the database
- Ensure the connection string is correct

### Reset Database
If you need to reset the database:
1. Navigate to: `/Database/Reset`
2. This will drop and recreate the database with fresh sample data

## Next Steps

1. **Initialize the database** using `/Database/Initialize`
2. **Test registration** by creating new user accounts
3. **Test login** with the sample accounts
4. **Verify role-based access** to different dashboards

The application is now fully functional with database connectivity!
