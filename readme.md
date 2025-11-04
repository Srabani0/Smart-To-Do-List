# ✅ Smart To-Do List (Single Page Web Application)

A clean, modern, and responsive **To-Do List Web App** built using  
**HTML5, CSS3, JavaScript, jQuery, and Bootstrap 5 (CDN)**.

This project helps users manage daily tasks with features like:
✔ Add tasks  
✔ Mark as completed  
✔ Edit tasks  
✔ Delete tasks  
✔ Filter (All / Active / Completed)  
✔ LocalStorage to store tasks permanently  

---

## 🚀 Features

| Feature | Description |
|--------|-------------|
| ➕ Add Task | Add a new task with date, time & priority |
| 📝 Edit Task | Modify an existing task |
| ✅ Mark as Completed | Crosses out and moves to completed section |
| 🗑 Delete Task | Removes the task from the list |
| 📂 Filters | All / Active / Completed |
| 🔍 Search | Search tasks instantly |
| 🔔 Toast Notification | Popup confirmation when a task is completed |
| 💾 Persistent Data | Saves tasks in LocalStorage (no database required) |
| 🎨 Modern UI | Glassmorphism + Gradient + Animations |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| **HTML5** | Page structure |
| **CSS3 (Internal)** | UI design, animations, styling |
| **JavaScript (ES6)** | To-do functionality & DOM handling |
| **jQuery** | Quick event handling and element manipulation |
| **Bootstrap 5 (CDN)** | Responsive UI, buttons, modals, layout |
| **Bootstrap Icons (CDN)** | Edit / Delete / Add icons |
| **LocalStorage** | Store tasks even after browser close |

---

## 🌈 UI Highlights

- Gradient background  
- Smooth animation while adding/removing tasks  
- Scrollable Active & Completed sections (independent scrolling)  
- Priority label (High / Medium / Low) with color indicator  

---

## 📂 Folder Structure

Smart-To-Do-List/
│
├── index.html # Full project (HTML + CSS + JS combined)
└── Assets/
└── icon.jpeg # App icon used in navbar


> ✅ No external `.css` or `.js` files required — everything is inside **index.html**.

---

## 🔧 Code Architecture (How It Works)

| Component | Description |
|-----------|-------------|
| **Task Storage** | All tasks stored in `LocalStorage` as JSON |
| `renderTasks()` | Dynamically updates both sections (Active + Completed) |
| `saveTasks()` | Stores updated task list into LocalStorage |
| `showToast()` | Shows success animation when marking task completed |

---

## ▶️ How to Run

1. Download / Clone the project
2. Open `index.html` in any browser

> ✅ No installations required  
> ✅ Works offline  
> ✅ Runs on any browser  

---

## 📚 Learning Outcomes

While building this project, I learned:

- DOM manipulation using JavaScript & jQuery
- CRUD operations (Create, Read, Update, Delete)
- LocalStorage usage for data persistence
- Event-driven programming
- Responsive UI designing with Bootstrap

---

## 🔮 Future Enhancements

| Upgrades | Description |
|----------|-------------|
| ⏰ Reminder notifications | Alert before deadline |
| 📊 Task Analytics Dashboard | Track daily/weekly task productivity |
| ☁ Cloud sync with login | Use same tasks on multiple devices |

---

> “Productivity begins with good task management.”

---

🌟 *If you like this project, don't forget to star the repository!*  
