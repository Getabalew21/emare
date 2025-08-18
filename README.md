# DBU Student Union Management System

A comprehensive fullstack application for managing Debre Berhan University Student Union operations.

## Features

- **Authentication System**: Secure login for students and administrators
- **Student Dashboard**: Personal dashboard with activities and notifications
- **Admin Panel**: Comprehensive admin controls and analytics
- **Clubs Management**: Create, join, and manage student clubs
- **Elections System**: Conduct secure student elections
- **Complaints System**: Submit and track complaints
- **News & Events**: Latest updates and event management
- **Contact System**: Direct communication with different departments

## Tech Stack

### Frontend
- React 18 with Vite
- Tailwind CSS for styling
- Framer Motion for animations
- React Router for navigation
- React Hot Toast for notifications

### Backend
- Node.js with Express
- MongoDB with Mongoose
- JWT Authentication
- bcryptjs for password hashing
- CORS and security middleware

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd student-union-system
   ```

2. **Install dependencies**
   ```bash
   # Install frontend dependencies
   npm install
   
   # Install backend dependencies
   cd backend
   npm install
   cd ..
   ```

3. **Environment Setup**
   
   Create `.env` in root directory:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```
   
   Create `backend/.env`:
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/student_union_db
   JWT_SECRET=your_super_secret_jwt_key_here_make_it_very_long_and_secure_2024_dbu_student_union
   JWT_EXPIRE=7d
   ADMIN_EMAIL=admin@dbu.edu.et
   ADMIN_PASSWORD=Admin123#
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system.

5. **Run the application**
   ```bash
   # Start both frontend and backend
   npm run start:full
   
   # Or start them separately:
   # Backend (in one terminal)
   npm run backend
   
   # Frontend (in another terminal)
   npm run dev
   ```

## Default Login Credentials

### Admin Login
- **Username**: `admindbu12`
- **Password**: `Admin123#`

### Student Login
- **Username**: `dbu10304058`
- **Password**: `Student123#`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Student login
- `POST /api/auth/admin-login` - Admin login
- `GET /api/auth/profile` - Get user profile

### Main Features
- `/api/users` - User management
- `/api/complaints` - Complaints system
- `/api/clubs` - Clubs management
- `/api/elections` - Elections system
- `/api/posts` - News and events
- `/api/contact` - Contact messages

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── Auth/          # Authentication components
│   │   ├── Dashboard/     # Dashboard components
│   │   ├── Admin/         # Admin panel components
│   │   ├── Layout/        # Layout components
│   │   └── Pages/         # Page components
│   ├── contexts/          # React contexts
│   ├── services/          # API services
│   └── data/              # Static data and utilities
├── backend/
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── middleware/        # Custom middleware
│   └── utils/             # Utility functions
└── public/                # Static assets
```

## Features Overview

### For Students
- Personal dashboard with activities
- Join and manage club memberships
- Participate in elections
- Submit and track complaints
- View latest news and events
- Contact different departments

### For Administrators
- Comprehensive admin dashboard
- User management and analytics
- Club approval and management
- Election creation and management
- Complaint resolution system
- Content management for news/events
- System statistics and reports

## Development

### Adding New Features
1. Create necessary database models in `backend/models/`
2. Add API routes in `backend/routes/`
3. Create frontend components in `src/components/`
4. Update navigation and routing as needed

### Database Schema
The application uses MongoDB with the following main collections:
- Users (students and admins)
- Clubs (student organizations)
- Elections (voting system)
- Complaints (issue tracking)
- Posts (news and events)
- Contacts (messages)

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check connection string in `.env`

2. **CORS Errors**
   - Verify frontend URL is allowed in backend CORS config
   - Check API base URL in frontend

3. **Authentication Issues**
   - Clear localStorage and try again
   - Verify JWT secret is set correctly

4. **Build Errors**
   - Clear node_modules and reinstall dependencies
   - Check for any missing environment variables

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the development team or create an issue in the repository.