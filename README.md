@"
# 📚 Student Management System

A fully functional web-based Student Management System built with HTML, CSS, and JavaScript. This application allows educational institutions to manage student records efficiently with complete CRUD (Create, Read, Update, Delete) operations.

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## 🎯 Live Demo

🔗 **View Live Website:** [Student Management System](https://manalili-nics.github.io/student-management-system/)

> *Note: If the live link doesn't work yet, GitHub Pages may take a few minutes to activate.*

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| ➕ **Add Students** | Add new students with name, course, and year level |
| 📋 **View Students** | Display all students in organized card layout |
| 🔍 **Search Students** | Search by name using includes() method |
| ✏️ **Edit Students** | Update student information using spread operator |
| 🗑️ **Delete Students** | Remove individual students from the list |
| ⏪ **Remove First** | Remove the first student using shift() method |
| 💾 **Data Persistence** | Data saved using browser localStorage |
| 📱 **Responsive Design** | Works on desktop, tablet, and mobile devices |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **HTML5** | Page structure and semantic elements |
| **CSS3** | Styling, gradients, and responsive design |
| **JavaScript (ES6)** | Interactivity, data management, array methods |
| **localStorage API** | Data persistence across browser sessions |
| **Git & GitHub** | Version control and hosting |

---

## 🚀 JavaScript Methods Implemented

| Method | Purpose | Code Example |
|--------|---------|--------------|
| push() | Add new student to array | students.push(newStudent) |
| shift() | Remove first student | students.shift() |
| splice() | Delete or update student | students.splice(index, 1) |
| includes() | Check if student exists | names.includes(searchTerm) |
| indexOf() | Find student position | names.indexOf(searchTerm) |
| join() | Display names as string | names.join(", ") |

### Spread Operator Usage
```javascript

    ...students[0],  // Spread operator copies all properties
    year: 3          // Override specific property
};
