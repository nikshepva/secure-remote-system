# 🔐 Secure Multi-Client Remote System

A secure client-server application built using Python that allows authenticated users to execute commands and transfer files remotely over an encrypted TLS connection.

---

## 🚀 Features

- 🔐 Secure communication using SSL/TLS
- 👥 Multi-client support using threading
- 🔑 User authentication system
- 💻 Remote command execution
- 📁 File upload and download
- 📝 Audit logging of user activities

---

## 🛠️ Technologies Used

- Python
- Socket Programming
- SSL/TLS Encryption
- Multithreading
- JSON

---

## 📂 Project Structure

secure-remote-system/
│── client.py
│── server.py
│── README.md
│── .gitignore

---

## ⚙️ Setup Instructions

### 1. Clone the repository

git clone https://github.com/your-username/secure-remote-system.git  
cd secure-remote-system

---

### 2. Generate SSL Certificate

openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes

---

### 3. Run the Server

python server.py

---

### 4. Run the Client

python client.py

---

## 🔑 Default Credentials

Username: admin  
Password: password123  

---

## ⚠️ Security Limitations

- Plain text password storage
- No command filtering

---

## 👨‍💻 Contributors

- Prarthana Herur
- Abhay Babji
- Nikshep Gowda

---

## 📌 Description

This project was developed as part of a Computer Networks mini project.
