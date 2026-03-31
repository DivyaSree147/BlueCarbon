# Blue Carbon MRV System - Frontend Application

A comprehensive React-based dashboard for managing blockchain-tracked blue carbon projects. This application provides role-based access for Viewers, Cultivators, and Administrators.

## Features

### 🔐 Authentication
- Login and Signup pages with role selection
- Role-based access control (Viewer, Cultivator, Admin)
- Persistent authentication with localStorage
- Protected routes with automatic redirects

### 👁️ Viewer Dashboard
- View all verified blue carbon projects
- Real-time project statistics:
  - Total Projects
  - Carbon Sequestration Estimates
  - Total Credits Issued
- Advanced search and filtering by:
  - Project Name
  - Organization
  - Location
- Responsive project table with detailed information

### 🌱 Cultivator Module
#### Dashboard
- Overview of personal metrics:
  - Total Credits Earned
  - Active Projects Count
  - Pending Requests
- Recent project history

#### Analytics
- Monthly credit trends visualization
- Project status distribution charts
- Performance metrics and statistics

#### Upload Projects
- Project submission form with:
  - Project details (name, description, location, area)
  - Image uploads (multiple)
  - MRV report submission (PDF)
- Automatic credit calculation based on area
- File preview and management

#### Project History
- Comprehensive list of all submitted projects
- Blockchain hash display for verified projects
- Detailed project view modal
- Copy blockchain hash functionality

### 👨‍💼 Admin Module
#### Dashboard
- System overview with key metrics:
  - Total Projects managed
  - Total Credits issued
  - Pending Approvals count
- Recent activity feed
- System status monitoring
- Verification rate analytics

#### Project Submissions
- Full project review interface
- Filter by status (Verified, Pending, Rejected)
- Statistical breakdown

#### Project Details & Approval
- Detailed project information display
- Approve/Reject project functionality
- Automatic blockchain hash generation on approval
- Blockchain record tracking

#### Notifications
- Real-time notification system
- Mark as read functionality
- Delete notifications
- Filter by read/unread status
- Notification type legends

## Tech Stack

- **React 18** - UI Library with Hooks
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Recharts** - Data visualization (charts and graphs)
- **Lucide React** - Icon library
- **Vite** - Build tool and dev server

## Project Structure

```
src/
├── contexts/
│   └── AuthContext.jsx          # Authentication state management
├── components/
│   ├── Navbar.jsx               # Top navigation bar
│   ├── Sidebar.jsx              # Side navigation (Admin/Cultivator)
│   ├── Card.jsx                 # Reusable stat card component
│   ├── StatusBadge.jsx          # Status indicator component
│   ├── Table.jsx                # Reusable table component
│   ├── Toast.jsx                # Notification toast component
│   ├── ProtectedRoute.jsx       # Route protection wrapper
│   └── index.js                 # Component exports
├── pages/
│   ├── auth/
│   │   ├── Login.jsx            # Login page
│   │   └── Signup.jsx           # Signup page
│   ├── viewer/
│   │   └── ViewerDashboard.jsx  # Viewer dashboard
│   ├── cultivator/
│   │   ├── CultivatorDashboard.jsx
│   │   ├── CultivatorAnalytics.jsx
│   │   ├── CultivatorUpload.jsx
│   │   └── CultivatorProjectHistory.jsx
│   └── admin/
│       ├── AdminDashboard.jsx
│       ├── AdminSubmissions.jsx
│       ├── AdminProjectDetails.jsx
│       └── AdminNotifications.jsx
├── data/
│   └── data.js                  # Dummy data and helper functions
├── App.jsx                      # Main app with routing
├── main.jsx                     # Application entry point
└── index.css                    # Global styles and animations
```

## Configuration Files

- `vite.config.js` - Vite build configuration
- `tailwind.config.js` - Tailwind CSS customization
- `postcss.config.js` - PostCSS plugins
- `package.json` - Dependencies and scripts
- `.gitignore` - Git ignore rules

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Navigate to project directory:**
   ```bash
   cd "c:\Users\ADMIN\OneDrive\Documents\IDE"
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

### Running the Application

**Development mode:**
```bash
npm run dev
```
The application will open at `http://localhost:3000`

