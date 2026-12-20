**CarHub**

CarHub is a C# Windows Forms desktop app connected to Microsoft SQL Server. We built it for our OOP2 course at AIUB to digitize a car dealership and service center—handling vehicle sales, service bookings, digital wallet transactions, and role-based dashboards in one place.

**What Each Role Can Do**

**Admin**

Monitor total cars, sales, customers, employees, and dealership balance from the dashboard

Withdraw accumulated system revenue

Add, update status (Active/Inactive), or remove employee accounts

Add, update, or remove vehicles from the inventory (with image support)

View, activate/deactivate, or delete customer accounts

Check complete sales and service analytics logs

**Employee**

Track available cars, daily sales, active service jobs, and commission balance

Add new cars with images and update existing vehicle details

Add and manage customer accounts

Confirm or cancel customer purchase offers (updates car status and logs commission)

Update service request statuses and mark jobs completed (automatically deducts the cost from the customer's wallet)

**Customer**

Check owned cars, cars in service, pending orders, and wallet balance from the dashboard

Add funds to the digital wallet

Manage a personal garage (add, update, or remove owned vehicles)

Browse available cars and submit purchase offers

Book maintenance services from the service catalog

Update profile details and change password

View past car order history and service records

**Tech Stack**

Desktop App: C# Windows Forms (.NET Framework)

Database: Microsoft SQL Server (SQL Server Management Studio)

**Database Tables**

The database uses 5 tables:

dbo.Users — stores Admin, Employee, and Customer accounts, roles, NID, status, and wallet balance

dbo.Cars — stores vehicle brand, model, year, price, status, image path, listing employee, and current owner

dbo.SalesRecords — tracks purchase offers, asking price, final price, sale date, and order status

dbo.ServiceRecords — logs booked maintenance jobs, service details, cost, assigned employee, and status

dbo.ServiceList — holds available maintenance services and standard pricing

**SQL Setup Script**

CREATE TABLE dbo.Users (
    UserID INT PRIMARY KEY IDENTITY(1,1),
    FullName NVARCHAR(100) NULL,
    Username NVARCHAR(50) NOT NULL UNIQUE,
    Password NVARCHAR(255) NOT NULL,
    Role NVARCHAR(20) NULL DEFAULT 'Customer',
    Email NVARCHAR(100) NULL,
    NID NVARCHAR(30) NULL,
    Status NVARCHAR(20) NULL DEFAULT 'Active',
    Balance DECIMAL(18, 2) NULL DEFAULT 0.00
);

CREATE TABLE dbo.Cars (
    CarID INT IDENTITY(1,1) PRIMARY KEY NOT NULL,
    Brand NVARCHAR(50) NOT NULL,
    Model NVARCHAR(50) NOT NULL,
    Year INT NOT NULL DEFAULT 2024,
    Price DECIMAL(10, 2) NOT NULL,
    Status NVARCHAR(20) NULL DEFAULT 'Available',
    ListedBy INT NULL,
    Image_Path NVARCHAR(MAX) NULL,
    OwnerID INT NOT NULL,
    CONSTRAINT FK_Cars_ListedBy FOREIGN KEY (ListedBy) REFERENCES dbo.Users(UserID),
    CONSTRAINT FK_Cars_OwnerID FOREIGN KEY (OwnerID) REFERENCES dbo.Users(UserID)
);

CREATE TABLE dbo.ServiceRecords (
    ServiceID INT IDENTITY(1,1) PRIMARY KEY NOT NULL,
    CarID INT NULL,
    ServiceDate DATETIME NULL DEFAULT GETDATE(),
    ServiceDetails NVARCHAR(MAX) NULL,
    ServiceCost DECIMAL(10, 2) NOT NULL,
    ServicedBy INT NULL,
    ServiceStatus VARCHAR(50) NULL DEFAULT 'Pending',
    CONSTRAINT FK_ServiceRecords_Cars FOREIGN KEY (CarID) REFERENCES dbo.Cars(CarID),
    CONSTRAINT FK_ServiceRecords_ServicedBy FOREIGN KEY (ServicedBy) REFERENCES dbo.Users(UserID)
);

CREATE TABLE dbo.SalesRecords (
    SalesID INT IDENTITY(1,1) PRIMARY KEY NOT NULL,
    CarID INT NULL,
    CustomerID INT NULL,
    SellerID INT NULL,
    SaleDate DATETIME NULL DEFAULT GETDATE(),
    FinalPrice DECIMAL(10, 2) NOT NULL,
    SalesStatus VARCHAR(50) NULL DEFAULT 'Pending',
    InitialPrice DECIMAL(10, 2) NULL,
    CONSTRAINT FK_SalesRecords_Cars FOREIGN KEY (CarID) REFERENCES dbo.Cars(CarID),
    CONSTRAINT FK_SalesRecords_Seller FOREIGN KEY (SellerID) REFERENCES dbo.Users(UserID),
    CONSTRAINT FK_SalesRecords_Customer FOREIGN KEY (CustomerID) REFERENCES dbo.Users(UserID)
);

CREATE TABLE dbo.ServiceList (
    ServiceID INT IDENTITY(1,1) PRIMARY KEY NOT NULL,
    ServiceName NVARCHAR(200) NOT NULL,
    Price DECIMAL(10, 2) NOT NULL
);


**How to Run Locally**

Open the solution (.sln) file in Visual Studio.

Create a database in SQL Server Management Studio (SSMS) and run the SQL script above to set up the tables.

Update the SQL Server connection string in the project to match your local server/instance name.

Build and run the project (F5).

**Course & Team**

Course: CSC2210: Object Oriented Programming 2 (Fall 2025-2026, Section K, Group 16)

Institution: American International University–Bangladesh (AIUB)

Supervisor: Zahiduddin Ahmed

Team Members:

Md Shafayet Hossan

Wakil Mahmud Rahat

Amir Hossaen
