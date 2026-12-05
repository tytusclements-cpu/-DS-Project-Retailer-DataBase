# Retailer Database Management System

## CSC 4710 -- Database Systems Project

**Project Name:** Retailer Database Management System\
**Team Members:** Tytus Clements and Quang Tran

------------------------------------------------------------------------

## 1. Project Overview

The Retailer Database Management System is designed to support the daily
operations of a retail business. It uses an Oracle relational database
to store and manage information about products, brands, vendors, stores,
customers, inventory, sales, online orders, reorders, and shipments.

A Python application provides a graphical interface for viewing and
managing database records and performing common retail operations. The
project demonstrates relational database design, SQL queries, database
constraints, transaction management, reporting, and concurrent database
access.

## 2. Project Objectives

The main objectives are to:

-   Design a relational database for a retail business.
-   Create an Entity-Relationship (ER) diagram.
-   Develop a relational schema with primary and foreign keys.
-   Implement database tables, constraints, and indexes.
-   Populate the database with sample data.
-   Develop a Python application that interacts with the Oracle
    database.
-   Generate reports using SQL queries.
-   Test database operations, transactions, and concurrent inventory
    operations.

## 3. Technologies Used

  Technology             Purpose
  ---------------------- --------------------------------------------
  Python 3.12            Application development
  Oracle Database 19c    Relational database management
  Oracle SQL Developer   SQL development and database management
  Python `oracledb`      Python-to-Oracle connectivity
  Tkinter                Graphical user interface
  SQL                    Database queries and operations
  `unittest`             Automated application and database testing
  GitHub                 Version control and collaboration

## 4. Project Structure

``` text
-DS-Project-Retailer-DataBase/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
├── docs/
│   ├── project_plan.md
│   ├── ER_Diagram.png
│   └── relational_schema.pdf
├── database/
│   ├── 01_create_tables.sql
│   ├── 02_create_constraints.sql
│   ├── 03_create_indexes.sql
│   ├── 04_insert_sample_data.sql
│   └── 05_test_queries.sql
├── src/
│   ├── main.py
│   ├── database.py
│   ├── gui.py
│   ├── gui_base.py
│   ├── gui_catalog.py
│   ├── gui_dialogs.py
│   ├── gui_insights.py
│   ├── gui_operations.py
│   ├── gui_theme.py
│   ├── gui_widgets.py
│   ├── products.py
│   ├── stores.py
│   ├── inventory.py
│   ├── customers.py
│   ├── sales.py
│   ├── orders.py
│   ├── vendors.py
│   └── reports.py
└── tests/
    ├── test_database.py
    ├── test_inventory.py
    ├── test_sales.py
    ├── test_gui.py
    └── test_concurrency.py
```

*Note: The structure above identifies the main project files. Check the
repository for the complete list of modules and documentation files.*

## 5. Database Design

The database contains 15 relational tables:

  Table             Description
  ----------------- -------------------------------------------
  Brands            Stores product brand information
  Product_Types     Stores product categories
  Vendors           Stores vendor contact information
  Stores            Stores retail store information
  Customers         Stores customer information
  Products          Stores product information and prices
  Inventory         Tracks product quantities at each store
  Sales             Stores in-store sales transactions
  Sale_Items        Stores products included in each sale
  Web_Orders        Stores customer online orders
  Web_Order_Items   Stores products included in online orders
  Reorders          Stores inventory reorder information
  Reorder_Items     Stores products included in reorders
  Shipments         Tracks shipments associated with reorders
  Shipment_Items    Stores products included in shipments

The database uses primary keys, foreign keys, composite keys, unique
constraints, and check constraints to help maintain data integrity.

## 6. Application Features

The Python application provides the following functionality.

### Product Management

-   Add, view, update, and delete products.
-   Search for products.

### Store Management

-   Add, view, update, and delete stores.
-   Search for stores.

### Inventory Management

-   View and search store inventory.
-   Add, update, and delete inventory records.
-   Update product quantities.

### Customer Management

-   Add, view, update, and delete customers.
-   Search for customers.

### Sales Management

-   Create sales transactions.
-   Add products to sales.
-   View sales records and individual sale details.
-   Search sales by store.
-   Update inventory when products are sold.

### Online Order Management

-   Create and view online orders.
-   View order details.
-   Add products to orders.
-   Update order statuses.
-   Delete orders.

### Vendor Management

-   Add, view, update, and delete vendors.
-   Search vendors.
-   View vendor reorder history.

### Dashboard and Reports

The application includes a dashboard and reports for information such
as:

-   Top products sold by store.
-   Stores ranked by sales revenue.
-   Coca-Cola versus Pepsi sales comparisons.
-   Products purchased with milk.
-   Inventory information.
-   Customer sales history.
-   Online order information.
-   Vendor reorder information.
-   Shipment information.

Available reports can be exported to CSV.

### Graphical Interface

The Tkinter graphical interface includes:

-   Dashboard and navigation between application sections.
-   Searchable and sortable data tables.
-   Forms for adding and editing records.
-   Input validation.
-   Product selection for sales, online orders, and reorders.
-   Reports and charts.

The interface supports the following shortcuts:

-   **F5:** Refresh the current screen.
-   **Ctrl+F:** Move to the search box.
-   **Ctrl+1 through Ctrl+8:** Switch application screens.

## 7. Installation and Setup

### Requirements

Before running the application, install:

-   Python 3.12
-   Oracle Database (the project was developed with Oracle Database 19c)
-   Oracle SQL Developer (recommended for running and managing SQL
    scripts)
-   The Python packages listed in `requirements.txt`

### Step 1: Clone the Repository

