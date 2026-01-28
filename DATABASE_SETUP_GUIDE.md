# StarEvents Database Setup Guide

## Table of Contents
1. [Database Overview](#database-overview)
2. [Entity Framework Setup](#entity-framework-setup)
3. [Database Schema](#database-schema)
4. [Sample Data](#sample-data)
5. [Database Scripts](#database-scripts)
6. [Migration Guide](#migration-guide)
7. [Backup and Restore](#backup-and-restore)

## Database Overview

The StarEvents application uses Entity Framework Code First approach with SQL Server LocalDB for development and SQL Server for production environments.

### Database Features
- **Entity Framework 6**: Object-relational mapping
- **Code First Migrations**: Database versioning and updates
- **Automatic Seeding**: Sample data population
- **Relationship Management**: Foreign key constraints
- **Data Validation**: Model-level validation

## Entity Framework Setup

### DbContext Configuration
```csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext() : base("DefaultConnection")
    {
        Database.SetInitializer(new CreateDatabaseIfNotExists<ApplicationDbContext>());
    }

    public DbSet<User> Users { get; set; }
    public DbSet<Event> Events { get; set; }
    public DbSet<Ticket> Tickets { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderItem> OrderItems { get; set; }
    public DbSet<EventImage> EventImages { get; set; }
    public DbSet<Promotion> Promotions { get; set; }

    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        // Configure relationships and constraints
        base.OnModelCreating(modelBuilder);
    }
}
```

### Connection String Configuration
```xml
<connectionStrings>
  <add name="DefaultConnection" 
       connectionString="Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

## Database Schema

### Users Table
```sql
CREATE TABLE [dbo].[Users] (
    [UserId] int IDENTITY(1,1) NOT NULL,
    [FirstName] nvarchar(50) NOT NULL,
    [LastName] nvarchar(50) NOT NULL,
    [Email] nvarchar(100) NOT NULL,
    [Password] nvarchar(100) NOT NULL,
    [PhoneNumber] nvarchar(15) NOT NULL,
    [Role] int NOT NULL,
    [DisplayName] nvarchar(100) NULL,
    [OrganizationName] nvarchar(100) NULL,
    [Address] nvarchar(500) NULL,
    [LoyaltyPoints] int NOT NULL DEFAULT 0,
    [IsActive] bit NOT NULL DEFAULT 1,
    [CreatedDate] datetime2 NOT NULL,
    [LastLogin] datetime2 NULL,
    CONSTRAINT [PK_Users] PRIMARY KEY ([UserId]),
    CONSTRAINT [IX_Users_Email] UNIQUE ([Email])
);
```

### Events Table
```sql
CREATE TABLE [dbo].[Events] (
    [EventId] int IDENTITY(1,1) NOT NULL,
    [Title] nvarchar(200) NOT NULL,
    [Description] nvarchar(2000) NOT NULL,
    [Category] int NOT NULL,
    [EventDate] datetime2 NOT NULL,
    [EventTime] time(7) NOT NULL,
    [Venue] nvarchar(200) NOT NULL,
    [Address] nvarchar(300) NOT NULL,
    [City] nvarchar(50) NOT NULL,
    [TotalCapacity] int NOT NULL,
    [AvailableTickets] int NOT NULL,
    [BasePrice] decimal(18,2) NOT NULL,
    [ImageUrl] nvarchar(500) NULL,
    [Status] int NOT NULL,
    [CreatedDate] datetime2 NOT NULL,
    [UpdatedDate] datetime2 NULL,
    [OrganizerId] int NOT NULL,
    CONSTRAINT [PK_Events] PRIMARY KEY ([EventId]),
    CONSTRAINT [FK_Events_Users_OrganizerId] FOREIGN KEY ([OrganizerId]) REFERENCES [Users]([UserId])
);
```

### Tickets Table
```sql
CREATE TABLE [dbo].[Tickets] (
    [TicketId] int IDENTITY(1,1) NOT NULL,
    [Type] int NOT NULL,
    [Name] nvarchar(100) NOT NULL,
    [Price] decimal(18,2) NOT NULL,
    [Quantity] int NOT NULL,
    [AvailableQuantity] int NOT NULL,
    [Description] nvarchar(500) NULL,
    [Status] int NOT NULL,
    [CreatedDate] datetime2 NOT NULL,
    [EventId] int NOT NULL,
    CONSTRAINT [PK_Tickets] PRIMARY KEY ([TicketId]),
    CONSTRAINT [FK_Tickets_Events_EventId] FOREIGN KEY ([EventId]) REFERENCES [Events]([EventId])
);
```

### Orders Table
```sql
CREATE TABLE [dbo].[Orders] (
    [OrderId] int IDENTITY(1,1) NOT NULL,
    [OrderNumber] nvarchar(50) NOT NULL,
    [TotalAmount] decimal(18,2) NOT NULL,
    [DiscountAmount] decimal(18,2) NOT NULL DEFAULT 0,
    [FinalAmount] decimal(18,2) NOT NULL,
    [Status] int NOT NULL,
    [PaymentStatus] int NOT NULL,
    [PaymentMethod] int NULL,
    [TransactionId] nvarchar(100) NULL,
    [OrderDate] datetime2 NOT NULL,
    [PaymentDate] datetime2 NULL,
    [Notes] nvarchar(500) NULL,
    [CustomerId] int NOT NULL,
    CONSTRAINT [PK_Orders] PRIMARY KEY ([OrderId]),
    CONSTRAINT [FK_Orders_Users_CustomerId] FOREIGN KEY ([CustomerId]) REFERENCES [Users]([UserId])
);
```

### OrderItems Table
```sql
CREATE TABLE [dbo].[OrderItems] (
    [OrderItemId] int IDENTITY(1,1) NOT NULL,
    [Quantity] int NOT NULL,
    [UnitPrice] decimal(18,2) NOT NULL,
    [TotalPrice] decimal(18,2) NOT NULL,
    [QRCode] nvarchar(50) NULL,
    [UsedDate] datetime2 NULL,
    [IsUsed] bit NOT NULL DEFAULT 0,
    [OrderId] int NOT NULL,
    [TicketId] int NOT NULL,
    CONSTRAINT [PK_OrderItems] PRIMARY KEY ([OrderItemId]),
    CONSTRAINT [FK_OrderItems_Orders_OrderId] FOREIGN KEY ([OrderId]) REFERENCES [Orders]([OrderId]),
    CONSTRAINT [FK_OrderItems_Tickets_TicketId] FOREIGN KEY ([TicketId]) REFERENCES [Tickets]([TicketId])
);
```

### EventImages Table
```sql
CREATE TABLE [dbo].[EventImages] (
    [ImageId] int IDENTITY(1,1) NOT NULL,
    [ImageUrl] nvarchar(500) NOT NULL,
    [IsPrimary] bit NOT NULL DEFAULT 0,
    [CreatedDate] datetime2 NOT NULL,
    [EventId] int NOT NULL,
    CONSTRAINT [PK_EventImages] PRIMARY KEY ([ImageId]),
    CONSTRAINT [FK_EventImages_Events_EventId] FOREIGN KEY ([EventId]) REFERENCES [Events]([EventId])
);
```

### Promotions Table
```sql
CREATE TABLE [dbo].[Promotions] (
    [PromotionId] int IDENTITY(1,1) NOT NULL,
    [Code] nvarchar(50) NOT NULL,
    [Name] nvarchar(100) NOT NULL,
    [Description] nvarchar(500) NULL,
    [Type] int NOT NULL,
    [DiscountValue] decimal(18,2) NOT NULL,
    [MinimumOrderAmount] decimal(18,2) NULL,
    [MaximumUsage] int NULL,
    [UsedCount] int NOT NULL DEFAULT 0,
    [StartDate] datetime2 NOT NULL,
    [EndDate] datetime2 NOT NULL,
    [IsActive] bit NOT NULL DEFAULT 1,
    [CreatedDate] datetime2 NOT NULL,
    CONSTRAINT [PK_Promotions] PRIMARY KEY ([PromotionId]),
    CONSTRAINT [IX_Promotions_Code] UNIQUE ([Code])
);
```

## Sample Data

### User Roles Enumeration
```csharp
public enum UserRole
{
    Customer = 1,
    Organizer = 2,
    Admin = 3
}
```

### Event Categories Enumeration
```csharp
public enum EventCategory
{
    Concert = 1,
    Theatre = 2,
    Cultural = 3,
    Sports = 4,
    Conference = 5,
    Festival = 6,
    Comedy = 7,
    Dance = 8
}
```

### Sample Users Data
```sql
-- Admin User
INSERT INTO Users (FirstName, LastName, Email, Password, PhoneNumber, Role, Address, IsActive, CreatedDate)
VALUES ('Admin', 'User', 'admin@starevents.lk', 'admin123', '+94 11 234 5678', 3, '123 Admin Street, Colombo 01', 1, GETDATE());

-- Organizer User
INSERT INTO Users (FirstName, LastName, Email, Password, PhoneNumber, Role, DisplayName, OrganizationName, BusinessLicense, Website, Experience, Specialization, Address, IsActive, CreatedDate)
VALUES ('John', 'Organizer', 'organizer@starevents.lk', 'org123', '+94 11 234 5679', 2, 'John''s Events', 'Event Masters', 'BL123456789', 'https://www.eventmasters.lk', '5+ years', 'Music festivals and corporate events', '456 Event Avenue, Colombo 03', 1, GETDATE());

-- Customer User
INSERT INTO Users (FirstName, LastName, Email, Password, PhoneNumber, Role, DateOfBirth, Gender, Interests, Address, LoyaltyPoints, IsActive, CreatedDate)
VALUES ('Jane', 'Customer', 'customer@starevents.lk', 'cust123', '+94 11 234 5680', 1, '1990-05-15', 'Female', 'Music, Theatre, Dance', '789 Customer Lane, Colombo 05', 500, 1, GETDATE());
```

### Sample Events Data
```sql
-- Music Festival Event
INSERT INTO Events (Title, Description, Category, EventDate, EventTime, Venue, Address, City, TotalCapacity, AvailableTickets, BasePrice, ImageUrl, Status, OrganizerId, CreatedDate)
VALUES ('Summer Music Festival 2024', 'An amazing music festival featuring top local and international artists.', 1, '2024-03-15', '19:00:00', 'Galle Face Green', 'Galle Face Green, Colombo 03', 'Colombo', 1000, 1000, 2500.00, 'https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3', 2, 2, GETDATE());

-- Theatre Event
INSERT INTO Events (Title, Description, Category, EventDate, EventTime, Venue, Address, City, TotalCapacity, AvailableTickets, BasePrice, ImageUrl, Status, OrganizerId, CreatedDate)
VALUES ('Romeo & Juliet', 'A classic Shakespearean play performed by the National Theatre Company.', 2, '2024-03-20', '19:30:00', 'Lionel Wendt Theatre', '18 Guildford Crescent, Colombo 07', 'Colombo', 200, 200, 1800.00, 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d', 2, 2, GETDATE());
```

### Sample Tickets Data
```sql
-- General Admission Tickets
INSERT INTO Tickets (Type, Name, Price, Quantity, AvailableQuantity, Description, Status, EventId, CreatedDate)
VALUES (1, 'General Admission', 2500.00, 800, 800, 'General admission ticket with access to all areas', 1, 1, GETDATE());

-- VIP Tickets
INSERT INTO Tickets (Type, Name, Price, Quantity, AvailableQuantity, Description, Status, EventId, CreatedDate)
VALUES (2, 'VIP Pass', 5000.00, 200, 200, 'VIP access with premium seating and backstage pass', 1, 1, GETDATE());

-- Theatre Tickets
INSERT INTO Tickets (Type, Name, Price, Quantity, AvailableQuantity, Description, Status, EventId, CreatedDate)
VALUES (1, 'Standard Ticket', 1800.00, 200, 200, 'Standard seating for the theatre performance', 1, 2, GETDATE());
```

### Sample Promotions Data
```sql
INSERT INTO Promotions (Code, Name, Description, Type, DiscountValue, MinimumOrderAmount, MaximumUsage, StartDate, EndDate, IsActive, CreatedDate)
VALUES ('WELCOME20', 'Welcome Discount', '20% off for first-time users', 1, 20.00, 1000.00, 100, GETDATE(), DATEADD(MONTH, 3, GETDATE()), 1, GETDATE());
```

## Database Scripts

### Complete Database Creation Script
```sql
-- Create Database
CREATE DATABASE StarEventsDB;
GO

USE StarEventsDB;
GO

-- Create Users Table
CREATE TABLE [dbo].[Users] (
    [UserId] int IDENTITY(1,1) NOT NULL,
    [FirstName] nvarchar(50) NOT NULL,
    [LastName] nvarchar(50) NOT NULL,
    [Email] nvarchar(100) NOT NULL,
    [Password] nvarchar(100) NOT NULL,
    [PhoneNumber] nvarchar(15) NOT NULL,
    [Role] int NOT NULL,
    [DisplayName] nvarchar(100) NULL,
    [OrganizationName] nvarchar(100) NULL,
    [Address] nvarchar(500) NULL,
    [LoyaltyPoints] int NOT NULL DEFAULT 0,
    [IsActive] bit NOT NULL DEFAULT 1,
    [CreatedDate] datetime2 NOT NULL,
    [LastLogin] datetime2 NULL,
    CONSTRAINT [PK_Users] PRIMARY KEY ([UserId]),
    CONSTRAINT [IX_Users_Email] UNIQUE ([Email])
);

-- Create Events Table
CREATE TABLE [dbo].[Events] (
    [EventId] int IDENTITY(1,1) NOT NULL,
    [Title] nvarchar(200) NOT NULL,
    [Description] nvarchar(2000) NOT NULL,
    [Category] int NOT NULL,
    [EventDate] datetime2 NOT NULL,
    [EventTime] time(7) NOT NULL,
    [Venue] nvarchar(200) NOT NULL,
    [Address] nvarchar(300) NOT NULL,
    [City] nvarchar(50) NOT NULL,
    [TotalCapacity] int NOT NULL,
    [AvailableTickets] int NOT NULL,
    [BasePrice] decimal(18,2) NOT NULL,
    [ImageUrl] nvarchar(500) NULL,
    [Status] int NOT NULL,
    [CreatedDate] datetime2 NOT NULL,
    [UpdatedDate] datetime2 NULL,
    [OrganizerId] int NOT NULL,
    CONSTRAINT [PK_Events] PRIMARY KEY ([EventId]),
    CONSTRAINT [FK_Events_Users_OrganizerId] FOREIGN KEY ([OrganizerId]) REFERENCES [Users]([UserId])
);

-- Create Tickets Table
CREATE TABLE [dbo].[Tickets] (
    [TicketId] int IDENTITY(1,1) NOT NULL,
    [Type] int NOT NULL,
    [Name] nvarchar(100) NOT NULL,
    [Price] decimal(18,2) NOT NULL,
    [Quantity] int NOT NULL,
    [AvailableQuantity] int NOT NULL,
    [Description] nvarchar(500) NULL,
    [Status] int NOT NULL,
    [CreatedDate] datetime2 NOT NULL,
    [EventId] int NOT NULL,
    CONSTRAINT [PK_Tickets] PRIMARY KEY ([TicketId]),
    CONSTRAINT [FK_Tickets_Events_EventId] FOREIGN KEY ([EventId]) REFERENCES [Events]([EventId])
);

-- Create Orders Table
CREATE TABLE [dbo].[Orders] (
    [OrderId] int IDENTITY(1,1) NOT NULL,
    [OrderNumber] nvarchar(50) NOT NULL,
    [TotalAmount] decimal(18,2) NOT NULL,
    [DiscountAmount] decimal(18,2) NOT NULL DEFAULT 0,
    [FinalAmount] decimal(18,2) NOT NULL,
    [Status] int NOT NULL,
    [PaymentStatus] int NOT NULL,
    [PaymentMethod] int NULL,
    [TransactionId] nvarchar(100) NULL,
    [OrderDate] datetime2 NOT NULL,
    [PaymentDate] datetime2 NULL,
    [Notes] nvarchar(500) NULL,
    [CustomerId] int NOT NULL,
    CONSTRAINT [PK_Orders] PRIMARY KEY ([OrderId]),
    CONSTRAINT [FK_Orders_Users_CustomerId] FOREIGN KEY ([CustomerId]) REFERENCES [Users]([UserId])
);

-- Create OrderItems Table
CREATE TABLE [dbo].[OrderItems] (
    [OrderItemId] int IDENTITY(1,1) NOT NULL,
    [Quantity] int NOT NULL,
    [UnitPrice] decimal(18,2) NOT NULL,
    [TotalPrice] decimal(18,2) NOT NULL,
    [QRCode] nvarchar(50) NULL,
    [UsedDate] datetime2 NULL,
    [IsUsed] bit NOT NULL DEFAULT 0,
    [OrderId] int NOT NULL,
    [TicketId] int NOT NULL,
    CONSTRAINT [PK_OrderItems] PRIMARY KEY ([OrderItemId]),
    CONSTRAINT [FK_OrderItems_Orders_OrderId] FOREIGN KEY ([OrderId]) REFERENCES [Orders]([OrderId]),
    CONSTRAINT [FK_OrderItems_Tickets_TicketId] FOREIGN KEY ([TicketId]) REFERENCES [Tickets]([TicketId])
);

-- Create EventImages Table
CREATE TABLE [dbo].[EventImages] (
    [ImageId] int IDENTITY(1,1) NOT NULL,
    [ImageUrl] nvarchar(500) NOT NULL,
    [IsPrimary] bit NOT NULL DEFAULT 0,
    [CreatedDate] datetime2 NOT NULL,
    [EventId] int NOT NULL,
    CONSTRAINT [PK_EventImages] PRIMARY KEY ([ImageId]),
    CONSTRAINT [FK_EventImages_Events_EventId] FOREIGN KEY ([EventId]) REFERENCES [Events]([EventId])
);

-- Create Promotions Table
CREATE TABLE [dbo].[Promotions] (
    [PromotionId] int IDENTITY(1,1) NOT NULL,
    [Code] nvarchar(50) NOT NULL,
    [Name] nvarchar(100) NOT NULL,
    [Description] nvarchar(500) NULL,
    [Type] int NOT NULL,
    [DiscountValue] decimal(18,2) NOT NULL,
    [MinimumOrderAmount] decimal(18,2) NULL,
    [MaximumUsage] int NULL,
    [UsedCount] int NOT NULL DEFAULT 0,
    [StartDate] datetime2 NOT NULL,
    [EndDate] datetime2 NOT NULL,
    [IsActive] bit NOT NULL DEFAULT 1,
    [CreatedDate] datetime2 NOT NULL,
    CONSTRAINT [PK_Promotions] PRIMARY KEY ([PromotionId]),
    CONSTRAINT [IX_Promotions_Code] UNIQUE ([Code])
);

-- Insert Sample Data
-- (Include all sample data INSERT statements from above)
```

## Migration Guide

### From Development to Production

1. **Update Connection String**
   ```xml
   <connectionStrings>
     <add name="DefaultConnection" 
          connectionString="Server=YourProductionServer;Database=StarEventsDB;Integrated Security=true;" 
          providerName="System.Data.SqlClient" />
   </connectionStrings>
   ```

2. **Disable Automatic Database Creation**
   ```csharp
   public ApplicationDbContext() : base("DefaultConnection")
   {
       // Remove or comment out for production
       // Database.SetInitializer(new CreateDatabaseIfNotExists<ApplicationDbContext>());
   }
   ```

3. **Run Database Scripts**
   - Execute the complete database creation script
   - Insert sample data if needed
   - Verify all constraints and relationships

## Backup and Restore

### Backup Database
```sql
BACKUP DATABASE StarEventsDB 
TO DISK = 'C:\Backups\StarEventsDB.bak'
WITH FORMAT, INIT, NAME = 'StarEventsDB Full Backup';
```

### Restore Database
```sql
RESTORE DATABASE StarEventsDB 
FROM DISK = 'C:\Backups\StarEventsDB.bak'
WITH REPLACE;
```

### Automated Backup Script
```sql
DECLARE @BackupPath NVARCHAR(500) = 'C:\Backups\StarEventsDB_' + 
    FORMAT(GETDATE(), 'yyyyMMdd_HHmmss') + '.bak';

BACKUP DATABASE StarEventsDB 
TO DISK = @BackupPath
WITH FORMAT, INIT, NAME = 'StarEventsDB Automated Backup';
```

---

**Note**: This database setup guide provides complete instructions for setting up the StarEvents database. Follow the steps carefully and ensure proper backup procedures are in place before making any changes to production data.
