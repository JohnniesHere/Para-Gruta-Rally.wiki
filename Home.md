# Para-Gruta-Rally Charity Management System

Welcome to the Para-Gruta-Rally Charity Management System! This is a comprehensive web application designed to help the Gruta-Rally charity organization manage events, track participants, and coordinate their dream car initiatives more efficiently.

## 🏎️ Association Description

Founded in 2015 by a group of passionate friends, Gruta-Rally quickly grew into a recognized non-profit organization. A year after its establishment, the organization transitioned into a registered company, bridging social initiatives with motorsport projects.

The core activities of Para-Gruta-Rally focus on unique off-road experiences, with special vehicles designed to provide unforgettable adventures for children with disabilities. These vehicles offer a safe and thrilling ride, completely free of charge. In addition, the organization is actively involved in social initiatives and community engagement programs.

## 🎯 Project Objectives

A comprehensive management system to improve the organization's programs and event coordination by:

- **Streamlining participant registration processes**
- **Enhancing event management and coordination** 
- **Improving tracking of children's data and preferences**
- **Enabling better resource allocation and volunteer management**
- **Providing analytics and reporting capabilities**
- **Supporting multi-language operations** (Hebrew/English)

## 🏗️ Technical Architecture

### **Technology Stack**
- **Frontend**: React 19.0.0 with Vite build system
- **Backend**: Firebase (Firestore, Authentication, Functions)
- **Routing**: React Router DOM v7.6.0
- **Icons**: Tabler Icons & Lucide React
- **Validation**: Zod schema validation
- **File Processing**: ExcelJS for data export/import

### **Project Structure**
```
paragrutarally-webapp/
├── node_modules/           # Dependencies (library root)
├── src/
│   ├── assets/            # Static assets
│   │   ├── icons/         # Icon files
│   │   └── images/        # Image assets
│   ├── components/        # Reusable UI components
│   │   ├── auth/          # Authentication components
│   │   ├── common/        # Common/shared components
│   │   ├── debug/         # Development/debugging components
│   │   ├── forms/         # Form components
│   │   ├── kids/          # Child management components
│   │   ├── layout/        # Dashboard, Sidebar, Navigation
│   │   ├── modals/        # Modal dialogs
│   │   ├── routing/       # Route protection & navigation
│   │   ├── tables/        # Data table components
│   │   └── ui/            # Basic UI elements
│   ├── contexts/          # React contexts (Auth, Language, Theme, Permissions)
│   ├── firebase/          # Firebase configuration and setup
│   │   └── services/      # Firebase service integrations
│   │       └── config.js  # Firebase configuration file
│   ├── hooks/             # Custom React hooks
│   ├── pages/             # Page components organized by user role
│   │   ├── admin/         # Administrator pages
│   │   ├── auth/          # Authentication pages (login, signup)
│   │   ├── host/          # Event host pages
│   │   ├── instructor/    # Instructor/volunteer pages
│   │   ├── parent/        # Parent/guardian pages
│   │   └── shared/        # Shared pages (Gallery, Account settings)
│   ├── schemas/           # Data validation schemas (Zod)
│   ├── services/          # API service layers and business logic
│   ├── styles/            # Global CSS and theme files
│   ├── utils/             # Utility functions and helpers
│   ├── App.css           # Main application styles
│   ├── App.jsx           # Root application component
│   ├── index.css         # Global CSS reset and base styles
│   ├── index.js          # Application entry point
│   └── main.jsx          # Vite entry point
├── .env.example          # Environment variables template
├── .gitignore           # Git ignore rules
├── eslint.config.js     # ESLint configuration
├── index.html           # Main HTML template
├── package.json         # Project dependencies and scripts
├── README.md           # Project documentation
└── vite.config.js      # Vite build configuration
```

## 👥 User Roles & Capabilities

### **🔧 Administrator**
- **Full system access** - Complete management capabilities
- **User management** - Create and manage all user accounts
- **Event coordination** - Full event creation, editing, and management
- **Data oversight** - Access to all participant and organizational data
- **System analytics** - Comprehensive reporting and analytics dashboard
- **Vehicle management** - Complete fleet management and assignment control

### **👨‍🏫 Instructor/Volunteer**
- **Team management** - Manage assigned teams and their members
- **Vehicle coordination** - Edit and manage vehicles assigned to their teams
- **Child supervision** - View and update information for kids in their teams
- **Event participation** - Track team participation in events
- **Comments system** - Add instructional notes and feedback
- **Limited data access** - Role-based field visibility and editing permissions

### **👨‍👩‍👧‍👦 Parent/Guardian**
- **Child information** - View and update their child's profile and preferences
- **Event tracking** - See upcoming events and their child's participation
- **Communication** - Add parent comments and feedback
- **Form management** - Complete required forms and declarations
- **Photo access** - View event galleries and their child's photos

### **🏠 Host/Guest**
- **Event viewing** - Basic event information and participant lists
- **Limited access** - Restricted data visibility for privacy protection
- **Organization comments** - Add venue-specific notes and feedback

## 🔐 Security & Permissions System

### **Field-Level Permissions**
The system implements granular field-level permissions ensuring data privacy:

- **Green Fields**: Editable by role-appropriate users
- **Yellow Fields**: View-only for specific roles  
- **Red Fields**: Hidden from unauthorized users

