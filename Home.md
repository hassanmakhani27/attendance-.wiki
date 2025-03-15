Attendance Management System - GitHub Wiki  

Table of Contents  

1. Project Overview  
2. Features  
3. Installation Guide  
4. Usage Instructions  
5. Contribution Guidelines  
6. License  

1. Project Overview  

The Attendance Management System is a mobile and web-based application designed to streamline the process of marking and tracking student attendance. It provides teachers with an easy-to-use interface for recording attendance and enables students to view their attendance records in real time. The system is built to be efficient, user-friendly, and accessible on multiple platforms.  

2. Features  

- User Roles: Teachers and students with separate dashboards.  
- Attendance Marking: Teachers can mark students as Present, Absent, or Late.  
- Attendance Viewing: Students can view their attendance history.  
- Filtering: Attendance can be filtered by date and class.  
- Export Reports: Teachers can generate attendance reports.  
- Notifications: In-app notifications for absences.  
- Real-time Updates: Changes are updated instantly via Firebase.  
- User Registration: Dynamic sign-up process with role-based access.  

3. Installation Guide  

Prerequisites:  

- Node.js and npm (for the web version)  
- Flutter SDK (for the mobile version)  
- Firebase project setup  

Steps:  

1. Clone the repository:  
   git clone [repository-link]  
2. Navigate to the project directory:  
   cd attendance-management-system  
3. Install dependencies:  
   - For Web:  
     npm install  
   - For Mobile:  
     flutter pub get  
4. Set up Firebase credentials and update configuration files.  
5. Run the application:  
   - For Web:  
     npm start  
   - For Mobile:  
     flutter run  

4. Usage Instructions  

Teachers:  

- Log in to the system.  
- Select a class and mark attendance.  
- View attendance history and generate reports.  

Students:  

- Log in to view attendance records.  
- Receive notifications for absences.  

5. Contribution Guidelines  

We welcome contributions from the community. To contribute:  
- Fork the repository.  
- Create a new branch for your feature or fix.  
- Submit a pull request with a detailed description of your changes.  

6. License  

This project is licensed under the MIT License. See the LICENSE file for details.