# StarEvents - Online Event Ticketing System

## Overview

StarEvents is a comprehensive online event ticketing web application built with ASP.NET MVC. It provides a complete solution for event organizers to manage events and for customers to discover, book, and pay for event tickets online.

## Features Implemented

### ✅ Core Features
- **User Management**: Registration, login, and profile management for Customers, Organizers, and Admins
- **Event Management**: Create, update, and manage events with detailed information
- **Ticket Booking**: Complete booking flow with real-time availability checking
- **Payment Processing**: Integrated payment gateway with multiple payment methods
- **QR Code Tickets**: Generate unique QR codes for entry validation
- **Order Management**: Track orders, view order history, and manage tickets
- **Dashboard Systems**: Role-based dashboards for different user types
- **Responsive Design**: Modern, mobile-friendly UI with dark theme

### ✅ User Roles & Permissions
- **Customer**: Browse events, book tickets, manage profile, view order history
- **Organizer**: Create/manage events, view analytics, track sales
- **Admin**: System oversight, user management, revenue tracking

### ✅ Technical Features
- **Entity Framework**: Database-first approach with Code First migrations
- **MVC Architecture**: Clean separation of concerns
- **Session Management**: Secure user authentication and authorization
- **Data Validation**: Client and server-side validation
- **Error Handling**: Comprehensive error handling and logging
- **Responsive UI**: Bootstrap-based responsive design

## System Architecture

### Database Schema
- **Users**: Customer, Organizer, Admin user management
- **Events**: Event information, categories, pricing
- **Tickets**: Ticket types, pricing, availability
- **Orders**: Order management and payment tracking
- **OrderItems**: Individual ticket purchases with QR codes

### Controllers
- **HomeController**: Authentication, registration, main navigation
- **EventsController**: Event browsing, booking, search functionality
- **CustomerController**: Customer dashboard, tickets, order history
- **OrganizerController**: Event management, analytics, sales tracking
- **PaymentController**: Payment processing, order confirmation
- **AdminController**: System administration (existing)

## Installation Guide

### Prerequisites
- Visual Studio 2019 or later
- .NET Framework 4.7.2 or later
- SQL Server LocalDB or SQL Server Express
- IIS Express (included with Visual Studio)

### Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone [repository-url]
   cd WebApplication1
   ```

2. **Open in Visual Studio**
   - Open `WebApplication1.sln` in Visual Studio
   - Restore NuGet packages if prompted

3. **Database Setup**
   - The application uses Entity Framework with LocalDB
   - Database will be created automatically on first run
   - Sample data will be seeded automatically

4. **Run the Application**
   - Press F5 or click "Start Debugging"
   - Application will open in your default browser
   - Default URL: `https://localhost:44335`

### Sample Accounts

**Admin Account:**
- Email: `admin@starevents.lk`
- Password: `admin123`

**Organizer Account:**
- Email: `organizer@starevents.lk`
- Password: `org123`

**Customer Account:**
- Email: `customer@starevents.lk`
- Password: `cust123`

## Usage Guide

### For Customers

1. **Registration & Login**
   - Visit the homepage and click "Login" or "Register"
   - Create an account or use sample credentials
   - Access customer dashboard after login

2. **Browse Events**
   - Use the "Browse Events" section to find events
   - Filter by category, date, or location
   - View detailed event information

3. **Book Tickets**
   - Click on an event to view details
   - Select number of tickets
   - Click "Book Now" to proceed to payment
   - Complete payment process
   - Receive confirmation with QR codes

4. **Manage Tickets**
   - View "My Tickets" in customer dashboard
   - Download or share tickets
   - View order history

### For Organizers

1. **Access Dashboard**
   - Login with organizer credentials
   - Access organizer dashboard with analytics

2. **Create Events**
   - Click "Create New Event"
   - Fill in event details (title, description, date, venue, pricing)
   - Set capacity and ticket types
   - Save as draft or publish immediately

3. **Manage Events**
   - View all events in "My Events"
   - Edit event details
   - View analytics and sales data
   - Track ticket sales and revenue

4. **Analytics**
   - View sales performance
   - Track ticket sales
   - Monitor revenue

### For Admins

1. **System Overview**
   - Access admin dashboard
   - View system-wide statistics
   - Monitor user activity

2. **User Management**
   - View all users
   - Add new users
   - Manage user roles

3. **Event Oversight**
   - Monitor all events
   - Review event content
   - Manage system settings