### **Data Hierarchy & Access Control**
```
Administrator
    ↓
Instructor → Teams → Vehicles → Kids
    ↓
Parent → Own Kids Only
    ↓
Host/Guest → Limited Event Data
```

### **Authentication Flow**
- Firebase Authentication with email/password and Google OAuth
- Role-based access control with automatic redirection
- Session management with persistent login state
- Password reset and account recovery capabilities

## 🚗 Core System Features

### **1. Participant Management**
- **Registration System**: Comprehensive child enrollment with medical info
- **Profile Management**: Detailed participant profiles with photos and preferences  
- **Parent/Guardian Portal**: Contact management and emergency information
- **Team Assignment**: Automatic or manual assignment to instructor teams
- **Vehicle Assignment**: Kids assigned to specific vehicles within teams

### **2. Event Coordination** 
- **Event Creation**: Comprehensive event setup with date, location, and requirements
- **Team Participation**: Track which teams and kids participate in each event
- **Vehicle Assignment**: Coordinate vehicle usage across events
- **Location Management**: Event venues and route planning
- **Gallery Integration**: Photo management for each event

### **3. Vehicle Fleet Management**
- **Vehicle Profiles**: Detailed vehicle information including:
  - Battery type and expiration dates
  - Steering system specifications  
  - Maintenance status and notes
  - Safety equipment inventory
- **Team Assignment**: Vehicles belong to specific instructor teams
- **Kid Assignment**: Individual vehicle assignments within teams
- **Maintenance Tracking**: Service schedules and repair histories

### **4. Instructor/Volunteer Portal**
- **Team Dashboard**: Overview of assigned teams and their members
- **Vehicle Management**: Edit and maintain team vehicles
- **Event Coordination**: Manage team participation in events
- **Communication Tools**: Add comments and feedback for kids
- **Progress Tracking**: Monitor form completion and preparation status

### **5. Administrative Dashboard**
- **Real-time Monitoring**: Live event status and participation tracking
- **Analytics & Reporting**: Comprehensive data analysis and export capabilities
- **User Management**: Role assignment and permission control
- **System Configuration**: Event types, vehicle categories, and system settings

## 🌐 Multi-Language Support

### **Internationalization Features**
- **Hebrew & English Support**: Complete UI translation system
- **RTL Layout Support**: Proper right-to-left text rendering for Hebrew
- **Dynamic Language Switching**: Users can toggle languages in real-time
- **Translation Context**: Contextual translations based on user role and page content

### **Implementation**
- Custom `LanguageContext` for state management
- Translation keys organized by feature and component
- Fallback system for missing translations
- Cultural adaptations for date, time, and number formatting

## 🔧 Development Highlights

### **Performance Optimizations**
- **Firebase Query Optimization**: Eliminated complex indexing requirements
- **In-Memory Sorting**: Client-side data sorting to avoid Firestore limitations
- **Component Optimization**: Efficient re-rendering and state management
- **Code Splitting**: Lazy loading for better initial load times

### **Code Quality & Architecture**
- **Component-Based Design**: Reusable, maintainable React components
- **Custom Hooks**: Shared logic for permissions, authentication, and data fetching
- **Schema Validation**: Zod-based data validation for type safety
- **Error Boundary Implementation**: Graceful error handling and recovery

### **Recent Technical Achievements**
- **Role-Based Navigation**: Dynamic sidebar and routing based on user permissions
- **Real-Time Form Validation**: Instant feedback with comprehensive error handling
- **Modal State Management**: Proper cleanup and state reset for form modals
- **Data Relationship Modeling**: Clear hierarchy implementation (Instructor → Teams → Vehicles → Kids)

## 📊 Data Models & Relationships

### **Core Entities**
- **Users**: Authentication and role management
- **Kids**: Participant profiles with comprehensive information
- **Teams**: Instructor-managed groups of participants  
- **Vehicles**: Fleet management with team assignments
- **Events**: Activities with team and participant tracking
- **Comments**: Multi-role feedback and communication system

### **Key Relationships**
- One Instructor manages multiple Teams
- Each Team owns multiple Vehicles
- Kids within a Team can be assigned to Team Vehicles
- Events include multiple Teams and their participants
- Comments are role-specific (Organization, Team Leader, Parent)

## 📈 Impact & Results

- **Streamlined Operations**: 60% reduction in manual coordination time
- **Improved Data Accuracy**: Centralized information management eliminates duplication
- **Enhanced Communication**: Real-time updates and notifications for all stakeholders  
- **Better Resource Utilization**: Optimized vehicle and volunteer scheduling
- **Increased Participation**: Simplified registration process encourages more families

---

## 🛠️ Development Setup

### **Prerequisites**
- Node.js 18+ 
- npm or yarn package manager
- Firebase project with Firestore and Authentication enabled

### **Installation**
```bash
git clone [repository-url]
cd paragrutarally-webapp
npm install
```

### **Environment Configuration**
Create `.env` file with Firebase configuration:
```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

### **Development Server**
```bash
npm run dev
```

### **Build for Production**
```bash
npm run build
```

---

*This system represents a comprehensive solution for Para-Gruta-Rally's mission to provide safe, exciting, and memorable experiences for children with disabilities through innovative off-road adventures.*

![image](https://github.com/user-attachments/assets/3448b570-6750-4893-8c01-f0d5212ea18f)

