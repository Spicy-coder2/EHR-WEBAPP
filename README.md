# 🏥 Patient Management System

A web-based **Patient Management System** developed using Python Flask and MongoDB. This application is designed to simplify healthcare administration by providing an organized platform for managing patient information, medical histories, doctor profiles, and patient reports.

The system features a professional clinical interface with a clean blue-and-white design, making patient information easier to manage and access.

---

## 📌 Project Overview

The Patient Management System is designed to help healthcare facilities manage their daily administrative activities digitally.

Instead of maintaining patient records manually, this application provides a centralized platform where authorized users can manage patient details, maintain medical histories, view doctor profiles, and monitor important statistics through a dashboard.

The backend is developed using **Flask**, while **MongoDB Atlas** is used as the database to store and manage application data.

### Main Objectives

- Digitize patient record management.
- Maintain organized patient medical histories.
- Manage doctor information and profiles.
- Provide an overview of healthcare statistics.
- Generate and access patient reports.
- Build a user-friendly and professional healthcare management interface.

---

## ✨ Features

### 1. Patient Management
- Add new patient records.
- View registered patient information.
- Update existing patient details.
- Manage patient information in one centralized system.
- Maintain patient records efficiently.

### 2. Patient Medical History
- Maintain patient medical information.
- Record previous medical conditions.
- Organize medical history for easier reference.
- Keep patient-related medical information accessible.

### 3. Doctor Management
- Maintain doctor profiles.
- Store doctor information.
- Organize doctor records.
- Access doctor details through the application.

### 4. Dashboard Statistics
- View important system statistics.
- Monitor registered patients.
- Display relevant healthcare management information.
- Provide a centralized overview of system activities.

### 5. Patient Reports
- Access patient-related information.
- Organize patient reports.
- Review patient records for administrative purposes.

### 6. Professional User Interface
- Modern clinical management design.
- Professional blue-and-white color scheme.
- Clean navigation and organized layouts.
- User-friendly interface.
- Responsive design considerations.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Backend web framework |
| MongoDB Atlas | Cloud database |
| PyMongo | Python integration with MongoDB |
| HTML5 | Frontend structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend interactions |
| Jinja2 | Dynamic HTML templating |
| Git & GitHub | Version control and project hosting |

---

## 🏗️ System Architecture

The application follows a client-server architecture.

```text
              USER
               |
               v
       FRONTEND INTERFACE
         HTML / CSS / JS
               |
               v
          FLASK SERVER
          (Python Backend)
               |
               v
          PYMONGO DRIVER
               |
               v
          MONGODB ATLAS
               |
               v
         DATABASE STORAGE
```

### How It Works

1. The user interacts with the frontend.
2. The frontend sends requests to the Flask backend.
3. Flask processes the incoming requests.
4. PyMongo communicates with MongoDB Atlas.
5. MongoDB stores or retrieves the requested information.
6. Flask returns the response to the frontend.
7. The frontend displays the updated information.

---

## 📂 Project Structure

The project follows a structured Flask application layout.

```text
patient-management-system/
│
├── app.py
│
├── config/
│   └── database.py
│
├── templates/
│   ├── index.html
│   ├── dashboard.html
│   ├── patients.html
│   ├── add_patient.html
│   ├── doctors.html
│   └── reports.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

**Note:** This is a reference structure. Adjust the filenames and folders to match your actual project directory.

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Python 3.9 or later
- pip
- Git
- MongoDB Atlas account
- Visual Studio Code or another code editor

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/patient-management-system.git
```

Navigate into the project directory:

```bash
cd patient-management-system
```

### Step 2: Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate the virtual environment.

**macOS / Linux:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

A virtual environment keeps project dependencies separate from other Python projects.

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

If you do not have a requirements file yet, install the main packages:

```bash
pip install Flask pymongo python-dotenv dnspython
```

### Step 4: Configure MongoDB Atlas