## API Endpoints

### Events
- `GET /Events` - List all published events
- `GET /Events/Details/{id}` - Get event details
- `GET /Events/Search` - Search events by category/term
- `POST /Events/Details` - Process ticket booking

### Payment
- `GET /Payment/Process/{orderId}` - Payment page
- `POST /Payment/ProcessPayment` - Process payment
- `GET /Payment/PaymentSuccess/{orderId}` - Payment confirmation

### Customer
- `GET /Customer/Dashboard` - Customer dashboard
- `GET /Customer/MyTickets` - View customer tickets
- `GET /Customer/OrderHistory` - View order history
- `GET /Customer/Profile` - Customer profile

### Organizer
- `GET /Organizer/Dashboard` - Organizer dashboard
- `GET /Organizer/Events` - List organizer events
- `GET /Organizer/CreateEvent` - Create event form
- `POST /Organizer/CreateEvent` - Create new event
- `GET /Organizer/EditEvent/{id}` - Edit event form
- `POST /Organizer/UpdateEvent` - Update event

## Database Schema

### Key Tables

**Users**
- UserId (PK)
- FirstName, LastName, Email, Password
- Role (Customer/Organizer/Admin)
- PhoneNumber, Address
- OrganizationName (for Organizers)
- LoyaltyPoints, IsActive

**Events**
- EventId (PK)
- Title, Description, Category
- EventDate, EventTime, Venue, Address, City
- TotalCapacity, AvailableTickets, BasePrice
- Status (Draft/Published/Cancelled/Completed)
- OrganizerId (FK)

**Tickets**
- TicketId (PK)
- Type (General/VIP/Premium/Student/Senior/Group)
- Name, Price, Quantity, AvailableQuantity
- EventId (FK)

**Orders**
- OrderId (PK)
- OrderNumber, CustomerId (FK)
- TotalAmount, FinalAmount
- Status, PaymentStatus, PaymentMethod
- TransactionId, OrderDate, PaymentDate

**OrderItems**
- OrderItemId (PK)
- OrderId (FK), TicketId (FK)
- Quantity, UnitPrice, TotalPrice
- QRCode, IsUsed, UsedDate

## Security Features

- **Session Management**: Secure user sessions with role-based access
- **Input Validation**: Client and server-side validation
- **SQL Injection Protection**: Entity Framework parameterized queries
- **XSS Protection**: HTML encoding in views
- **Authentication**: Role-based authentication system
- **Data Encryption**: Password hashing (ready for implementation)

## Performance Optimizations

- **Database Indexing**: Optimized queries with proper indexing
- **Lazy Loading**: Entity Framework lazy loading for related data
- **Caching**: Session-based caching for user data
- **Pagination**: Efficient data loading for large datasets
- **Image Optimization**: Responsive image handling

## Future Enhancements

### Planned Features
- **Email Notifications**: Automated email confirmations
- **Mobile App**: React Native mobile application
- **Advanced Analytics**: Detailed reporting and insights
- **Social Integration**: Social media sharing and login
- **Multi-language Support**: Internationalization
- **API Integration**: RESTful API for third-party integrations

### Technical Improvements
- **Microservices Architecture**: Break down into microservices
- **Cloud Deployment**: Azure/AWS deployment
- **CI/CD Pipeline**: Automated deployment pipeline
- **Unit Testing**: Comprehensive test coverage
- **Performance Monitoring**: Application performance monitoring

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Ensure SQL Server LocalDB is installed
   - Check connection string in Web.config
   - Verify database permissions

2. **Login Issues**
   - Use sample credentials provided
   - Check user role in database
   - Clear browser cache and cookies

3. **Payment Processing**
   - Payment gateway is simulated for demo
   - Use any valid card details for testing
   - Check browser console for errors

4. **Event Creation**
   - Ensure all required fields are filled
   - Check date format (YYYY-MM-DD)
   - Verify image URLs are accessible

### Support

For technical support or questions:
- Check the application logs in Visual Studio Output window
- Review the database for data integrity
- Ensure all NuGet packages are restored

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is developed for educational purposes as part of a case study for StarEvents Pvt Ltd.

## Acknowledgments

- Built with ASP.NET MVC Framework
- UI components from Bootstrap
- Icons from Font Awesome
- Database management with Entity Framework
- Payment processing simulation for demonstration

---

**StarEvents - Your Gateway to Amazing Events!** 🎫✨