``` powershell
git clone https://github.com/tytusclements-cpu/-DS-Project-Retailer-DataBase.git
```

Navigate into the cloned project directory:

``` powershell
cd -DS-Project-Retailer-DataBase
```

### Step 2: Install Python Dependencies

From the project root directory, run:

``` powershell
py -m pip install -r requirements.txt
```

The project uses the `oracledb` Python driver. If it is not included in
`requirements.txt`, install it with:

``` powershell
py -m pip install oracledb
```

### Step 3: Configure the Oracle Database Connection

The application reads its database connection settings from environment
variables. In PowerShell, set the values for your Oracle database:

``` powershell
$env:RETAIL_DB_USER = "retailer_user"
$env:RETAIL_DB_PASSWORD = "YOUR_ORACLE_PASSWORD"
$env:RETAIL_DB_HOST = "localhost"
$env:RETAIL_DB_PORT = "1521"
$env:RETAIL_DB_SERVICE = "RETAILPDB"
```

Replace `YOUR_ORACLE_PASSWORD` with the password for your Oracle
database account. Use the username and service name configured in your
own Oracle installation if they are different.

These environment variables apply only to the current PowerShell
session. If you open a new PowerShell window, set them again.

**Security note:** Do not commit database passwords or other credentials
to GitHub. Keep credentials out of source files and shared project
documentation.

### Step 4: Create and Populate the Database

1.  Start Oracle Database and make sure the listener is running.

2.  Open Oracle SQL Developer.

3.  Connect to the intended Oracle database service using an account
    with permission to create the project tables.

4.  Open and execute the SQL scripts in the following order:

    1.  `database/01_create_tables.sql`
    2.  `database/02_create_constraints.sql`
    3.  `database/03_create_indexes.sql`
    4.  `database/04_insert_sample_data.sql`
    5.  `database/05_test_queries.sql`

The scripts create the database tables, apply constraints and indexes,
insert sample data, and run test queries. Run the scripts in the project
database/schema intended for the application.

### Step 5: Test the Database Connection

From the project root directory, run:

``` powershell
py -c "import sys; sys.path.insert(0, 'src'); from database import test_connection; print(test_connection())"
```

A successful connection should print the Oracle database date and
return:

``` text
True
```

If the connection fails, verify that the database and listener are
running and that the username, password, host, port, and service name
are correct.

### Step 6: Start the Graphical Application

Run:

``` powershell
py src/gui.py
```

The graphical interface provides a dashboard and screens for managing
products, stores, customers, vendors, inventory, sales, online orders,
reorders, and reports.

If the application cannot connect to the database, it may display a
sign-in or connection dialog. Enter the connection details for your
Oracle database.

### Optional: Start the Command-Line Application

The project also includes a command-line application:

``` powershell
py src/main.py
```

## 8. Running Tests

Run all automatically discovered unit tests from the project root
directory:

``` powershell
py -m unittest discover -s tests -v
```

Run individual test modules:

``` powershell
# Database tests
py -m unittest discover -s tests -p "test_database.py" -v

# Inventory tests
py -m unittest discover -s tests -p "test_inventory.py" -v

# Sales tests
py -m unittest discover -s tests -p "test_sales.py" -v

# GUI tests
py -m unittest discover -s tests -p "test_gui.py" -v
```

The database tests require a working Oracle connection and the expected
project tables and sample data. GUI component tests require a working
desktop display; they do not require a database connection unless a test
explicitly uses one.

### Latest Test Results

The latest recorded full test run completed successfully:

``` text
Ran 35 tests in 35.171s

OK
```

All 35 tests passed in that run:

  Test Category      Passed
  ---------------- --------
  Database                5
  GUI components         18
  Inventory               5
  Sales                   7
  **Total**          **35**

These results describe the recorded test run. Results may differ if the
code, database, or test data changes.

## 9. Concurrency Testing

Run the concurrency test separately:

``` powershell
py tests/test_concurrency.py
```

The concurrency test simulates multiple users attempting to purchase the
same product at the same store. It uses Oracle transactions and
row-level locking with `SELECT ... FOR UPDATE` to help prevent multiple
users from purchasing inventory that is no longer available.

**Important:** The current concurrency test can permanently decrease
inventory quantities in the database. Run it against designated test
data or a database where inventory changes are acceptable. Check and
restore the affected inventory quantities manually if necessary.

## 10. Team Responsibilities

  -----------------------------------------------------------------------
  Team Member                         Responsibilities
  ----------------------------------- -----------------------------------
  Tytus Clements                      Database design, SQL scripts,
                                      constraints, indexes, sample data,
                                      reports, and database testing

  Quang Tran                          Python application development,
                                      application interfaces, and
                                      functional testing
  -----------------------------------------------------------------------

Both team members contribute to database integration, project
documentation, testing, and final project review.

## 11. Project Deliverables

The project deliverables include:

-   Entity-Relationship diagram.
-   Relational database schema.
-   Oracle database creation scripts.
-   Database constraints and indexes.
-   Sample database records.
-   SQL queries and reports.
-   Python application source code.
-   Database and application tests.
-   Project documentation and setup instructions.

## 12. Conclusion

The Retailer Database Management System demonstrates how a relational
database can support the operations of a retail business.

By combining Oracle Database, SQL, and Python, the project provides a
structured solution for managing products, inventory, customers, sales,
online orders, vendors, reorders, and shipments. It also demonstrates
database integrity, transaction management, SQL reporting, and
concurrency control.

------------------------------------------------------------------------

**Course:** CSC 4710 -- Database Systems\
**Project:** Retailer Database Management System\
**Team Members:** Tytus Clements and Quang Tran
