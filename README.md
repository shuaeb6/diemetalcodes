# DieMetal - Metal Die Manufacturing Management System

A specialized Flutter application for managing metal die manufacturing operations, including inventory tracking, production scheduling, quality control, and customer order management for die-casting businesses.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

DieMetal is a comprehensive manufacturing management solution tailored for metal die production facilities. The app streamlines operations from order intake to delivery, managing inventory, production schedules, quality inspections, and customer relationships. Built with Firebase for real-time updates across the production floor.

## ✨ Features

### Production Management
- **Order Tracking**: Manage customer orders from start to finish
- **Production Scheduling**: Schedule die manufacturing jobs
- **Work-in-Progress**: Track jobs through production stages
- **Quality Control**: Record quality inspections and measurements
- **Production History**: Complete production logs

### Inventory Management
- **Raw Material Tracking**: Monitor metal and material stock levels
- **Tool Management**: Track die-making tools and equipment
- **Low Stock Alerts**: Automatic reorder notifications
- **Supplier Management**: Maintain supplier information

### Customer Management
- **Customer Database**: Store customer details and history
- **Order History**: Track all customer orders
- **Quotations**: Generate and manage quotes
- **Invoicing**: Create invoices and track payments

### Quality Assurance
- **Inspection Checklists**: Digital quality check forms
- **Defect Tracking**: Log and monitor defects
- **Measurement Records**: Store dimensional data
- **Quality Reports**: Generate QA reports

### Analytics & Reporting
- **Production Metrics**: Track efficiency and output
- **Revenue Analytics**: Sales and profit analysis
- **Inventory Reports**: Stock level reporting
- **Custom Dashboards**: Visualize key metrics

## 🛠 Tech Stack

- **Framework**: Flutter
- **State Management**: Provider & Riverpod
- **Backend**: Firebase (Firestore, Storage, Auth)
- **UI**: Material Design, Custom widgets
- **Charts**: Syncfusion Flutter Charts
- **File Storage**: Firebase Storage

## 🏗 Architecture

```
lib/
├── models/
│   ├── die_order.dart
│   ├── inventory_item.dart
│   └── quality_check.dart
├── screens/
│   ├── dashboard/
│   ├── orders/
│   ├── production/
│   ├── inventory/
│   └── customers/
├── services/
│   ├── firebase_service.dart
│   └── production_service.dart
└── widgets/
    └── custom_components.dart
```

## 👨‍💻 My Role & Contributions

**Position**: Lead Developer & Industry Consultant

- Designed manufacturing-specific workflow system
- Built real-time production tracking
- Created inventory management module
- Developed quality control checklists
- Implemented Firebase backend infrastructure

## 🚀 Getting Started

```bash
git clone https://github.com/yourusername/diemetal.git
cd diemetal
flutter pub get
# Configure Firebase
flutter run
```

## 📦 Key Dependencies

- Firebase suite (Auth, Firestore, Storage)
- Provider & Riverpod
- Syncfusion Charts
- Google Fonts

## 📄 License

Apache License 2.0

**Developer**: Shoeb

---

Built with ❤️ for Manufacturing Excellence
