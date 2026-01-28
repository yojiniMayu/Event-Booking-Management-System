# StarEvents Installation & Configuration Manual

## Table of Contents
1. [System Requirements](#system-requirements)
2. [Installation Steps](#installation-steps)
3. [Configuration](#configuration)
4. [Database Setup](#database-setup)
5. [Testing](#testing)
6. [Troubleshooting](#troubleshooting)
7. [Deployment](#deployment)

## System Requirements

### Minimum Requirements
- **Operating System**: Windows 10/11, Windows Server 2016+
- **Visual Studio**: 2019 or later (Community, Professional, or Enterprise)
- **.NET Framework**: 4.7.2 or later
- **SQL Server**: LocalDB, SQL Server Express, or SQL Server Standard
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 2GB free space
- **Browser**: Chrome, Firefox, Edge, or Safari (latest versions)

### Recommended Requirements
- **Visual Studio**: 2022 Professional or Enterprise
- **SQL Server**: SQL Server 2019 or later
- **RAM**: 16GB or more
- **Storage**: SSD with 10GB+ free space
- **Network**: Stable internet connection for NuGet packages

## Installation Steps

### Step 1: Download and Extract
1. Download the StarEvents project files
2. Extract to a folder (e.g., `C:\Projects\StarEvents`)
3. Ensure all files are extracted properly

### Step 2: Open in Visual Studio
1. Launch Visual Studio
2. Click "Open a project or solution"
3. Navigate to the extracted folder
4. Select `WebApplication1.sln`
5. Click "Open"

### Step 3: Restore NuGet Packages
1. Right-click on the solution in Solution Explorer
2. Select "Restore NuGet Packages"
3. Wait for packages to download and restore
4. Check Output window for any errors

### Step 4: Build the Solution
1. Press `Ctrl+Shift+B` or go to Build → Build Solution
2. Ensure build completes without errors
3. Check Output window for any warnings

## Configuration

### Web.config Settings

#### Connection String
```xml
<connectionStrings>
  <add name="DefaultConnection" 
       connectionString="Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

#### Application Settings
```xml
<appSettings>
  <add key="EnableDetailedErrors" value="true" />
  <add key="DatabaseInitialization" value="true" />
  <add key="PaymentGatewayMode" value="Simulation" />
  <add key="EmailServiceEnabled" value="false" />
</appSettings>
```

### Environment Configuration

#### Development Environment
- Set `EnableDetailedErrors` to `true`
- Use LocalDB for database
- Enable debug mode

#### Production Environment
- Set `EnableDetailedErrors` to `false`
- Use SQL Server for database
- Disable debug mode
- Configure proper connection strings

## Database Setup

### Automatic Setup (Recommended)
1. Run the application (F5)
2. Navigate to the homepage
3. Database will be created automatically
4. Sample data will be seeded

### Manual Setup
1. Open SQL Server Management Studio
2. Connect to your SQL Server instance
3. Create a new database named `StarEventsDB`
4. Run the following SQL script:

```sql
-- Create database
CREATE DATABASE StarEventsDB;
GO

USE StarEventsDB;
GO

-- Enable Entity Framework migrations
-- (This will be handled automatically by the application)
```

### Sample Data
The application includes sample data:
- **Admin User**: admin@starevents.lk / admin123
- **Organizer User**: organizer@starevents.lk / org123
- **Customer User**: customer@starevents.lk / cust123
- **Sample Events**: Music Festival, Theatre Show
- **Sample Tickets**: General and VIP tickets

## Testing

### Functional Testing

#### 1. User Registration
1. Navigate to `/Home/Register`
2. Fill in registration form
3. Submit and verify account creation
4. Test login with new credentials

#### 2. Event Browsing
1. Navigate to `/Events`
2. Verify events are displayed
3. Test search functionality
4. Test category filtering

#### 3. Ticket Booking
1. Login as customer
2. Select an event
3. Choose ticket quantity
4. Complete booking process
5. Verify order creation

#### 4. Payment Processing
1. Proceed to payment page
2. Enter payment details
3. Submit payment
4. Verify payment success
5. Check order status update

#### 5. Event Management (Organizer)
1. Login as organizer
2. Create new event
3. Edit existing event
4. View analytics
5. Test event publishing

### Performance Testing
1. Test with multiple concurrent users
2. Verify database performance
3. Check page load times
4. Test with large datasets

## Troubleshooting

### Common Issues and Solutions

#### 1. Build Errors
**Problem**: Solution fails to build
**Solutions**:
- Restore NuGet packages
- Check .NET Framework version
- Verify all project references
- Clean and rebuild solution

#### 2. Database Connection Issues
**Problem**: Cannot connect to database
**Solutions**:
- Verify SQL Server is running
- Check connection string
- Ensure LocalDB is installed
- Verify database permissions

#### 3. Login Issues
**Problem**: Cannot login with sample credentials
**Solutions**:
- Check database has sample data
- Verify user roles in database
- Clear browser cache
- Check session configuration

#### 4. Payment Processing Errors
**Problem**: Payment fails or errors occur
**Solutions**:
- Check payment gateway configuration
- Verify form validation
- Check browser console for errors
- Test with different payment methods

#### 5. Event Creation Issues
**Problem**: Cannot create or edit events
**Solutions**:
- Verify organizer permissions
- Check required field validation
- Ensure proper date formats
- Verify image URL accessibility

### Debug Mode
Enable debug mode for detailed error information:
```xml
<system.web>
  <compilation debug="true" targetFramework="4.7.2" />
</system.web>
```

### Logging
Check application logs in:
- Visual Studio Output window
- Windows Event Viewer
- Application trace files

## Deployment

### Development Deployment
1. Build solution in Release mode
2. Publish to local IIS
3. Configure application pool
4. Set up database connection

### Production Deployment

#### Prerequisites
- Windows Server with IIS
- SQL Server instance
- SSL certificate
- Domain name (optional)

#### Steps
1. **Prepare Server**
   - Install IIS and required features
   - Install .NET Framework 4.7.2+
   - Configure SQL Server

2. **Deploy Application**
   - Build solution in Release mode
   - Publish to server
   - Configure IIS application
   - Set up application pool

3. **Configure Database**
   - Create production database
   - Update connection strings
   - Run database migrations
   - Seed initial data

4. **Security Configuration**
   - Enable HTTPS
   - Configure authentication
   - Set up firewall rules
   - Configure backup procedures

### Environment Variables
Set the following environment variables:
```
ASPNET_ENV=Production
CONNECTION_STRING=YourProductionConnectionString
PAYMENT_GATEWAY_URL=YourPaymentGatewayURL
EMAIL_SERVICE_URL=YourEmailServiceURL
```

## Maintenance

### Regular Tasks
1. **Database Maintenance**
   - Regular backups
   - Index optimization
   - Data cleanup

2. **Application Updates**
   - Security patches
   - Feature updates
   - Performance improvements

3. **Monitoring**
   - Application performance
   - Error tracking
   - User activity

### Backup Procedures
1. **Database Backup**
   ```sql
   BACKUP DATABASE StarEventsDB 
   TO DISK = 'C:\Backups\StarEventsDB.bak'
   ```

2. **Application Backup**
   - Backup application files
   - Backup configuration files
   - Backup uploaded content

### Security Updates
1. Keep .NET Framework updated
2. Update NuGet packages regularly
3. Monitor security advisories
4. Apply security patches promptly

## Support and Documentation

### Additional Resources
- [ASP.NET MVC Documentation](https://docs.microsoft.com/en-us/aspnet/mvc/)
- [Entity Framework Documentation](https://docs.microsoft.com/en-us/ef/)
- [SQL Server Documentation](https://docs.microsoft.com/en-us/sql/)

### Contact Information
For technical support or questions about this implementation:
- Review the README.md file
- Check the application logs
- Consult the troubleshooting section

---

**Note**: This manual covers the complete installation and configuration process for the StarEvents application. Follow the steps carefully and refer to the troubleshooting section if you encounter any issues.
