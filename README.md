# 💬 Mini-Chats

A simple and interactive chat application built using **Node.js, Express.js, MongoDB, and EJS**. Mini-Chats allows users to create, view, edit, and delete chat messages through a clean and user-friendly interface.

This project demonstrates the implementation of CRUD (Create, Read, Update, Delete) operations using a full-stack web application.

## 🚀 Features

- **Create Chats:** Add new messages by specifying the sender, receiver, and message.
- **View Chats:** Display all stored chat conversations.
- **Edit Messages:** Update existing chat messages whenever needed.
- **Delete Chats:** Remove unwanted conversations.
- **Database Integration:** Store chat data persistently using MongoDB.
- **Dynamic Rendering:** Generate web pages using EJS templates.
- **RESTful Routing:** Handle different application operations through Express routes.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure of web pages |
| CSS3 | Styling and layout |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | Server and routing |
| MongoDB | Database |
| Mongoose | Database modeling |
| EJS | Dynamic page rendering |
| Method-Override | Support for PUT and DELETE requests |

## 📂 Project Structure

```text
Mini-Chats/
│
├── models/
│   └── chat.js
│
├── views/
│   ├── index.ejs
│   ├── new.ejs
│   └── edit.ejs
│
├── Public/
│   └── style.css
│
├── index.js
├── init.js
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Rutuja-2311/Mini-Chats.git
```

### 2. Navigate to the Project Folder

```bash
cd Mini-Chats
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start MongoDB

Make sure MongoDB is installed and running locally.

The application connects to:

```text
mongodb://127.0.0.1:27017/whatsapp
```

### 5. Run the Application

```bash
node index.js
```

### 6. Open in Browser

Visit:

```text
http://localhost:8080/chats
```

## 🔄 Application Routes

| Method | Route | Description |
|---|---|---|
| GET | `/chats` | Display all chats |
| GET | `/chats/new` | Open the new chat form |
| POST | `/chats` | Create a new chat |
| GET | `/chats/:id/edit` | Open the edit form |
| PUT | `/chats/:id` | Update a chat |
| DELETE | `/chats/:id` | Delete a chat |

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building backend applications using Node.js and Express.js.
- Connecting MongoDB with a web application using Mongoose.
- Implementing CRUD operations.
- Working with RESTful routes.
- Using EJS for dynamic content rendering.
- Managing form submissions and HTTP methods.
- Understanding full-stack application architecture.

## 🔮 Future Improvements

- User authentication and authorization.
- Real-time messaging using Socket.IO.
- One-to-one and group conversations.
- Message timestamps and delivery status.
- Improved responsive UI.
- User profiles and chat history.

## 👩‍💻 Author

**Rutuja**

GitHub: [@Rutuja-2311](https://github.com/Rutuja-2311)

## ⭐ Show Your Support

If you find this project useful or interesting, consider giving this repository a ⭐ on GitHub!

---

*Built with ❤️ as a full-stack web development project.*
