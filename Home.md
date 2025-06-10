<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the TaskApp-JavaFX wiki!</h1>
<h2>📚 Project Overview</h2>
<p><strong>TaskApp-JavaFX</strong> is a comprehensive task management system designed specifically for IT companies. Built with JavaFX, this application provides a robust solution for managing teams, tasks, and projects with role-based access control and detailed reporting capabilities.</p>
<hr>
<h2>🚀 Quick Navigation</h2>
<h3>📖 <strong>Getting Started</strong></h3>
<ul>
<li>[[Installation Guide]] - Step-by-step setup instructions</li>
<li>[[Quick Start Tutorial]] - Get up and running in 5 minutes</li>
<li>[[System Requirements]] - Hardware and software prerequisites</li>
</ul>
<h3>👥 <strong>User Guides</strong></h3>
<ul>
<li>[[Administrator Manual]] - Complete admin functionality guide</li>
<li>[[Manager Guide]] - Team and project management</li>
<li>[[User Guide]] - Employee task management</li>
<li>[[Authentication Guide]] - Login and account creation</li>
</ul>
<h3>🛠️ <strong>Development</strong></h3>
<ul>
<li>[[Project Structure]] - Codebase organization</li>
<li>[[Architecture Overview]] - System design principles</li>
<li>[[Database Schema]] - ERD and table structures</li>
<li>[[API Documentation]] - Internal API reference</li>
</ul>
<h3>🎨 <strong>Design &amp; UML</strong></h3>
<ul>
<li>[[Use Cases]] - System functionality overview</li>
<li>[[Activity Diagrams]] - Process flows</li>
<li>[[Sequence Diagrams]] - System interactions</li>
<li>[[UI UX Design]] - Interface guidelines</li>
</ul>
<h3>🔧 <strong>Configuration</strong></h3>
<ul>
<li>[[Database Setup]] - SQL configuration and migration</li>
<li>[[Application Settings]] - System configuration</li>
<li>[[Role Management]] - User permissions and roles</li>
<li>[[Backup Restore]] - Data management</li>
</ul>
<hr>
<h2>🌟 Key Features Overview</h2>

Feature | Description | User Roles
-- | -- | --
👤 User Management | Create, edit, delete user accounts | Admin
👥 Team Management | Organize employees into teams | Admin, Manager
📋 Task Management | Create, assign, track tasks | All Roles
📊 Reporting | Generate detailed PDF reports | Admin, Manager
⚙️ System Config | Customize settings and preferences | Admin
📈 Activity Logs | Monitor system usage and changes | Admin


<hr>
<h2>📞 Support &amp; Resources</h2>
<h3>🆘 <strong>Need Help?</strong></h3>
<ul>
<li>Check the [[FAQ]] for common questions</li>
<li>Browse [[Troubleshooting]] for known issues</li>
<li>Review [[Code Examples]] for implementation details</li>
</ul>
<h3>📚 <strong>Additional Resources</strong></h3>
<ul>
<li><a href="https://openjfx.io/javadoc/17/">JavaFX Documentation</a></li>
<li><a href="https://maven.apache.org/guides/">Maven Build Guide</a></li>
<li><a href="https://www.sqlstyle.guide/">SQL Best Practices</a></li>
</ul>
<h3>🐛 <strong>Report Issues</strong></h3>
<p>Found a bug or have a feature request? Please check our <a href="https://github.com/your-repo/issues">Issues</a> page.</p>
<hr>
<h2>📄 <strong>License</strong></h2>
<p>This project is developed for educational purposes as part of the Team Programming coursework.</p>
<hr>
<p><em>Last updated: June 2025 | Version: 1.0.0</em></p></body></html><!--EndFragment-->
</body>
</html># Welcome to the TaskApp-JavaFX wiki!

## 📚 Project Overview

**TaskApp-JavaFX** is a comprehensive task management system designed specifically for IT companies. Built with JavaFX, this application provides a robust solution for managing teams, tasks, and projects with role-based access control and detailed reporting capabilities.

---

## 🚀 Quick Navigation

### 📖 **Getting Started**
- [[Installation Guide]] - Step-by-step setup instructions
- [[Quick Start Tutorial]] - Get up and running in 5 minutes
- [[System Requirements]] - Hardware and software prerequisites

### 👥 **User Guides**
- [[Administrator Manual]] - Complete admin functionality guide
- [[Manager Guide]] - Team and project management
- [[User Guide]] - Employee task management
- [[Authentication Guide]] - Login and account creation

### 🛠️ **Development**
- [[Project Structure]] - Codebase organization
- [[Architecture Overview]] - System design principles
- [[Database Schema]] - ERD and table structures
- [[API Documentation]] - Internal API reference

### 🎨 **Design & UML**
- [[Use Cases]] - System functionality overview
- [[Activity Diagrams]] - Process flows
- [[Sequence Diagrams]] - System interactions
- [[UI UX Design]] - Interface guidelines

