# Unit Tests

## 🧪 Testing Strategy Overview

The Para-Gruta-Rally system employs comprehensive unit testing to ensure reliability, security, and functionality across all system components. Our testing strategy covers authentication flows, data management, user interactions, and role-based permissions with a focus on critical user journeys.

## 📋 Test Coverage Areas

### **Authentication & Security** (Tests UT001-UT005)
### **Data Management & Export** (Tests UT006-UT010)
### **User Management & Roles** (Tests UT011-UT015)
### **Event & Team Management** (Tests UT016-UT020)
### **Form Processing & Validation** (Tests UT021-UT025)

---

## 🔐 Authentication & Security Tests

### **UT001: Admin Creates New User Account**
- **Component**: User Registration System
- **User Role**: Administrator
- **Pre-Condition**: Admin is logged in with user creation privileges

**Test Steps:**
1. Navigate to user management section
2. Click "Add New User" button
3. Fill in required user fields (name, email, role)
4. Select appropriate user role (Admin/Instructor/Parent/Host)
5. Click "Create User" button
6. Verify confirmation message displayed

**Test Data (Inputs):**
- **Username**: `john@example.com`
- **Email**: `john@example.com`
- **Role**: `Instructor`
- **Password**: Auto-generated secure password

**Expected Results:**
- User account created successfully
- Confirmation email sent to new user
- User appears in user management list
- Appropriate role permissions assigned
- Activity logged in audit trail

---

### **UT002: Admin Exports User Data to Excel**
- **Component**: Data Export System
- **User Role**: Administrator
- **Pre-Condition**: Admin is logged in, users exist in system

**Test Steps:**
1. Navigate to user management
2. Select users for export (or select all)
3. Click "Export" button
4. Choose export format (.xlsx)
5. Download and verify file contents

**Test Data (Inputs):**
- **Export Selection**: All users
- **Format**: `.xlsx`
- **Include Fields**: Name, Email, Role, Created Date, Last Login

**Expected Results:**
- Excel file downloads successfully
- Correct user data exported with proper formatting
- User roles and timestamps formatted correctly
- No sensitive data (passwords) included
- File structure matches system data schema

---

### **UT003: User Changes Password Successfully**
- **Component**: Password Management System
- **User Role**: Any authenticated user
- **Pre-Condition**: User is logged in to their dashboard

**Test Steps:**
1. Navigate to account settings
2. Click "Change Password" section
3. Enter current password
4. Enter new password (meeting security requirements)
5. Confirm new password
6. Click "Update Password" button
7. Verify confirmation message

**Test Data (Inputs):**
- **Current Password**: `OldPass123!`
- **New Password**: `NewSecurePass456!`
- **Confirm Password**: `NewSecurePass456!`

**Expected Results:**
- Password updated successfully in Firebase Authentication
- User receives confirmation message
- Session remains active after password change
- User can log in with new password
- Old password no longer works
- Password change logged in audit trail

---

### **UT004: Admin Assigns Child to Team**
- **Component**: Team Assignment System
- **User Role**: Administrator
- **Pre-Condition**: Admin is logged in, child and team exist in system

**Test Steps:**
1. Navigate to team management
2. Select target team
3. Click "Add Member" or "Assign Team"
4. Search for child by name
5. Select child from results
6. Confirm team assignment
7. Verify child appears in team roster

**Test Data (Inputs):**
- **Child ID**: `child_001`
- **Child Name**: `Sarah Johnson`
- **Team**: `Team Alpha`
- **Team Leader**: `Coach Williams`
- **Assignment Date**: Current date

**Expected Results:**
- Child successfully assigned to team
- Child appears in team member list
- Parent receives notification of assignment
- Team leader can view child in their dashboard
- Assignment tracked in child's participation history

---

### **UT005: Parent Fills Out Registration Form**
- **Component**: Dynamic Form System
- **User Role**: Parent/Guardian
- **Pre-Condition**: Parent is logged in, form is available and accessible

**Test Steps:**
1. Navigate to forms section
2. Select "Registration Form"
3. Fill in all required fields
4. Upload required documents (if any)
5. Review form submission
6. Submit form and verify confirmation

**Test Data (Inputs):**
- **Parent Name**: `Jennifer Smith`
- **Parent ID**: `P12345`
- **Phone**: `555-0123`
- **Email**: `jennifer@email.com`
- **Address**: `123 Main St, City`
- **Child Medical Info**: `No known allergies`

**Expected Results:**
- Form submitted successfully
- Confirmation message displayed
- Form data stored in Firestore
- Admin receives notification of new submission
- Form status updated to "Submitted"
- Parent can view submission status

---

## 📊 Data Management Tests

### **UT006: Admin/Instructor Updates Vehicle Information**
- **Component**: Vehicle Management System
- **User Role**: Admin or Instructor (for their team vehicles)
- **Pre-Condition**: User has appropriate permissions, vehicle exists

**Test Steps:**
1. Navigate to vehicle management
2. Select vehicle to update
3. Modify vehicle details (battery, maintenance, etc.)
4. Save changes
5. Verify updates reflected in system

**Test Data (Inputs):**
- **Vehicle ID**: `V001`
- **License Plate**: `ABC-123`
- **Battery Expiration**: `2025-12-31`
- **Last Maintenance**: `2025-06-01`
- **Status**: `Active`

