# Users Management REST API (Flask)

This project is a simple REST API built using **Python + Flask** to manage a list of users stored in memory.  
You can perform CRUD operations like **GET, POST, PUT, DELETE** on user data.

---

## 🚀 Features

- Get all users  
- Get user by ID  
- Create a new user  
- Update existing user  
- Delete a user  
- Data stored in memory (no database required)

---

## 📂 Project Structure

```
project-folder/
│── app.py
└── README.md
```

---

## 🛠 Requirements

Make sure you have **Python 3 installed**, then install Flask:

```bash
pip install flask
```

---

## ▶ Running the Server

Run the application using:

```bash
python app.py
```

Server starts at:

```
http://127.0.0.1:5000/
```

---

## 📌 API Endpoints

| Method | Endpoint              | Description              |
|--------|----------------------|--------------------------|
| GET    | `/users`             | Get all users           |
| GET    | `/users/<id>`        | Get user by ID          |
| POST   | `/users`             | Add new user            |
| PUT    | `/users/<id>`        | Update user details     |
| DELETE | `/users/<id>`        | Delete user             |

---

## 🧪 Sample JSON Data

### ➤ POST (Create User)  
`POST http://127.0.0.1:5000/users`

```json
{
  "id": 3,
  "name": "Bob",
  "email": "bob@example.com"
}
```

---

## 📄 License

This project is free to use for learning and development purposes.
