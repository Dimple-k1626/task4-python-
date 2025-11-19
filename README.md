:

📘 Users Management REST API (Flask)

This project is a simple REST API built using Python + Flask to manage a list of users stored in memory.
You can perform CRUD operations like GET, POST, PUT, DELETE on user data.

🚀 Features

Get all users

Get user by ID

Create a new user

Update existing user

Delete a user

Data stored in memory (no database required)

📂 Project Structure
project-folder/
│── app.py
└── README.md

🛠 Requirements

Make sure you have Python 3 installed, then install Flask:

pip install flask

▶ Running the Server

Run the application using:

python app.py


Server starts at:

http://127.0.0.1:5000/

📌 API Endpoints
Method	Endpoint	Description
GET	/users	Get all users
GET	/users/<id>	Get user by ID
POST	/users	Add new user
PUT	/users/<id>	Update user details
DELETE	/users/<id>	Delete user
🧪 Sample JSON Data

➤ POST (Create User)
POST http://127.0.0.1:5000/users

{
  "id": 3,
  "name": "Bob",
  "email": "bob@example.com"
}

📎 Full Code
from flask import Flask, request, jsonify

app = Flask(__name__)

# In-memory user list
users = [
    {"id": 1, "name": "John", "email": "john@example.com"},
    {"id": 2, "name": "Alice", "email": "alice@example.com"}
]

# ----------- GET all users -----------
@app.route('/users', methods=['GET'])
def get_users():
    return jsonify(users)

# ----------- GET single user by ID -----------
@app.route('/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    for user in users:
        if user["id"] == user_id:
            return jsonify(user)
    return jsonify({"message": "User not found"}), 404

# ----------- POST: Create new user -----------
@app.route('/users', methods=['POST'])
def create_user():
    new_user = request.get_json()
    users.append(new_user)
    return jsonify({"message": "User added successfully!", "data": new_user}), 201

# ----------- PUT: Update user -----------
@app.route('/users/<int:user_id>', methods=['PUT'])
def update_user(user_id):
    updated_data = request.get_json()
    for user in users:
        if user["id"] == user_id:
            user.update(updated_data)
            return jsonify({"message": "User updated successfully!", "data": user})
    return jsonify({"message": "User not found"}), 404

# ----------- DELETE: Delete user -----------
@app.route('/users/<int:user_id>', methods=['DELETE'])
def delete_user(user_id):
    for user in users:
        if user["id"] == user_id:
            users.remove(user)
            return jsonify({"message": "User deleted successfully!"})
    return jsonify({"message": "User not found"}), 404

# Main entry point
if __name__ == '__main__':
    app.run(debug=True)
