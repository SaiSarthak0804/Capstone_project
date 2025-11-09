# 🖧 Capstone Project – Network File Sharing System

A simple **Client–Server File Sharing Application** built in **C** using **Winsock2**.  
This project allows a client to connect to a server, view available files, and upload or download files seamlessly over a local network.

---

## 🚀 Features

✅ File listing – View all available files on the server  
✅ File download – Download files from the server to your local system  
✅ File upload – Upload local files to the server  
✅ Authentication – Secure login system using username and password  
✅ Robust error handling – Handles failed connections, missing files, etc.  
✅ Cross-platform structure (Windows-based using Winsock2)

---

## ⚙️ Technologies Used

- **Language:** C  
- **Networking Library:** Winsock2  
- **Compiler:** GCC (MinGW / WinLibs)  
- **IDE:** Visual Studio Code  

---

## 🧩 Project Structure

Capstone_project/
│
├── Client.c # Client-side source code
├── Server.c # Server-side source code
├── Client.exe # Compiled client program (Windows)
├── Server.exe # Compiled server program (Windows)
│
├── shared_files/ # Folder used by the server to store shared data
│ ├── text1.txt
│ ├── text2.txt
│ ├── saisarthak.jpg
│ └── SaiSarthak_2241019615_ITER.pdf
│
└── .vscode/ # VS Code configurations
