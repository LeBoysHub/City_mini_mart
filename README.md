# 🏪 City Mini Mart

A comprehensive e-commerce platform for local mini marts, enabling shop owners to manage their inventory and customers to browse and purchase products online. Built with a modern React frontend and robust Flask backend.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### 👤 User Management
- **Dual Role System**: Separate interfaces for customers and shop administrators
- **Secure Authentication**: JWT-based login and registration
- **Profile Management**: Update user information and preferences
- **Address Management**: Multiple delivery addresses with default selection

### 🏪 Shop Management
- **Shop Creation**: Admins can create and manage their own shops
- **City-Based Shops**: Location-aware shop discovery
- **One Shop Per Admin**: Clean ownership model

### 📦 Product Management
- **Comprehensive Product Catalog**: Add, update, and delete products
- **Rich Product Details**: Images, categories, pricing, discounts, and descriptions
- **Inventory Tracking**: Real-time quantity management
- **Featured Products**: Highlight special items
- **Category Organization**: Organized product browsing

### 🛒 Shopping Experience
- **Intuitive Cart System**: Add, remove, and modify cart items
- **Product Discovery**: Browse by category, featured items, and offers
- **Search and Filter**: Find products easily
- **Responsive Design**: Optimized for mobile and desktop

### 📋 Order Management
- **Seamless Ordering**: Place orders with multiple items
- **Order Tracking**: Real-time status updates
- **Payment Options**: Cash on Delivery (COD) and online payments
- **Order History**: Complete purchase history for customers

### 📊 Analytics Dashboard
- **Sales Analytics**: Revenue tracking and trends
- **Order Insights**: Status distribution and metrics
- **Customer Analytics**: Active customer counts
- **Top Products**: Best-selling items analysis
- **Revenue Charts**: Visual data representation

### 🔒 Security & Performance
- **Role-Based Access Control**: Secure API endpoints
- **Data Validation**: Comprehensive input validation
- **Error Handling**: Graceful error management
- **CORS Support**: Cross-origin request handling

## 🛠 Tech Stack

### Backend
- **Framework**: Flask (Python)
- **Database**: MySQL with SQLAlchemy ORM
- **Authentication**: Flask-JWT-Extended
- **CORS**: Flask-CORS
- **Password Hashing**: Werkzeug Security
- **Environment Management**: python-dotenv

### Frontend
- **Framework**: React 18 with Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **Animations**: Framer Motion
- **Charts**: React Chart.js 2
- **Icons**: Lucide React (implied from components)

### Development Tools
- **Build Tool**: Vite
- **Linting**: ESLint
- **Code Formatting**: Prettier (configured)
- **Package Management**: npm (frontend), pip (backend)

## 🏗 Architecture

### Backend Architecture
```
backend/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── migrate_db.py         # Database migration scripts
├── update_db.py          # Database update utilities
├── update_schema.py      # Schema management
└── __pycache__/          # Python cache files
```

### Frontend Architecture
```
frontend/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── layout/        # Layout components (Header, Footer, Sidebar)
│   │   └── ...            # Feature-specific components
│   ├── pages/             # Page components
│   ├── layouts/           # Layout wrappers
│   ├── services/          # API service layer
│   ├── utils/             # Utility functions
│   └── styles/            # Custom styles
├── public/                # Static assets
└── package.json           # Node dependencies
```

### Database Schema
- **Users**: Customer and admin accounts
- **Shops**: Shop information and ownership
- **Products**: Product catalog with inventory
- **Addresses**: Delivery address management
- **Orders**: Order tracking and management
- **Order Items**: Individual order line items

## 🚀 Installation

### Prerequisites
- Python 3.8+
- Node.js 16+
- MySQL Server
- Git

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CIty_Mini_mart
   ```

2. **Navigate to backend directory**
   ```bash
   cd backend
   ```

3. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**
   Create a `.env` file in the backend directory:
   ```env
   SECRET_KEY=your-super-secret-key
   DATABASE_URL=mysql+pymysql://username:password@localhost:3306/mini_mart_db
   JWT_SECRET_KEY=your-jwt-secret-key
   ```

6. **Set up MySQL database**
   ```sql
   CREATE DATABASE mini_mart_db;
   ```

7. **Run database migrations**
   ```bash
   python migrate_db.py
   ```

8. **Start the backend server**
   ```bash
   python app.py
   ```
   The server will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd ../frontend
   ```

2. **Install Node dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

## 📖 Usage

### For Customers
1. **Register/Login**: Create an account or sign in
2. **Browse Products**: Explore featured items, categories, and offers
3. **Add to Cart**: Select products and quantities
4. **Manage Addresses**: Add delivery addresses
5. **Place Orders**: Complete checkout with payment options
6. **Track Orders**: Monitor order status and history

### For Shop Administrators
1. **Create Shop**: Set up your mini mart
2. **Manage Products**: Add, edit, and remove inventory
3. **Handle Orders**: Process and update order status
4. **View Analytics**: Monitor sales and performance
5. **Customer Insights**: Track customer behavior

## 📚 API Documentation

Comprehensive API documentation is available in [API_DOCUMENTATION.md](API_DOCUMENTATION.md), including:

- Authentication endpoints
- Product management
- Order processing
- Analytics data
- Error handling
- Request/response examples

**Base URL**: `http://localhost:5000/api`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PEP 8 for Python code
- Use ESLint rules for JavaScript/React
- Write descriptive commit messages
- Test API endpoints thoroughly
- Maintain responsive design principles

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with modern web technologies
- Designed for local mini mart businesses
- Focus on user experience and performance
- Scalable architecture for future enhancements

---

**Note**: This application is designed for educational and commercial use. Ensure proper security measures when deploying to production environments.
