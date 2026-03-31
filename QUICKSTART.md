# Quick Start Guide - Blue Carbon MRV System

## 🚀 Getting Started

### The Application is Now Running on http://localhost:3000

The development server is already running. Simply open your browser and navigate to `http://localhost:3000` to see it working.

## 🔐 Demo Login Credentials

**Pre-filled in the login form:**
- Email: `demo@example.com`
- Password: `password123`
- Role: Select from Viewer, Cultivator, or Admin

Just click **Sign In** to login!

## 🎯 What to Try First

### As a **Viewer**:
1. Login as Viewer
2. See the dashboard with all verified projects
3. Try the search functionality to filter projects
4. View project details with carbon credit information

### As a **Cultivator**:
1. Login as Cultivator
2. Check the **Dashboard** to see your stats
3. Go to **Upload Project** to submit a new project:
   - Fill in project details
   - Upload images and reports
   - Submit and track in Project History
4. View **Analytics** to see credit trends and distributions
5. Check **Project History** for all your submissions with blockchain hashes

### As an **Admin**:
1. Login as Admin
2. View the **Dashboard** with system overview
3. Go to **Project Submissions** to review pending projects
4. Click **View Details** on any pending project
5. **Approve** or **Reject** projects:
   - On approval, a blockchain hash is generated
   - Status automatically updates
6. Check **Notifications** for system activity

## 📁 Project Structure Overview

```
src/
├── pages/           # Role-based pages
├── components/      # Reusable UI components
├── contexts/        # Auth context for state
├── data/           # Dummy data & helpers
└── App.jsx         # Main app with routing
```

## 🎨 Design Features

- **Dark Theme with Green Accents**: Modern, professional dashboard
- **Glassmorphism Cards**: Frosted glass effect
- **Smooth Animations**: Fade-in and slide-in effects
- **Responsive Layout**: Works on mobile, tablet, desktop
- **Accessible Components**: Clear status badges and indicators

## ⚙️ Key Features Demonstrated

### Authentication
- Login/Signup with role selection
- Session persistence in localStorage
- Protected routes based on user role
- Automatic redirects to role-appropriate dashboard

### Data Management
- Dummy data pre-loaded for demos
- LocalStorage for persistent data
- Real-time state updates on approval/rejection
- Blockchain hash generation simulation

### UI/UX
- Role-based navigation sidebars
- Status badges with color coding (Green=Verified, Yellow=Pending, Red=Rejected)
- Toast notifications for user feedback
- Loading and empty states
- Responsive design with mobile support

## 🔄 Data Flow

### Viewer Flow:
Login → Dashboard → Search/Filter Projects → View Details

### Cultivator Flow:
Login → Dashboard → Upload Project → Track History → View Analytics

### Admin Flow:
Login → Dashboard → Review Submissions → Approve/Reject → Update Status

## 💾 Data Storage

All data is stored in browser localStorage:
- User authentication: `user`
- Project history: `projectsHistory`
- Admin notifications: `adminNotifications`

Clear browser storage to reset the application to initial state.

## 🧪 Testing Workflows

### Test Project Approval:
1. Login as Cultivator
2. Go to Upload Project
3. Fill in details and submit
4. Login as Admin
5. Go to Project Submissions (check filter)
6. View the pending project details
7. Click Approve to verify it
8. See blockchain hash generated
9. Login as Cultivator - check updated status

### Test Analytics:
1. Login as Cultivator
2. Upload multiple projects (set different areas)
3. Approve some in Admin
4. Go to Analytics to see trends

### Test Search:
1. Login as Viewer
2. Scroll through projects
3. Use search bar to filter by name, organization, or location

## 🖥️ Available Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📊 Dashboard Statistics

Each role shows role-specific metrics:
- **Viewer**: Total Projects, Carbon Captured, Total Credits
- **Cultivator**: Total Credits, Active Projects, Pending Requests
- **Admin**: Total Projects, Total Credits, Pending Approvals

## 🎓 Learning Points

This application demonstrates:
1. **React Patterns**: Hooks, Context API, Custom Components
2. **Routing**: Role-based route protection with React Router
3. **State Management**: useState, useEffect, localStorage integration
4. **UI/UX**: Responsive design, animations, glassmorphic components
5. **Data Visualization**: Charts with Recharts
6. **Styling**: Tailwind CSS utilities with custom configurations

## 🐛 Troubleshooting

**Port 3000 in use?**
- The vite config will try port 3001, 3002, etc. automatically

**Styles not loading?**
- Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)

**Data not persisting?**
- Check if localStorage is enabled in browser
- Not available in private/incognito mode

**Icons not showing?**
- From lucide-react: Icons should render by the time you see this

## 📚 File Locations

- **Auth Pages**: `/src/pages/auth/`
- **Viewer Pages**: `/src/pages/viewer/`
- **Cultivator Pages**: `/src/pages/cultivator/`
- **Admin Pages**: `/src/pages/admin/`
- **Shared Components**: `/src/components/`
- **Dummy Data**: `/src/data/data.js`
- **Styles**: `/src/index.css` + `tailwind.config.js`

## 🚀 Next Steps

1. **Explore the UI**: Navigate through all sections
2. **Try the Interactive Features**: Upload projects, approve submissions
3. **Check the Code**: Open files to understand React patterns
4. **Modify Components**: Change colors, add fields, extend functionality
5. **Deploy**: Build and deploy to Vercel, Netlify, or your hosting

## 📞 Support

Refer to the inline comments in the source code and the main README.md for comprehensive documentation.

---

**Happy exploring! 🌍💚**
