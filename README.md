ErrTrack

A web-based employee error tracking and performance management system built with Python, FastAPI and PostgreSQL.

ErrTrack was developed to centralize employee error records, provide performance insights and simplify the management of operational data through a modern web interface.

Features
🔐 User authentication with JWT
👥 Employee management
📝 Error registration and tracking
📊 Performance dashboard
📈 Error severity and trend analysis
🔎 Employee-specific error history
👤 Role-based administrator management
🗑️ Employee and error management
📤 JSON data export
🌙 Dark/light interface
📱 Responsive front-end
Tech Stack
Backend
Python
FastAPI
PostgreSQL
Pydantic
JWT
bcrypt
psycopg2
python-dotenv
Frontend
HTML5
CSS3
JavaScript
Chart.js
Architecture

The application follows a simple client-server architecture:

Frontend
   │
   ▼
FastAPI REST API
   │
   ▼
PostgreSQL

The frontend communicates with the FastAPI backend through REST endpoints.

Authentication

ErrTrack uses JWT-based authentication stored in HTTP cookies.

The application also supports different administrator roles, including:

superadmin
admin_full
admin

Each role has different permissions for managing administrator accounts.

Main API Features
Authentication
POST /login
POST /logout
GET  /me
POST /setup
Employees
POST   /funcionarios
GET    /funcionarios
GET    /funcionarios/{nome}
PUT    /funcionarios/{nome}
DELETE /funcionarios/{nome}
Errors
POST   /erros
GET    /erros
GET    /erros/{nome}
DELETE /erros/{erro_id}
Administrators
GET    /admins
POST   /admins
DELETE /admins/{usuario}
Running Locally
1. Clone the repository
git clone https://github.com/YOUR_USERNAME/errtrack.git
cd errtrack
2. Create a virtual environment

Windows:

python -m venv venv
venv\Scripts\activate

Linux/macOS:

python3 -m venv venv
source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Configure environment variables

Create a .env file:

DATABASE_URL=your_postgresql_connection_string
SECRET_KEY=your_secret_key
ALLOWED_ORIGINS=http://localhost:8000

Do not commit the .env file.

5. Start the application
uvicorn main:app --reload

The application will be available at:

http://localhost:8000
What I Practiced

This project allowed me to practice:

REST API development
Backend architecture
Authentication and authorization
PostgreSQL database integration
Password hashing
JWT authentication
CRUD operations
Frontend/backend integration
API consumption with JavaScript
Environment variables
Deployment configuration
Data visualization
Project Status

The project is functional and continues to be improved with new features and refinements.

Author

Lucca Schumaher

GitHub: https://github.com/schumaher-lucca