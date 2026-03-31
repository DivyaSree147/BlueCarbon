# Component & Page Documentation

## Reusable Components (`src/components/`)

### Navbar.jsx
Shows user info (name, role) and logout button. Sticky at top of app.

**Props:** None (uses context)
**Features:** 
- Displays logged-in user info
- Logout functionality
- Responsive layout

### Sidebar.jsx
Navigation sidebar for Admin and Cultivator roles. Collapses on mobile.

**Props:** None (uses context)
**Features:**
- Role-based navigation links
- Mobile hamburger menu
- Smooth transitions
- Active link highlighting

### Card.jsx
Reusable stat card component with icon and trend indicator.

**Props:**
- `title` (string): Card title
- `value` (string/number): Main stat value
- `icon` (React component): Icon from lucide-react
- `color` (string): 'emerald', 'blue', 'purple', 'red', 'yellow'
- `subtitle` (string, optional): Additional text
- `trend` (object, optional): `{ positive, value, label }`

**Example:**
```jsx
<Card
  title="Total Credits"
  value={1200}
  icon={Award}
  color="emerald"
  subtitle="From verified projects"
/>
```

### StatusBadge.jsx
Displays project status with color coding.

**Props:**
- `status` (string): 'Verified', 'Pending', or 'Rejected'

**Colors:**
- Verified: Green ✓
- Pending: Yellow ○
- Rejected: Red ✕

### Table.jsx
Reusable table component for displaying data.

**Props:**
- `columns` (array): Column headers
- `data` (array): Table data rows
- `renderRow` (function): Function returning table cells
- `onRowClick` (function, optional): Click handler

**Example:**
```jsx
<Table
  columns={['Name', 'Status']}
  data={projects}
  renderRow={(project) => (
    <>
      <td>{project.name}</td>
      <td><StatusBadge status={project.status} /></td>
    </>
  )}
/>
```

### Toast.jsx
Notification popup for user feedback.

**Props:**
- `message` (string): Notification text
- `type` (string): 'success', 'error', 'warning', 'info'
- `duration` (number): Display time in ms (default: 3000)
- `onClose` (function): Close callback

### ProtectedRoute.jsx
Wrapper component for role-based protected routes.

**Props:**
- `element` (React component): Component to render
- `allowedRoles` (array): ['viewer', 'cultivator', 'admin']

**Features:**
- Shows loading state
- Redirects to login if not authenticated
- Redirects to appropriate role dashboard if unauthorized

---

## Authentication Pages (`src/pages/auth/`)

### Login.jsx
User login interface with email, password, and role selection.

**Features:**
- Pre-filled demo credentials
- Role dropdown selector
- Email validation
- Password field
- Toast notifications
- Auto-redirect on successful login
- Signup link

**Demo Data:**
- Email: demo@example.com
- Password: password123

### Signup.jsx
New account creation page.

**Features:**
- Name input
- Email validation
- Password validation (min 6 chars)
- Role selection
- Redirect to login link
- Form validation feedback

---

## Viewer Module (`src/pages/viewer/`)

### ViewerDashboard.jsx
Main dashboard showing verified projects.

**Stats Cards:**
- Total Projects
- Carbon Sequestered (estimated)
- Total Credits

**Features:**
- Project search bar (searches name, org, location)
- Real-time filtering
- Project table with full details
- Info box about blue carbon
- Status badges (Green = Verified)

**Data Source:** `projectsData` from data.js (5 verified projects)

---

## Cultivator Module (`src/pages/cultivator/`)

### CultivatorDashboard.jsx
Cultivator overview page.

**Stats Cards:**
- Total Credits (from verified projects)
- Active Projects (Verified + Pending)
- Pending Requests

**Features:**
- Recent projects table
- Quick action cards
- Personal statistics
- Project verification rate

### CultivatorAnalytics.jsx
Analytics and reporting page with charts.

**Charts:**
- **Line Chart**: Monthly credits trend
- **Bar Chart**: Project status distribution

**Metrics:**
- Total credits earned
- Average credits per project
- Projects by status (Verified/Pending/Rejected)

**Libraries:** Recharts for visualization

### CultivatorUpload.jsx
Project submission form with file uploads.

**Form Fields:**
- Project Name (required)
- Description (required)
- Location (required)
- Area in hectares (required, auto-calculates credits)
- Image uploads (multiple files)
- MRV Report upload (PDF)

**Features:**
- Automatic credit calculation (4 credits per hectare)
- File preview
- File removal
- Form validation
- Status simulation (creates "Pending" project)
- Stores in localStorage

### CultivatorProjectHistory.jsx
View all submitted projects with blockchain details.

**Features:**
- Table of all projects by user
- Status badges
- Blockchain hash display (clickable copy)
- Modal project details view
- File listings
- Submission date tracking

---

## Admin Module (`src/pages/admin/`)

### AdminDashboard.jsx
Admin system overview.

