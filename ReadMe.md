# BudgetBuddie 💰

A comprehensive Flask-based personal budget management application that helps you track expenses, manage income, set budgets, and visualize your financial data through interactive charts.

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Routes](#api-routes)
- [Database Schema](#database-schema)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Core Functionality
- **🔐 User Authentication**: Secure registration and login system with password hashing using Werkzeug Security
- **💰 Expense Tracking**: 
  - Add, edit, and delete expenses with categories
  - Search and filter expenses by title, category, amount, or date
  - View recent expenses at a glance
- **💵 Income Management**: 
  - Track income from multiple sources
  - Edit and delete income records
  - View income distribution by source
- **📊 Budget Management**: 
  - Set monthly budget limits
  - Real-time budget tracking with visual progress indicators
  - Automatic budget warnings at 90% and 100% usage
  - Motivational messages for good budget management

### Data Visualization
- **📈 Interactive Pie Charts**: 
  - Expense distribution by category
  - Income distribution by source
  - Budget utilization (used vs remaining)
  - Financial overview (income vs expenses)
- **🎨 Visual Feedback**: 
  - Color-coded budget warnings
  - Donut charts with center information
  - Professional chart styling with Matplotlib

### User Experience
- **🔍 Advanced Search**: Filter expenses by multiple criteria
- **📅 Date Management**: Track expenses and income with specific dates
- **💡 Smart Alerts**: Context-aware budget warnings across all pages
- **📱 Responsive Design**: Clean and intuitive user interface

## 🖼️ Screenshots

> _Screenshots will be added soon. Stay tuned!_

## 📁 Project Structure

```
BudgetBuddie/
├── src/
│   ├── app.py                 # Main Flask application with all routes
│   ├── config/
│   │   └── config.py          # Configuration management
│   ├── database/
│   │   ├── budgetbuddie.db    # SQLite database (auto-generated)
│   │   └── schema.sql         # Database schema reference
│   ├── static/
│   │   ├── css/
│   │   │   └── style.css      # Application styles
│   │   └── images/
│   │       ├── logo.png       # Application logo
│   │       └── logo2.png      # Alternative logo
│   └── templates/
│       ├── base.html          # Base template with navigation
│       ├── login.html         # Login page
│       ├── register.html      # Registration page
│       ├── index.html         # Dashboard/home page
│       ├── add_expense.html   # Add expense form
│       ├── view_expense.html  # View and search expenses
│       ├── edit_expense.html  # Edit expense form
│       ├── income.html        # Income management page
│       ├── edit_income.html   # Edit income form
│       └── budget_setting.html # Budget configuration page
├── venv/                      # Virtual environment (not committed)
├── .env                       # Environment variables (create from env.example)
├── env.example                # Environment variables template
├── requirements.txt           # Python dependencies
├── run.bat                    # Quick start script for Windows
└── README.md                  # This file
```

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)
- Git (for cloning the repository)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Tuhin-SnapD/BudgetBuddie.git
   cd BudgetBuddie
   ```

2. **Create a virtual environment**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   # Copy the example environment file
   cp env.example .env
   
   # Edit .env file and update the SECRET_KEY
   # For production, generate a secure secret key:
   # python -c "import secrets; print(secrets.token_hex(16))"
   ```

5. **Initialize the database**
   ```bash
   # The database will be automatically created on first run
   # Or run the application once, which will initialize it
   ```

6. **Run the application**

   **Option 1: Using the batch script (Windows)**
   ```bash
   run.bat
   ```

   **Option 2: Manual start**
   ```bash
   cd src
   python app.py
   ```

7. **Access the application**
   - Open your browser and navigate to `http://localhost:5000`
   - Register a new account or login if you already have one

## ⚙️ Configuration

The application uses environment variables for configuration. Create a `.env` file in the root directory based on `env.example`:

```env
# Flask Configuration
FLASK_DEBUG=True
FLASK_HOST=127.0.0.1
FLASK_PORT=5000

# Security
SECRET_KEY=your-secret-key-here

# Database
DATABASE_URL=sqlite:///database/budgetbuddie.db
```

### Configuration Options

- **FLASK_DEBUG**: Enable/disable debug mode (use `False` in production)
- **FLASK_HOST**: Host address (use `0.0.0.0` to allow external access)
- **FLASK_PORT**: Port number (default: 5000)
- **SECRET_KEY**: Flask secret key for session management (change in production!)
- **DATABASE_URL**: Database connection URL (SQLite for default setup)

## 📖 Usage

### Getting Started

1. **Registration**
   - Navigate to the registration page
   - Enter a valid email address (used as username)
   - Create a password (minimum 6 characters)
   - Confirm your password

2. **Login**
   - Use your registered email and password to log in
   - You'll be redirected to the dashboard upon successful login

3. **Add Income**
   - Navigate to the Income page
   - Enter amount, source, and date
   - Click "Add Income" to save

4. **Add Expenses**
   - Go to the Add Expense page
   - Fill in title, category, amount, and date
   - Your expenses are automatically tracked and categorized

5. **Set Budget**
   - Visit the Budget Settings page
   - Enter your monthly budget amount
   - Monitor your spending with the visual chart
   - Receive automatic warnings when approaching limits

6. **View Analytics**
   - Dashboard shows overview with pie charts
   - View Expenses page shows category-wise breakdown
   - Income page shows source-wise distribution

### Expense Categories

Common expense categories include:
- Food & Dining
- Transportation
- Entertainment
- Shopping
- Bills & Utilities
- Healthcare
- Education
- Other

## 🛣️ API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Home page / Dashboard |
| `/login` | GET, POST | User login |
| `/register` | GET, POST | User registration |
| `/logout` | GET | User logout |
| `/add_expense` | POST | Add new expense |
| `/add_expense_page` | GET | Display add expense form |
| `/view_expense_page` | GET | View all expenses with filters |
| `/edit_expense/<id>` | GET | Display edit expense form |
| `/update_expense/<id>` | POST | Update existing expense |
| `/delete_expense/<id>` | POST | Delete expense |
| `/income_page` | GET | View income page |
| `/add_income` | POST | Add new income |
| `/edit_income_page/<id>` | GET | Display edit income form |
| `/update_income/<id>` | POST | Update existing income |
| `/delete_income/<id>` | POST | Delete income |
| `/budget_setting` | GET, POST | Budget settings page |

## 🗄️ Database Schema

The application uses SQLite database with the following tables:

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### Expenses Table
```sql
CREATE TABLE expenses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    title VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
)
```

### Income Table
```sql
CREATE TABLE income (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    source VARCHAR(255) NOT NULL,
    date DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
)
```

### Budgets Table
```sql
CREATE TABLE budgets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    budget_amount DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id)
)
```

## 🛠️ Technologies Used

### Backend
- **Flask 3.1.0**: Python web framework
- **SQLite**: Lightweight database for data persistence
- **Werkzeug**: Password hashing and security utilities
- **Python-dotenv**: Environment variable management

### Frontend
- **HTML5**: Markup language
- **CSS3**: Styling
- **JavaScript**: Client-side interactivity
- **Jinja2**: Template engine (comes with Flask)

### Data Visualization
- **Matplotlib 3.10.1**: Chart generation library
- **NumPy 2.2.5**: Numerical computing support

### Development Tools
- **Python 3.11+**: Programming language
- **Git**: Version control

## 🤝 Contributing

We welcome contributions!💖 Here's how you can help:

### Contributors

- **[Tuhin-SnapD](https://github.com/Tuhin-SnapD)** - Project Owner
- **[Ayushi-Rahane](https://github.com/Ayushi-Rahane)** - Contributor

### How to Contribute

1. **Fork the repository**
   ```bash
   # Click the Fork button on GitHub
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Write clean, documented code
   - Follow existing code style
   - Test your changes thoroughly

4. **Commit your changes**
   ```bash
   git commit -m "Add: Description of your feature"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your branch and describe your changes

### Contribution Guidelines

- Write meaningful commit messages
- Add comments for complex logic
- Ensure code follows PEP 8 style guide
- Test all new features before submitting
- Update documentation if needed
- Be respectful and constructive in discussions

## 🐛 Troubleshooting

### Common Issues

**Issue: Database not found**
- Solution: The database will be auto-created on first run. Ensure the `src/database/` directory exists and has write permissions.

**Issue: Import errors**
- Solution: Make sure you've activated your virtual environment and installed all dependencies with `pip install -r requirements.txt`.

**Issue: Port already in use**
- Solution: Change the `FLASK_PORT` in your `.env` file to a different port (e.g., 5001).

**Issue: Charts not displaying**
- Solution: Ensure Matplotlib backend is correctly configured. The app uses `Agg` backend which doesn't require a display.

**Issue: Session not persisting**
- Solution: Check that `SECRET_KEY` is set in your `.env` file and ensure cookies are enabled in your browser.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Tuhin-SnapD**
- GitHub: [@Tuhin-SnapD](https://github.com/Tuhin-SnapD)

## 🙏 Acknowledgments

- Flask community for excellent documentation
- Matplotlib for powerful visualization capabilities
- All contributors who help improve this project

## 📞 Support

If you encounter any issues or have questions:
- Open an issue on [GitHub Issues](https://github.com/Tuhin-SnapD/BudgetBuddie/issues)
- Check existing issues for solutions

---

⭐ **Star this repository if you find it helpful!** ⭐
