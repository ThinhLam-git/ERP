# ERP Project - Group 03 (22521408)

## Project Overview
This project is a custom module for the Odoo ERP system, developed to provide reporting and statistical features for sales orders and inventory management. This is a product of the ERP course in semester 6, implemented by Group 03.

## Team Information
- **Main Student ID**: 22521408
- **Group Name**: Group 03
- **Main Developer**: LamTuanThinh22521408

## Project Content

### 📁 Directory Structure
```
22521408_Nhom03/
├── 22521408_Nhom03_BaoCaoDoAn.pdf                    # Project Report
├── 22521408_Nhom03_DanhSachThanhVien_PhanCongCongViec.xlsx  # Member List & Task Assignment
├── 22521408_Nhom03_LinkVideoCaseStudySAPTrenOdoo.txt # Case Study Video Link
├── 22521408_Nhom03_TieuChiLapTrinh.docx             # Programming Criteria
└── 22521408_Nhom03_SourceCodeModule/                # Odoo Module Source Code
    ├── __manifest__.py
    ├── models/
    ├── views/
    ├── security/
    └── static/
```

### 🎯 Project Objectives
Develop an Odoo module that provides:
1. **Sales Order Statistics** - Detailed analysis and reporting of sales orders
2. **Inventory Reports** - Tracking and managing inventory

### 🚀 Main Features

#### 1. Module "Sales Order - Inventory Reports v2"
- **Version**: 2.13
- **Category**: Reporting
- **License**: LGPL-3

#### 2. Sales Order Statistics Screen
- View and analyze sales orders with various filters:
  - ✅ Order status (draft, sent, sale, done, cancel)
  - ✅ Time period
  - ✅ Products and product categories
  - ✅ Customers and cities
  - ✅ Sales representatives and teams
- Display visual statistical charts
- Detailed reports with information:
  - Order information (code, date, status)
  - Customer and location information
  - Product details (name, quantity, unit price, subtotal)
  - Total order value

#### 3. Inventory Report Screen
- Track remaining product quantities in warehouse
- Provide overview of inventory status
- Support warehouse management

### 🛠️ Technologies Used
- **Platform**: Odoo ERP
- **Language**: Python, XML
- **Database**: PostgreSQL (via Odoo ORM)
- **Framework**: Odoo Framework v13+

### 📋 System Requirements
This module depends on the following Odoo modules:
- `sale_management` - Sales management
- `stock` - Inventory management
- `board` - Dashboard
- `uom` - Unit of measure

### 📥 Installation and Deployment

#### 1. Environment Requirements
- Odoo Server (version 13.0 or higher)
- Python 3.7+
- PostgreSQL database

#### 2. Module Installation
1. Copy the `22521408_Nhom03_SourceCodeModule` folder to your Odoo addons directory
2. Restart Odoo server with `--update=all` or update the apps list
3. Go to Apps menu, search for "Sales Order - Inventory Reports"
4. Click Install to install the module

#### 3. Usage
After successful installation:
1. Go to "Custom Reports v2" menu
2. Select "Sale Order Statistics" to view sales order statistics
3. Select "Inventory Reports" to view inventory reports

### 🏗️ Module Architecture

#### Models
- `sale.order.custom.report.line` - Custom report model for sales orders
  - Uses database view for optimized performance
  - Combines data from sale_order, sale_order_line, res_partner, product

#### Views
- `sale_order_statistics_views.xml` - Sales order statistics interface
- `inventory_report_views.xml` - Inventory report interface
- `report_menus.xml` - Navigation menu

#### Security
- `ir.model.access.csv` - Access permissions for models

### 📈 Key Features
1. **High Performance** - Uses database views for fast queries
2. **User-Friendly Interface** - Perfect integration with Odoo UI
3. **Detailed Reports** - Provides comprehensive information for analysis
4. **Extensible** - Easy to customize and add new features

### 🔧 Customization
The module is designed to be easily extensible:
- Add new fields to the `sale.order.custom.report.line` model
- Customize views according to specific requirements
- Integrate with other Odoo modules

### 📝 Documentation
- **Project Report**: `22521408_Nhom03_BaoCaoDoAn.pdf`
- **Programming Criteria**: `22521408_Nhom03_TieuChiLapTrinh.docx`

### 🤝 Contributing
This project was developed for educational purposes. All contributions and feedback are welcome.

---
*This project was carried out within the framework of the ERP course, with the goal of learning and applying concepts about enterprise resource planning systems through developing custom modules on the Odoo platform.*