**Expected Results:**
- Vehicle information updated successfully
- Changes reflected in vehicle dashboard
- Team members can see updated information
- Battery expiration alerts updated
- Maintenance schedule adjusted accordingly

---

### **UT007: User Removes User from System**
- **Component**: User Management System
- **User Role**: Administrator
- **Pre-Condition**: Admin is logged in, target user exists and is active

**Test Steps:**
1. Navigate to user management
2. Search for target user
3. Click "Remove User" or "Deactivate"
4. Confirm removal action
5. Verify user status change
6. Verify user access restrictions

**Test Data (Inputs):**
- **Target User**: `sarah.johnson@example.com`
- **Confirmation**: `Yes, remove user`
- **Reason**: `User no longer with organization`

**Expected Results:**
- User successfully removed/deactivated
- User cannot log in to system
- User data preserved for audit purposes
- Associated data (comments, assignments) retained
- Removal logged in audit trail
- Confirmation message displayed

---

### **UT008: Admin Creates New Event**
- **Component**: Event Management System
- **User Role**: Administrator
- **Pre-Condition**: Admin is logged in with event creation privileges

**Test Steps:**
1. Navigate to event management
2. Click "Create New Event"
3. Fill in event details (name, date, location)
4. Assign teams and vehicles
5. Set participation requirements
6. Save and publish event

**Test Data (Inputs):**
- **Event Name**: `Summer Rally Adventure`
- **Date**: `2025-07-15`
- **Location**: `Adventure Park`
- **Participating Teams**: `Team Alpha, Team Beta`
- **Event Type**: `Off-road Experience`

**Expected Results:**
- Event created successfully
- Event appears in calendar view
- Assigned teams receive notifications
- Parents can see event in upcoming activities
- Event details accessible to relevant users
- Registration opens for participants

---

### **UT009: Admin Creates Google Drive Backup**
- **Component**: Backup System
- **User Role**: Administrator
- **Pre-Condition**: Admin has Google Drive integration configured

**Test Steps:**
1. Navigate to backup section
2. Select "Create Backup"
3. Choose backup scope (full/partial)
4. Select Google Drive as destination
5. Initiate backup process
6. Verify backup completion

**Test Data (Inputs):**
- **Backup Type**: `Full System Backup`
- **Destination**: `Google Drive/Backups/`
- **Compression**: `Enabled`
- **Encryption**: `AES-256`

**Expected Results:**
- Backup created successfully
- Files uploaded to Google Drive
- Backup completion notification sent
- Backup listed in backup history
- Backup integrity verified
- Recovery instructions available

---

### **UT010: Admin/Instructor Sales Photo to Gallery**
- **Component**: Gallery Management System
- **User Role**: Administrator or Instructor
- **Pre-Condition**: User has photo upload permissions, event exists

**Test Steps:**
1. Navigate to event gallery
2. Click "Upload Photos"
3. Select photo files from device
4. Add photo descriptions/tags
5. Assign photos to specific participants
6. Publish photos to gallery

**Test Data (Inputs):**
- **Photo Files**: `adventure_01.jpg, adventure_02.jpg`
- **Event**: `Summer Rally Adventure`
- **Tags**: `off-road, team-alpha, kids`
- **Description**: `Team Alpha's exciting adventure`

**Expected Results:**
- Photos uploaded successfully
- Photos appear in event gallery
- Parents can view photos of their children
- Photo metadata preserved (date, location)
- Photos accessible based on privacy settings
- Gallery loading performance maintained

---

## 👥 User Management Tests

### **UT011: User Contacts Admin Through Contact Form**
- **Component**: Contact/Communication System
- **User Role**: Any registered user
- **Pre-Condition**: User is logged in, contact form is accessible

**Test Steps:**
1. Navigate to contact/support section
2. Fill in message form
3. Select message category/priority
4. Attach files if needed
5. Submit message
6. Verify confirmation receipt

**Test Data (Inputs):**
- **Name**: `John Smith`
- **Subject**: `Login Issues`
- **Category**: `Technical Support`
- **Message**: `Unable to access team dashboard`
- **Priority**: `Medium`

**Expected Results:**
- Message submitted successfully
- Admin receives notification
- Ticket number generated and provided to user
- User can track message status
- Auto-response sent to user
- Message stored in support system

---

### **UT012: User Login Fails with Invalid Credentials**
- **Component**: Authentication System
- **User Role**: Any user attempting login
- **Pre-Condition**: User account exists, user attempts login with wrong credentials

**Test Steps:**
1. Navigate to login page
2. Enter valid username
3. Enter incorrect password
4. Click "Login" button
5. Verify error message displayed
6. Attempt multiple failed logins

**Test Data (Inputs):**
- **Username**: `john@example.com`
- **Password**: `WrongPassword123`
- **Valid Password**: `CorrectPassword456`

**Expected Results:**
- Login attempt rejected
- Clear error message displayed: "Invalid credentials"
- User remains on login page
- Failed attempt logged for security
- Account locked after multiple failures (if configured)
- Password reset option available

---

### **UT013: Account Lockout After Multiple Failed Login Attempts**
- **Component**: Security System
- **User Role**: Any user with repeated failed login attempts
- **Pre-Condition**: User account exists, multiple login failures configured

**Test Steps:**
1. Attempt login with incorrect password (5 times)
2. Verify account lockout message