**Build for production:**
```bash
npm run build
```

**Preview production build:**
```bash
npm run preview
```

## Demo Credentials

### Login with the following credentials:
- **Email:** demo@example.com
- **Password:** password123
- **Roles:** Viewer, Cultivator, or Admin

Pre-filled credentials are provided for easy testing. You can also create new accounts via the Signup page.

## Key Features Demonstration

### 1. Authentication Flow
- Sign up with any email (format: `@example.com`)
- Login with demo credentials
- Choose role at login
- Automatic redirect to role-based dashboard

### 2. Data Management
- All data stored in localStorage
- Projects added via Upload persist across sessions
- Status changes update in real-time
- Blockchain hashes generated on approval

### 3. Responsive Design
- Mobile-first approach
- Collapsible sidebar on smaller screens
- Touch-friendly UI
- Optimized for desktop, tablet, and mobile

### 4. User Experience
- Smooth animations and transitions
- Glassmorphism design with dark theme
- Loading states for async operations
- Toast notifications for user feedback
- Empty states with helpful messages

## Color Scheme

- **Primary:** Emerald (#10b981) - Actions and accents
- **Dark Background:** Slate (#0f172a)
- **Success:** Emerald (#10b981)
- **Warning:** Yellow (#eab308)
- **Danger:** Red (#ef4444)
- **Info:** Blue (#3b82f6)

## Dummy Data

The application includes pre-populated dummy data for:
- 5 verified projects (Viewer visible)
- 3 pending projects (Admin review)
- 3 cultivator projects (with mixed statuses)
- Monthly credit trends
- Admin notifications

## Development Notes

### Adding New Routes
1. Create page component in appropriate folder
2. Add route in `App.jsx`
3. Wrap with `ProtectedRoute` if needed
4. Add sidebar link in `Sidebar.jsx`

### Adding New Components
1. Create component in `components/` folder
2. Export from `components/index.js`
3. Import and use in pages

### State Management
- Auth state: Context API (AuthContext)
- Form state: useState hooks
- Local persistence: localStorage
- No external state management needed (implementation-ready)

## API Integration Ready

The application is structured to be easily integrated with a backend API:

1. **Auth Endpoints:**
   - POST `/auth/login` - Replace localStorage logic
   - POST `/auth/signup` - Register new users
   - POST `/auth/logout` - Clear sessions

2. **Project Endpoints:**
   - GET `/projects` - Fetch projects
   - POST `/projects` - Create new project
   - PUT `/projects/:id` - Update project
   - DELETE `/projects/:id` - Delete project

3. **Admin Endpoints:**
   - GET `/admin/submissions` - Get pending projects
   - POST `/admin/projects/:id/approve` - Approve project
   - POST `/admin/projects/:id/reject` - Reject project

## Performance Optimizations

- Code splitting with React Router
- Lazy loading components (implementation-ready)
- Memoization for expensive calculations
- Efficient re-renders with proper key usage
- LocalStorage for instant data access

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Troubleshooting

### Port 3000 already in use
Edit `vite.config.js` and change the port:
```javascript
server: {
  port: 3001,
}
```

### Styling not loading
Clear browser cache and hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

### LocalStorage not persisting
Check browser's private/incognito mode settings and cookies

## Future Enhancements

- Real-time notifications with WebSocket
- PDF report generation
- Advanced filtering and sorting
- User profile management
- Blockchain integration
- Payment gateway for carbon credit trading
- Multi-language support
- Dark/Light theme toggle
- 2FA authentication
- Audit logs and activity tracking

## License

This project is provided as-is for demonstration and hackathon purposes.

## Support

For issues or questions, refer to the inline code comments and component documentation throughout the codebase.

---

**Built with ❤️ for the Blue Carbon Initiative**
