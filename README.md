# LuxuryStay Hospitality - MERN Hotel Management System

A comprehensive Hotel Management System (HMS) built with the MERN stack (MongoDB, Express.js, React, Node.js) to streamline hotel operations, enhance guest experiences, and provide insightful management analytics.

## Features

- **User Management**: Role-based access control for Admin, Manager, Receptionist, Housekeeping, Maintenance, and Guest roles
- **Room Management**: Inventory tracking, availability management, and real-time status updates
- **Reservation System**: Online booking, check-in/check-out processes, and room allocation
- **Billing & Invoicing**: Automated bill generation based on room rates and additional services
- **Housekeeping Management**: Task scheduling, completion tracking, and maintenance reporting
- **Guest Services**: Feedback system, service requests, and additional amenities booking
- **Analytics & Reporting**: Occupancy reports, revenue analytics, and performance metrics
- **System Administration**: Configuration management and notification system

## Technologies Used

### Backend
- Node.js (v18+)
- Express.js
- MongoDB with Mongoose ODM
- JSON Web Tokens (JWT) for authentication
-bcryptjs for password hashing
- Multer for file uploads
- Nodemailer for email functionality

### Frontend
- React v18+
- Vite as build tool
- Tailwind CSS for styling
- React Router DOM v6+ for routing
- Axios for API requests
- Recharts for data visualization
- Lucide React for icons

## Prerequisites

- Node.js (v18 or higher)
- MongoDB (local installation or cloud service like MongoDB Atlas)
- npm or yarn package manager
- Git

## Installation & Setup

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   cp .env.example .env
   ```

4. Configure the `.env` file with your settings.

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   cp .env.example .env
   ```

## Environment Variables

### Backend (.env in backend/ directory)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/luxurystay
JWT_SECRET=your_jwt_secret_here
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_password
```

### Frontend (.env in frontend/ directory)
```
VITE_API_URL=http://localhost:5000
```

## Running the Application

### Start the Backend

1. Open a terminal in the backend directory:
   ```bash
   cd backend
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

The backend server will start on `http://localhost:5000`

### Start the Frontend

1. Open a new terminal in the frontend directory:
   ```bash
   cd frontend
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

The frontend application will be available at `http://localhost:5173` (Vite default port)

## Project Structure

```
LuxuryStay_Hospitality/
├── backend/                     # Node.js/Express backend
│   ├── controllers/            # Route controllers
│   ├── models/                 # MongoDB models
│   ├── routes/                 # API routes
│   ├── middleware/             # Custom middleware
│   ├── config/                 # Configuration files
│   └── ...                     # Other backend files
├── frontend/                   # React frontend
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Page components
│   │   ├── contexts/           # React contexts
│   │   ├── services/           # API services
│   │   └── utils/              # Utility functions
│   ├── public/                 # Static assets
│   └── ...                     # Other frontend files
├── documentation/              # Project documentation
└── README.md                  # This file
```

## API Endpoints

The backend provides RESTful API endpoints organized by functionality:

- `/api/auth` - Authentication (login, register, profile)
- `/api/users` - User management
- `/api/rooms` - Room operations
- `/api/reservations` - Booking management
- `/api/billing` - Invoicing and payments
- `/api/housekeeping` - Housekeeping tasks
- `/api/maintenance` - Maintenance requests
- `/api/feedback` - Guest feedback
- `/api/analytics` - Reports and analytics
- `/api/services` - Additional services
- `/api/config` - System configuration

## Support

For support or questions about the project, please refer to the individual READMEs in the `backend/` and `frontend/` directories or open an issue in the repository.
