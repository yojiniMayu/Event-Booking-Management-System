# StarEvents - Online Event Ticketing System
## Comprehensive Installation Guide

### Table of Contents
1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Steps](#installation-steps)
4. [Database Setup](#database-setup)
5. [Configuration](#configuration)
6. [Testing the Installation](#testing-the-installation)
7. [Troubleshooting](#troubleshooting)

---

## System Requirements

### Minimum Requirements
- **Operating System**: Windows 10/11, Windows Server 2016/2019/2022
- **RAM**: 4 GB minimum, 8 GB recommended
- **Storage**: 2 GB free disk space
- **Processor**: Intel Core i3 or equivalent

### Software Requirements
- **.NET Framework**: 4.8.1 or higher
- **Visual Studio**: 2019 or later (for development)
- **SQL Server**: LocalDB, SQL Server Express, or SQL Server Standard
- **IIS**: 10.0 or later (for production deployment)

---

## Prerequisites

### 1. Install .NET Framework 4.8.1
1. Download .NET Framework 4.8.1 from Microsoft's official website
2. Run the installer as Administrator
3. Restart your computer after installation

### 2. Install Visual Studio (Development Environment)
1. Download Visual Studio 2019 or later
2. During installation, ensure the following workloads are selected:
   - ASP.NET and web development
   - .NET desktop development
   - Data storage and processing

### 3. Install SQL Server
Choose one of the following options:

#### Option A: SQL Server LocalDB (Recommended for Development)
- Included with Visual Studio
- No additional installation required

#### Option B: SQL Server Express (Free)
1. Download SQL Server Express from Microsoft's website
2. Run the installer
3. Choose "Basic" installation
4. Note the instance name (usually "SQLEXPRESS")

#### Option C: SQL Server Standard/Enterprise
1. Install SQL Server with default settings
2. Ensure SQL Server Browser service is running

---

## Installation Steps

### Step 1: Download the Application
1. Extract the StarEvents application files to your desired location
2. Ensure all files are extracted properly

### Step 2: Open the Project
1. Launch Visual Studio
2. Click "Open a project or solution"
3. Navigate to the extracted folder
4. Select `WebApplication1.sln`
5. Click "Open"

### Step 3: Restore NuGet Packages
1. Right-click on the solution in Solution Explorer
2. Select "Restore NuGet Packages"
3. Wait for the restoration to complete

### Step 4: Build the Solution
1. Press `Ctrl + Shift + B` or go to Build > Build Solution
2. Ensure the build completes without errors

---

## Database Setup

### Method 1: Using SQL Server Management Studio (SSMS)

1. **Install SSMS** (if not already installed)
   - Download from Microsoft's website
   - Install with default settings

2. **Connect to SQL Server**
   - Open SSMS
   - Connect to your SQL Server instance
   - For LocalDB: `(localdb)\MSSQLLocalDB`

3. **Run the Database Script**
   - Open the `Scripts/DatabaseInit.sql` file
   - Execute the script (F5 or click Execute)
   - Verify the database and tables are created

### Method 2: Using Visual Studio

1. **Open Server Explorer**
   - Go to View > Server Explorer
   - Right-click "Data Connections"
   - Select "Add Connection"

2. **Configure Connection**
   - Data source: Microsoft SQL Server Database File
   - Database file name: Browse to your App_Data folder
   - Click "OK"

3. **Run Database Script**
   - Right-click the database connection
   - Select "New Query"
   - Copy and paste the contents of `Scripts/DatabaseInit.sql`
   - Execute the query

### Method 3: Using Package Manager Console

1. **Open Package Manager Console**
   - Go to Tools > NuGet Package Manager > Package Manager Console

2. **Enable Migrations**
   ```
   Enable-Migrations
   ```

3. **Add Initial Migration**
   ```
   Add-Migration InitialCreate
   ```

4. **Update Database**
   ```
   Update-Database
   ```

---

## Configuration

### 1. Update Connection String
1. Open `Web.config`
2. Locate the `<connectionStrings>` section
3. Update the connection string if needed:

```xml
<connectionStrings>
  <add name="DefaultConnection" 
       connectionString="Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

### 2. Configure Authentication
The application uses Forms Authentication. The configuration is already set in `Web.config`:

```xml
<authentication mode="Forms">
  <forms loginUrl="~/Account/Login" timeout="2880" />
</authentication>
```

### 3. Set Application Settings
Update any application-specific settings in the `<appSettings>` section of `Web.config`:

```xml
<appSettings>
  <add key="webpages:Version" value="3.0.0.0" />
  <add key="webpages:Enabled" value="false" />
  <add key="ClientValidationEnabled" value="true" />
  <add key="UnobtrusiveJavaScriptEnabled" value="true" />
</appSettings>
```

---

## Testing the Installation

### 1. Run the Application
1. Press `F5` or click the "Start" button in Visual Studio
2. The application should open in your default browser
3. The URL should be something like `http://localhost:port/`

### 2. Test Default Login Credentials
Use the following credentials to test different user roles:

#### Admin User
- **Email**: admin@starevents.lk
- **Password**: admin123
- **Access**: Full system administration

#### Organizer User
- **Email**: organizer@starevents.lk
- **Password**: org123
- **Access**: Event management and analytics

#### Customer User
- **Email**: customer@starevents.lk
- **Password**: cust123
- **Access**: Browse events and purchase tickets

### 3. Verify Functionality
1. **Home Page**: Should display with warm tones theme
2. **User Registration**: Create a new user account
3. **Event Browsing**: View available events
4. **Dashboard Access**: Login and access role-specific dashboards

---

## Troubleshooting

### Common Issues and Solutions

#### 1. Database Connection Issues
**Problem**: "Cannot connect to database" error
**Solutions**:
- Verify SQL Server is running
- Check connection string in Web.config
- Ensure database file exists in App_Data folder
- Run the database initialization script

#### 2. Build Errors
**Problem**: Solution fails to build
**Solutions**:
- Restore NuGet packages
- Clean and rebuild solution
- Check for missing references
- Verify .NET Framework version

#### 3. Authentication Issues
**Problem**: Login not working
**Solutions**:
- Check if user exists in database
- Verify password (case-sensitive)
- Clear browser cache and cookies
- Check session timeout settings

#### 4. CSS/Styling Issues
**Problem**: Warm tones theme not displaying
**Solutions**:
- Verify WarmTones.css is included in layout
- Check file paths in Views/Shared/_Layout.cshtml
- Clear browser cache
- Ensure Bootstrap is properly loaded

#### 5. Permission Issues
**Problem**: Access denied errors
**Solutions**:
- Verify user role in database
- Check controller authorization logic
- Ensure proper session management
- Clear session and re-login

### Getting Help

If you encounter issues not covered in this guide:

1. **Check the Logs**: Look for error messages in the browser console
2. **Database Verification**: Ensure all tables are created properly
3. **File Permissions**: Verify the application has proper file access
4. **Network Issues**: Check firewall and antivirus settings

### Support Information

- **Application Version**: 1.0.0
- **Framework**: ASP.NET MVC 5.2.9
- **Database**: SQL Server with Entity Framework 6.4.4
- **Theme**: Warm Tones Color Palette

---

## Post-Installation

### Security Recommendations

1. **Change Default Passwords**: Update all default user passwords
2. **Database Security**: Use strong database passwords
3. **HTTPS**: Configure SSL certificates for production
4. **Regular Updates**: Keep all components updated

### Performance Optimization

1. **Database Indexing**: Add indexes for frequently queried columns
2. **Caching**: Implement output caching for static content
3. **Image Optimization**: Compress event images
4. **CDN**: Use Content Delivery Network for static assets

### Backup Strategy

1. **Database Backups**: Schedule regular database backups
2. **File Backups**: Backup uploaded images and documents
3. **Configuration Backups**: Keep copies of configuration files
4. **Version Control**: Use source control for code changes

---

**Installation Complete!** 🎉

Your StarEvents application should now be running successfully. Enjoy managing your events with the beautiful warm tones interface!