**Stat Cards:**
- Total Projects
- Total Credits
- Pending Approvals

**Features:**
- Recent activity feed
- Notification list with timestamps
- Pending submissions table with review buttons
- Verification rate progress bars
- System status monitoring

### AdminSubmissions.jsx
Full project submission review interface.

**Features:**
- Filter tabs (All, Verified, Pending, Rejected)
- Statistics for each status
- Table with all project details
- View Details buttons
- Status counters

### AdminProjectDetails.jsx
Detailed project review and approval page.

**Features:**
- Full project information display
- Status badges
- Approve/Reject buttons (Pending projects only)
- Blockchain hash generation on approval
- Copy blockchain hash functionality
- Form validation before approval
- Side panel for quick actions
- Redirect after approval/rejection

**Blockchain Hash Generation:**
- Format: 0x + 32 random hex characters
- Generated on approval
- Displayed and copyable

### AdminNotifications.jsx
Notification management system.

**Features:**
- All notifications list
- Unread filter
- Mark as read individually
- Mark all as read
- Delete notifications
- Notification center
- Notification type legends
- Timestamps

**Notification Types:**
- Submissions: New projects
- Approvals: Verified projects
- System: General updates

---

## Context API (`src/contexts/`)

### AuthContext.jsx
Global authentication state management.

**Provides:**
- `user`: Current user object
- `login(email, password, role)`: Login function
- `signup(name, email, password, role)`: Signup function
- `logout()`: Logout function
- `loading`: Loading state

**User Object:**
```javascript
{
  id: string,
  email: string,
  name: string,
  role: 'viewer' | 'cultivator' | 'admin',
  loginTime: Date
}
```

**Storage:** localStorage with key 'user'

---

## Data Management (`src/data/data.js`)

### Dummy Data Sets

**projectsData** (5 items)
- Verified projects for viewers

**pendingProjectsData** (3 items)
- Pending projects for admin review

**cultivatorProjectsData** (3 items)
- Cultivator's own projects

**monthlyCreditsData** (6 items)
- Chart data for analytics

**adminNotifications** (3 items)
- Notification feed

### Helper Functions

**getDashboardStats(role)**
- Returns role-specific statistics
- Parameters: 'viewer', 'cultivator', 'admin'

**addProjectToHistory(project)**
- Adds new project to localStorage
- Auto-generates ID
- Sets status to 'Pending'
- Generates blockchain hash

**updateProjectStatus(projectId, newStatus)**
- Updates project status
- Generates blockchain hash on 'Verified'
- Updates localStorage

**generateFakeHash()**
- Creates random SHA-256 like hash
- Format: 0x + 32 hex characters

**initializeProjectData()**
- Loads or initializes project history

---

## Styling Architecture

### Tailwind Classes Used

**Backgrounds:**
- `bg-slate-900`, `bg-slate-800`, `bg-slate-700`
- `bg-emerald-500`, `bg-emerald-600`

**Text:**
- `text-white`, `text-slate-300`, `text-slate-400`
- `text-emerald-400`, `text-red-400`, `text-yellow-400`

**Spacing:**
- `px-6`, `py-3`, `p-6`
- `gap-3`, `gap-6`

**Custom Classes:**
- `.glass`: Glassmorphic card effect
- `.hover-lift`: Hover animation
- `.btn-primary`, `.btn-secondary`, `.btn-danger`
- `.animate-fade-in`, `.animate-slide-in`

### Custom Animations

**fadeIn**: Fade in with slide up
**slideIn**: Slide in from left with fade

### Responsive Breakpoints

- Mobile: default
- Tablet: `md:`
- Desktop: `lg:`

---

## Routing Structure

```
/login            → Login page
/signup           → Signup page
/viewer/dashboard → Viewer dashboard
/cultivator/dashboard     → Cultivator dashboard
/cultivator/analytics     → Analytics page
/cultivator/upload        → Project upload
/cultivator/history       → Project history
/admin/dashboard          → Admin dashboard
/admin/submissions        → Project submissions
/admin/project/:projectId → Project details
/admin/notifications      → Notifications
```

All routes except /login and /signup are protected based on user role.

---

## Component Props Summary

| Component | Required Props | Optional Props |
|-----------|---|---|
| Card | title, value, color | icon, subtitle, trend |
| Table | columns, data, renderRow | onRowClick |
| StatusBadge | status | - |
| Toast | message, type | duration, onClose |
| ProtectedRoute | element, allowedRoles | - |

---

## Development Tips

1. **Adding New Features**: Check the page structure for patterns
2. **Modifying Styles**: Update `tailwind.config.js` for new colors
3. **Adding Icons**: Import from lucide-react
4. **Local Storage**: Check `data.js` for schema
5. **Charts**: Use Recharts with provided examples
6. **Forms**: Use native inputs with custom Tailwind styling

---

This documentation covers all major components and their usage patterns. Refer to individual component files for additional details and inline comments.
