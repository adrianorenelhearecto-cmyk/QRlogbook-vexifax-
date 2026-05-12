# VEXIFAX - Employee Attendance & Time Tracking System

A modern, user-friendly web application for managing employee attendance with QR code integration, real-time location tracking, and comprehensive analytics.

## Features

### 🏠 Home Page
- **Modern Navigation**: Sticky navbar with smooth navigation
- **Beautiful Hero Section**: Eye-catching design with floating animation cards
- **Key Features Showcase**: Display of system capabilities
- **Cute Animations**: Smooth transitions and interactive elements
- **Mobile Friendly**: Fully responsive design for all devices
- **Company Logo**: VEXIFAX branding on home page
- **Dual Login**: Separate login interfaces for employees and admins

### 👔 Admin Dashboard
- **View All Employee Records**: Comprehensive attendance data
- **Attendance Overview**: Statistics and charts showing:
  - Total employees
  - Present employees today
  - Late arrivals
  - Absent employees
- **Attendance Table**: Filter by date and status
- **Employee Management**: Add, edit, and view employee information
- **Report Generation**: Create various attendance reports
- **System Settings**: Configure timing thresholds

### 👨‍💼 Employee Dashboard
- **Personal Dashboard**: View individual attendance records
- **QR Code Check-in/Out**: Scan QR codes for attendance
- **Quick Check-in/Out**: One-click check-in and check-out buttons
- **Location Tracking**: Real-time GPS location recording
- **Time Status Tracking**:
  - ✅ **On Time**: Check-in between 8:00 AM - 8:30 AM
  - ⏰ **Late**: Check-in after 8:30 AM
  - 🌙 **Regular Hours**: Check-out before 9:00 PM
  - 💼 **Overtime**: Check-out after 10:30 PM
- **Attendance History**: View personal attendance records
- **Monthly Summary**: Statistics including on-time days, late days, absences, and overtime hours
- **Profile Management**: View and edit personal information

## Time Tracking Rules

| Event | Time | Status |
|-------|------|--------|
| Check-in before 8:30 AM | 8:00 - 8:30 | ✅ On Time |
| Check-in after 8:30 AM | After 8:30 | ⏰ Late |
| Regular Check-out | Before 9:00 PM | Regular Hours |
| Overtime Check-out | After 10:30 PM | Overtime |

## File Structure

```
QRlogbook-vexifax-/
├── index.html                 # Home page
├── styles/
│   ├── main.css              # Home page styles & animations
│   └── dashboard.css         # Dashboard styles
├── js/
│   ├── main.js               # Home page & login functionality
│   ├── animations.js         # Advanced animations
│   ├── dashboard-admin.js    # Admin dashboard logic
│   └── dashboard-employee.js # Employee dashboard logic
├── pages/
│   ├── admin-dashboard.html  # Admin dashboard
│   └── employee-dashboard.html # Employee dashboard
└── assets/
    └── logo.png              # VEXIFAX logo
```

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/adrianorenelhearecto-cmyk/QRlogbook-vexifax-.git
   ```

2. **Open in browser**:
   - Navigate to `index.html` in your browser
   - Or run a local server: `python -m http.server 8000`

3. **Demo Credentials**:
   - **Admin**: admin@vexifax.com / demo123
   - **Employee**: employee@vexifax.com / demo123

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Charts**: Chart.js for analytics
- **Icons**: Font Awesome 6.4.0
- **Animations**: CSS animations with JavaScript triggers
- **Location**: Geolocation API for GPS tracking
- **Storage**: LocalStorage for user session management

## Design Highlights

### 🎨 Modern UI
- Gradient color schemes
- Smooth transitions and hover effects
- Consistent spacing and typography
- Professional card-based layouts

### ✨ Animations
- Fade-in effects on page load
- Float animations on hero cards
- Ripple effects on buttons
- Smooth scroll navigation
- Interactive hover states

### 📱 Responsive Design
- Mobile-first approach
- Flexible grid layouts
- Touch-friendly buttons
- Adaptive navigation

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Features to Implement

- [ ] Backend API integration
- [ ] Database for persistent storage
- [ ] QR code generation and scanning
- [ ] Email notifications
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Export to PDF/Excel
- [ ] Mobile app version

## Future Enhancements

1. **Advanced Analytics**:
   - Predictive attendance patterns
   - Performance metrics
   - Department comparisons

2. **Notifications**:
   - Email reminders
   - Push notifications
   - Late arrival alerts

3. **Integrations**:
   - Payroll system
   - Calendar sync
   - Slack/Teams notifications

4. **Security**:
   - Two-factor authentication
   - Role-based access control
   - Audit logs

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Support

For support, email support@vexifax.com or create an issue on GitHub.

---

**Made with ❤️ by VEXIFAX Team**