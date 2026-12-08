# Smart Farmer System

## About the Project

Smart Farmer System is a web-based application developed to simplify farming-related activities and connect farmers with consumers. It provides a centralized platform for managing farmers, land details, crops, consumers, orders, sales, soil testing records, and market information.

The system also includes APMC (Agricultural Produce Market Committee) and market-related features to support access to agricultural market information and crop prices.

## Technologies Used

- **Python** – Backend programming
- **Flask** – Web application framework
- **MySQL** – Database management
- **HTML** – Frontend structure
- **CSS** – Frontend styling
- **JavaScript** – Frontend functionality

## Features

### 1. Farmer Management
- Register and manage farmer details.
- Maintain farmer-related information.

### 2. Land Management
- Store and manage farmer land information.

### 3. Crop Management
- Add and manage crop details.
- Maintain crop prices, quantities, and seasons.

### 4. Consumer Management
- Register and manage consumer details.

### 5. Farmer and Crop Listing
- View available crops and farmer information.

### 6. Order Management
- Place and manage crop orders.
- Maintain order information.

### 7. Order Tracking
- View order details and order status.

### 8. Price Comparison
- Compare prices of available crops.

### 9. Sales Management
- Record and manage sales information.

### 10. Sales Analytics
- View sales summaries.
- Analyze crop-wise sales information.

### 11. Soil Testing Records
- Store and view soil pH test records.

### 12. Farmer Reviews
- Submit and view reviews for farmers.

### 13. APMC and Market Management
- Access APMC-related market features.
- Manage APMC information through the admin interface.
- View agricultural market prices through the market prices page.

### 14. Admin Management
- Admin registration and login pages.
- Admin dashboard for managing APMC-related information.

### 15. Dashboards
- Separate dashboards for farmers and consumers.
- Admin dashboard for administrative activities.

## Project Structure

```text
smart_farming_system/
│
├── models/
│
├── static/
│   └── style.css
│
├── templates/
│   ├── admin_apmc.html
│   ├── admin_dashboard.html
│   ├── admin_login.html
│   ├── admin_register.html
│   ├── apmc_market_prices.html
│   ├── consumer.html
│   ├── consumer_dashboard.html
│   ├── crop.html
│   ├── farmer.html
│   ├── farmer_reviews.html
│   ├── farmers_crops.html
│   ├── farmers_dashboard.html
│   ├── index.html
│   ├── land.html
│   ├── order_tracking.html
│   ├── orders.html
│   ├── price_comparison.html
│   ├── reviews.html
│   ├── sales.html
│   ├── sales_analytics.html
│   ├── soil_test.html
│   └── view.html
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Bhagya002006/Smart_Farmer_System.git
```

### 2. Open the Project Folder

```bash
cd Smart_Farmer_System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure MySQL

- Make sure MySQL Server is running.
- Create and configure the required database.

Database name used in the project:

```text
smart_farmer_system
```

Configure the database connection settings in `app.py` according to your local MySQL setup.

### 7. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## Project Purpose

The purpose of this project is to provide a user-friendly platform for managing farming activities, maintaining agricultural records, handling crop orders, tracking sales, comparing crop prices, and accessing APMC and market-related information.

It aims to make farming-related information and management activities more accessible through a web-based application.

## Author

**Bhagyashree Jamadar**

GitHub: [Bhagya002006](https://github.com/Bhagya002006)
