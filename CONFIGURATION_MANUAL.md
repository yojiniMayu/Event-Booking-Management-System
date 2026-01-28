# StarEvents Application Configuration Manual

## Table of Contents
1. [Application Settings](#application-settings)
2. [Database Configuration](#database-configuration)
3. [User Management](#user-management)
4. [Event Configuration](#event-configuration)
5. [Payment Settings](#payment-settings)
6. [Email Configuration](#email-configuration)
7. [Security Settings](#security-settings)
8. [Performance Tuning](#performance-tuning)

## Application Settings

### Web.config Configuration

#### Basic Application Settings
```xml
<appSettings>
  <!-- Application Information -->
  <add key="ApplicationName" value="StarEvents" />
  <add key="ApplicationVersion" value="1.0.0" />
  <add key="Environment" value="Development" />
  
  <!-- Feature Flags -->
  <add key="EnableRegistration" value="true" />
  <add key="EnableEmailNotifications" value="false" />
  <add key="EnablePaymentGateway" value="true" />
  <add key="EnableQRCodeGeneration" value="true" />
  
  <!-- System Settings -->
  <add key="DefaultPageSize" value="10" />
  <add key="MaxFileUploadSize" value="5242880" />
  <add key="SessionTimeout" value="30" />
</appSettings>
```

#### Connection Strings
```xml
<connectionStrings>
  <!-- Development Database -->
  <add name="DefaultConnection" 
       connectionString="Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True;Connect Timeout=30" 
       providerName="System.Data.SqlClient" />
  
  <!-- Production Database (Example) -->
  <!--
  <add name="DefaultConnection" 
       connectionString="Server=YourServer;Database=StarEventsDB;Integrated Security=true;Connect Timeout=30" 
       providerName="System.Data.SqlClient" />
  -->
</connectionStrings>
```

### Application Configuration Class

Create a configuration class for centralized settings:

```csharp
public static class AppConfig
{
    public static string ApplicationName => ConfigurationManager.AppSettings["ApplicationName"] ?? "StarEvents";
    public static string Environment => ConfigurationManager.AppSettings["Environment"] ?? "Development";
    public static bool EnableRegistration => bool.Parse(ConfigurationManager.AppSettings["EnableRegistration"] ?? "true");
    public static bool EnableEmailNotifications => bool.Parse(ConfigurationManager.AppSettings["EnableEmailNotifications"] ?? "false");
    public static int DefaultPageSize => int.Parse(ConfigurationManager.AppSettings["DefaultPageSize"] ?? "10");
    public static int SessionTimeout => int.Parse(ConfigurationManager.AppSettings["SessionTimeout"] ?? "30");
}
```

## Database Configuration

### Entity Framework Configuration

#### DbContext Configuration
```csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext() : base("DefaultConnection")
    {
        // Development settings
        if (AppConfig.Environment == "Development")
        {
            Database.SetInitializer(new CreateDatabaseIfNotExists<ApplicationDbContext>());
        }
        else
        {
            // Production settings
            Database.SetInitializer<ApplicationDbContext>(null);
        }
    }
}
```

#### Connection String Templates

**LocalDB (Development)**
```
Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\StarEventsDB.mdf;Integrated Security=True;Connect Timeout=30
```

**SQL Server Express**
```
Server=.\SQLEXPRESS;Database=StarEventsDB;Integrated Security=true;Connect Timeout=30
```

**SQL Server (Named Instance)**
```
Server=YourServer\InstanceName;Database=StarEventsDB;Integrated Security=true;Connect Timeout=30
```

**SQL Server (With Credentials)**
```
Server=YourServer;Database=StarEventsDB;User Id=YourUsername;Password=YourPassword;Connect Timeout=30
```

### Database Initialization

#### Seed Data Configuration
```csharp
public void SeedDatabase()
{
    if (!Users.Any())
    {
        // Create default admin user
        var adminUser = new User
        {
            FirstName = "System",
            LastName = "Administrator",
            Email = "admin@starevents.lk",
            Password = "admin123", // Hash in production
            PhoneNumber = "+94 11 234 5678",
            Address = "123 Admin Street, Colombo 01",
            Role = UserRole.Admin,
            IsActive = true,
            CreatedDate = DateTime.Now
        };
        
        Users.Add(adminUser);
        SaveChanges();
    }
}
```

## User Management

### User Roles Configuration

#### Role Definitions
```csharp
public enum UserRole
{
    Customer = 1,    // Can browse and book events
    Organizer = 2,   // Can create and manage events
    Admin = 3        // Full system access
}
```

#### Role-Based Access Control
```csharp
public class RoleAuthorizationAttribute : ActionFilterAttribute
{
    private readonly UserRole[] _allowedRoles;
    
    public RoleAuthorizationAttribute(params UserRole[] allowedRoles)
    {
        _allowedRoles = allowedRoles;
    }
    
    public override void OnActionExecuting(ActionExecutingContext filterContext)
    {
        var userRole = Session["UserRole"]?.ToString();
        if (string.IsNullOrEmpty(userRole) || !_allowedRoles.Any(r => r.ToString() == userRole))
        {
            filterContext.Result = new RedirectToRouteResult(
                new RouteValueDictionary(new { controller = "Home", action = "Login" }));
        }
    }
}
```

### User Registration Settings

#### Registration Configuration
```xml
<appSettings>
  <!-- Registration Settings -->
  <add key="RequireEmailVerification" value="false" />
  <add key="AllowOrganizerRegistration" value="true" />
  <add key="DefaultUserRole" value="Customer" />
  <add key="PasswordMinLength" value="6" />
  <add key="PasswordRequireSpecialChars" value="false" />
</appSettings>
```

## Event Configuration

### Event Categories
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

### Event Status Management
```csharp
public enum EventStatus
{
    Draft = 1,      // Not visible to public
    Published = 2,  // Visible and bookable
    Cancelled = 3,  // Cancelled by organizer
    Completed = 4   // Event has ended
}
```

### Event Configuration Settings
```xml
<appSettings>
  <!-- Event Settings -->
  <add key="MaxEventCapacity" value="10000" />
  <add key="MinEventPrice" value="100" />
  <add key="MaxEventPrice" value="100000" />
  <add key="EventImageMaxSize" value="5242880" />
  <add key="AllowedImageFormats" value="jpg,jpeg,png,gif" />
  <add key="EventDescriptionMaxLength" value="2000" />
</appSettings>
```

## Payment Settings

### Payment Gateway Configuration

#### Payment Methods
```csharp
public enum PaymentMethod
{
    CreditCard = 1,
    DebitCard = 2,
    PayPal = 3,
    BankTransfer = 4,
    Cash = 5
}
```

#### Payment Configuration
```xml
<appSettings>
  <!-- Payment Settings -->
  <add key="PaymentGatewayMode" value="Simulation" />
  <add key="PaymentGatewayURL" value="" />
  <add key="PaymentGatewayAPIKey" value="" />
  <add key="PaymentGatewaySecret" value="" />
  <add key="PaymentSuccessRate" value="95" />
  <add key="PaymentProcessingDelay" value="2000" />
</appSettings>
```

#### Payment Processing Configuration
```csharp
public class PaymentConfig
{
    public static string GatewayMode => ConfigurationManager.AppSettings["PaymentGatewayMode"] ?? "Simulation";
    public static string GatewayURL => ConfigurationManager.AppSettings["PaymentGatewayURL"] ?? "";
    public static string APIKey => ConfigurationManager.AppSettings["PaymentGatewayAPIKey"] ?? "";
    public static int SuccessRate => int.Parse(ConfigurationManager.AppSettings["PaymentSuccessRate"] ?? "95");
    public static int ProcessingDelay => int.Parse(ConfigurationManager.AppSettings["PaymentProcessingDelay"] ?? "2000");
}
```

### Currency Configuration
```xml
<appSettings>
  <!-- Currency Settings -->
  <add key="DefaultCurrency" value="LKR" />
  <add key="CurrencySymbol" value="LKR" />
  <add key="CurrencyDecimalPlaces" value="2" />
</appSettings>
```

## Email Configuration

### SMTP Settings
```xml
<system.net>
  <mailSettings>
    <smtp from="noreply@starevents.lk">
      <network host="smtp.gmail.com" 
               port="587" 
               userName="your-email@gmail.com" 
               password="your-password" 
               enableSsl="true" />
    </smtp>
  </mailSettings>
</system.net>
```

### Email Templates Configuration
```xml
<appSettings>
  <!-- Email Settings -->
  <add key="EmailServiceEnabled" value="false" />
  <add key="EmailFromAddress" value="noreply@starevents.lk" />
  <add key="EmailFromName" value="StarEvents" />
  <add key="EmailTemplatePath" value="~/EmailTemplates/" />
</appSettings>
```

## Security Settings

### Authentication Configuration
```xml
<system.web>
  <!-- Authentication -->
  <authentication mode="Forms">
    <forms loginUrl="~/Home/Login" 
           timeout="30" 
           cookieless="false" 
           requireSSL="false" />
  </authentication>
  
  <!-- Authorization -->
  <authorization>
    <deny users="?" />
  </authorization>
</system.web>
```

### Session Configuration
```xml
<system.web>
  <sessionState mode="InProc" 
                cookieless="false" 
                timeout="30" 
                regenerateExpiredSessionId="true" />
</system.web>
```

### Security Headers
```xml
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <add name="X-Content-Type-Options" value="nosniff" />
      <add name="X-Frame-Options" value="DENY" />
      <add name="X-XSS-Protection" value="1; mode=block" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

### Password Security
```csharp
public class SecurityConfig
{
    public static int PasswordMinLength => int.Parse(ConfigurationManager.AppSettings["PasswordMinLength"] ?? "6");
    public static bool RequireSpecialChars => bool.Parse(ConfigurationManager.AppSettings["PasswordRequireSpecialChars"] ?? "false");
    public static int MaxLoginAttempts => int.Parse(ConfigurationManager.AppSettings["MaxLoginAttempts"] ?? "5");
    public static int LockoutDuration => int.Parse(ConfigurationManager.AppSettings["LockoutDuration"] ?? "15");
}
```

## Performance Tuning

### Caching Configuration
```xml
<system.web>
  <caching>
    <outputCacheSettings>
      <outputCacheProfiles>
        <add name="EventList" duration="300" varyByParam="category;searchTerm" />
        <add name="EventDetails" duration="600" varyByParam="id" />
      </outputCacheProfiles>
    </outputCacheSettings>
  </caching>
</system.web>
```

### Database Performance
```xml
<appSettings>
  <!-- Database Performance -->
  <add key="CommandTimeout" value="30" />
  <add key="ConnectionTimeout" value="30" />
  <add key="EnableQueryLogging" value="false" />
  <add key="MaxPoolSize" value="100" />
</appSettings>
```

### Application Performance
```xml
<appSettings>
  <!-- Application Performance -->
  <add key="EnableCompression" value="true" />
  <add key="EnableMinification" value="true" />
  <add key="MaxRequestLength" value="51200" />
  <add key="ExecutionTimeout" value="90" />
</appSettings>
```

## Logging Configuration

### Logging Settings
```xml
<appSettings>
  <!-- Logging -->
  <add key="LogLevel" value="Info" />
  <add key="LogFilePath" value="~/Logs/" />
  <add key="EnableRequestLogging" value="false" />
  <add key="EnableErrorLogging" value="true" />
</appSettings>
```

### Logging Implementation
```csharp
public static class Logger
{
    private static readonly string LogPath = HttpContext.Current.Server.MapPath(ConfigurationManager.AppSettings["LogFilePath"]);
    
    public static void LogInfo(string message)
    {
        if (ConfigurationManager.AppSettings["LogLevel"] == "Info")
        {
            WriteLog("INFO", message);
        }
    }
    
    public static void LogError(string message, Exception ex = null)
    {
        WriteLog("ERROR", message, ex);
    }
    
    private static void WriteLog(string level, string message, Exception ex = null)
    {
        var logEntry = $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} [{level}] {message}";
        if (ex != null)
        {
            logEntry += $"\nException: {ex.Message}\nStack Trace: {ex.StackTrace}";
        }
        
        File.AppendAllText(Path.Combine(LogPath, $"log_{DateTime.Now:yyyy-MM-dd}.txt"), logEntry + Environment.NewLine);
    }
}
```

## Environment-Specific Configuration

### Development Environment
```xml
<appSettings>
  <add key="Environment" value="Development" />
  <add key="EnableDetailedErrors" value="true" />
  <add key="LogLevel" value="Debug" />
  <add key="PaymentGatewayMode" value="Simulation" />
</appSettings>
```

### Staging Environment
```xml
<appSettings>
  <add key="Environment" value="Staging" />
  <add key="EnableDetailedErrors" value="false" />
  <add key="LogLevel" value="Info" />
  <add key="PaymentGatewayMode" value="Test" />
</appSettings>
```

### Production Environment
```xml
<appSettings>
  <add key="Environment" value="Production" />
  <add key="EnableDetailedErrors" value="false" />
  <add key="LogLevel" value="Error" />
  <add key="PaymentGatewayMode" value="Live" />
  <add key="RequireSSL" value="true" />
</appSettings>
```

## Configuration Validation

### Configuration Validation Class
```csharp
public static class ConfigurationValidator
{
    public static List<string> ValidateConfiguration()
    {
        var errors = new List<string>();
        
        // Validate required settings
        if (string.IsNullOrEmpty(ConfigurationManager.ConnectionStrings["DefaultConnection"]?.ConnectionString))
        {
            errors.Add("DefaultConnection connection string is required");
        }
        
        // Validate numeric settings
        if (!int.TryParse(ConfigurationManager.AppSettings["DefaultPageSize"], out int pageSize) || pageSize <= 0)
        {
            errors.Add("DefaultPageSize must be a positive integer");
        }
        
        return errors;
    }
}
```

---

**Note**: This configuration manual provides comprehensive settings for the StarEvents application. Adjust the values according to your specific requirements and environment needs.