1. Visit https://www.mongodb.com/atlas.
2. Create a MongoDB Atlas account.
3. Create a new database deployment.
4. Configure a database user.
5. Configure your network access.
6. Obtain your MongoDB connection string.
7. Add the connection string to your environment configuration.

Example `.env` file:

```env
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@YOUR-CLUSTER.mongodb.net/
DATABASE_NAME=patient_management
SECRET_KEY=your-secret-key
```

Replace the example values with your actual configuration.

**Important:** Never upload your real database credentials or secret keys to GitHub.

### Step 5: Run the Application

Start the Flask application:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

The application should now be accessible locally.

---

## 🗄️ Database

This project uses **MongoDB Atlas**, a cloud-hosted NoSQL database.

MongoDB stores application information in collections and documents.

Potential database collections include:

| Collection | Description |
|---|---|
| patients | Patient personal information |
| doctors | Doctor profile information |
| medical_history | Patient medical history |
| reports | Patient reports |

The exact collection names depend on the database implementation.

### Why MongoDB?

- Flexible document-based data storage.
- Easy integration with Python.
- Cloud-hosted database access.
- Scalable database architecture.
- Suitable for applications with evolving data structures.

---

## 🔐 Security Considerations

Security is particularly important for healthcare-related applications.

Recommended improvements include:

- Secure user authentication.
- Role-based access control.
- Password hashing.
- Environment-based configuration.
- Input validation and sanitization.
- Secure database access.
- HTTPS deployment.
- Database backups.
- Audit logging.

**Privacy notice:** This project is intended for development and educational purposes. Do not use real patient information in an unsecured deployment. Production healthcare use requires appropriate privacy, security, access-control, and regulatory compliance measures.

---

## 🚀 Future Improvements

The following features could be added in future versions:

- [ ] User authentication and authorization.
- [ ] Admin, doctor, and staff roles.
- [ ] Appointment scheduling.
- [ ] Prescription management.
- [ ] Patient search and filtering.
- [ ] PDF patient report generation.
- [ ] Medical document uploads.
- [ ] Advanced dashboard analytics.
- [ ] Email notifications.
- [ ] Audit logs.
- [ ] Docker deployment.
- [ ] Automated database backups.

---

## 📸 Screenshots

Screenshots of the application can be added here to demonstrate its functionality.

Suggested screenshots:

1. Dashboard
2. Patient Management
3. Add Patient Form
4. Patient Medical History
5. Doctor Profiles
6. Patient Reports

Example:

```markdown
![Dashboard](screenshots/dashboard.png)

![Patient Management](screenshots/patients.png)

![Doctor Profiles](screenshots/doctors.png)
```

Create a `screenshots` directory and place your screenshots inside it.

---

## 🧪 Testing

Before using the application, verify the following:

- Patient records can be created.
- Patient information can be retrieved.
- Existing records can be updated.
- Patient medical history can be accessed.
- Doctor profiles display correctly.
- Dashboard statistics load correctly.
- MongoDB Atlas connects successfully.
- Frontend requests communicate with Flask correctly.

---

## 👨‍💻 Development

This project is developed as a learning and development project focused on understanding:

- Python backend development.
- Flask application architecture.
- MongoDB database integration.
- Frontend and backend communication.
- RESTful API concepts.
- Healthcare information management.
- Version control using Git and GitHub.

---

## 🤝 Contributing

Contributions and suggestions are welcome.

If you would like to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

---

## 📄 License

This project is available for educational and development purposes.

You may add an open-source license, such as the MIT License, if you intend to distribute the project under those terms.

---

## 📬 Contact

For questions, suggestions, or collaboration:

- **Developer:** Your Name
- **GitHub:** https://github.com/YOUR-USERNAME
- **Project:** Patient Management System

---

⭐ If you find this project useful, consider giving the repository a star!

**Built with Python, Flask, MongoDB Atlas, HTML, CSS, and JavaScript.**