### 🔧 **Configuration**
- [[Database Setup]] - SQL configuration and migration
- [[Application Settings]] - System configuration
- [[Role Management]] - User permissions and roles
- [[Backup Restore]] - Data management

---

## 🌟 Key Features Overview

| Feature | Description | User Roles |
|---------|-------------|------------|
| **👤 User Management** | Create, edit, delete user accounts | Admin |
| **👥 Team Management** | Organize employees into teams | Admin, Manager |
| **📋 Task Management** | Create, assign, track tasks | All Roles |
| **📊 Reporting** | Generate detailed PDF reports | Admin, Manager |
| **⚙️ System Config** | Customize settings and preferences | Admin |
| **📈 Activity Logs** | Monitor system usage and changes | Admin |

---

## 🎯 User Role Breakdown

### 🔴 **Administrator**
- **Full system access** and configuration
- **User account management** (create, edit, delete)
- **Team creation and management**
- **System logs and monitoring**
- **Global settings configuration**
- **Advanced reporting capabilities**

### 🟡 **Manager**
- **Team oversight** and management
- **Task assignment** and tracking
- **Employee performance monitoring**
- **Team-specific reporting**
- **Limited user management** (within teams)

### 🟢 **User/Employee**
- **Personal task management**
- **Profile editing** and settings
- **Task status updates**
- **Basic reporting** (personal tasks)
- **Time tracking** and progress updates

---

## 📱 Screenshot Gallery

### Main Interfaces
| Login | Registration | Admin Dashboard |
|-------|--------------|-----------------|
| ![Login](GUI/IMG/Login.png) | ![Registration](GUI/IMG/Registration.png) | ![Admin Dashboard](GUI/IMG/DashboardAdmin.png) |

### Task Management
| Adding Tasks | Task Editing | Task Overview |
|--------------|--------------|---------------|
| ![Adding Tasks](GUI/IMG/AddingTasks.png) | ![Edit Task](GUI/IMG/EditTask.png) | ![User Dashboard](GUI/IMG/UserDashboard.png) |

### Team Management
| Team Creation | Team Editing | Employee Management |
|---------------|--------------|-------------------|
| ![Team Creation](GUI/IMG/AdminTeamCreation.png) | ![Team Editing](GUI/IMG/AdminEditTeam.png) | ![Employee Admin](GUI/IMG/EmployeeAdmin.png) |

---

## 🏗️ Technical Architecture

```mermaid
graph TB
    A[JavaFX Frontend] --> B[Business Logic Layer]
    B --> C[Database Layer]
    D[User Interface] --> A
    E[Controllers] --> B
    F[Models] --> C
    G[FXML Files] --> A
    H[SQL Database] --> C
```

### Technology Stack
- **Frontend**: JavaFX with FXML
- **Backend**: Java (Business Logic)
- **Database**: SQL with migration support
- **Build Tool**: Maven
- **Documentation**: UML diagrams, ERD

---

## 📋 Development Roadmap

### ✅ **Completed Features**
- [x] User authentication system
- [x] Role-based access control
- [x] Task management CRUD operations
- [x] Team management functionality
- [x] PDF report generation
- [x] System configuration module
- [x] Activity logging

### 🚧 **In Progress**
- [ ] Advanced filtering options
- [ ] Email notifications
- [ ] Data export/import features
- [ ] Mobile-responsive design

### 🔮 **Future Enhancements**
- [ ] REST API development
- [ ] Third-party integrations
- [ ] Advanced analytics
- [ ] Multi-language support

---

## 🤝 Contributing

This project is developed as part of the **Team Programming** course with the following team structure:

| Team Member | Primary Responsibility | Secondary Tasks |
|-------------|----------------------|-----------------|
| **Dawid** | Frontend Development | UI/UX Design, Testing |
| **Piotr** | Backend Development | API Design, Integration |
| **Łukasz** | Database Design | Data Modeling, Optimization |
| **Piotr** | Database Support | Query Optimization, Migration |

---

## 📞 Support & Resources

### 🆘 **Need Help?**
- Check the [[FAQ]] for common questions
- Browse [[Troubleshooting]] for known issues
- Review [[Code Examples]] for implementation details

### 📚 **Additional Resources**
- [[JavaFX Documentation](https://openjfx.io/javadoc/17/)](https://openjfx.io/javadoc/17/)
- [[Maven Build Guide](https://maven.apache.org/guides/)](https://maven.apache.org/guides/)
- [[SQL Best Practices](https://www.sqlstyle.guide/)](https://www.sqlstyle.guide/)

### 🐛 **Report Issues**
Found a bug or have a feature request? Please check our [[Issues](https://github.com/your-repo/issues)](https://github.com/your-repo/issues) page.

---

## 📄 **License**
This project is developed for educational purposes as part of the Team Programming coursework.

---

*Last updated: June 2025 | Version: 1.0.0*