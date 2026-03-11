<div align="center">

<img src="public/images/android-chrome-512x512.png" alt="SwiftShare Logo" width="150" height="150">

# ⚡ SwiftShare

### *Send files instantly between devices*

<p>
Fast and secure <strong>peer-to-peer file sharing</strong> directly in your web browser.
<br>
Inspired by modern wireless sharing technologies like AirDrop.
<br>
Built using <strong>WebRTC, WebSockets, and Node.js</strong>.
<br><br>

<a href="https://github.com/Satyam-Mishra-1/SwiftShare/issues">Report Bug</a>
· <a href="https://github.com/Satyam-Mishra-1/SwiftShare/issues">Request Feature</a>

</p>

</div>

---

# 🚀 SwiftShare

**SwiftShare** is a fast and secure **peer-to-peer file sharing web application** that allows users to instantly transfer files between devices without uploading them to a server.

It works directly in the **browser** and enables seamless file sharing between **phones, laptops, and desktops** on the same network or across the internet.

SwiftShare uses **WebRTC** to establish direct connections between devices and **WebSockets** for device discovery and signaling.

---

# ✨ Features

### 📂 Cross-Platform File Sharing

Transfer files between devices on the same network using peer-to-peer technology.

* Send images, documents, videos, and text.
* Works across Windows, macOS, Linux, Android, and iOS.

---

### ⚡ High-Speed Transfers

Files are transferred **directly between devices** using WebRTC without being stored on a server.

---

### 🌐 Browser Based

No installation required.

Simply open the web application in your browser and start sharing.

---

### 🔐 Secure Peer-to-Peer Transfer

* Files never pass through a cloud server.
* Direct device-to-device communication.
* Improved privacy and speed.

---

### 📡 Internet File Sharing

Users can join **temporary sharing rooms** to send files to devices outside their local network.

---

### 📱 Mobile Friendly

Responsive design works seamlessly on smartphones, tablets, and desktops.

---

# 🖥 Example Use Cases

Send files from:

* 📱 Phone → 💻 Laptop
* 💻 Laptop → 📱 Mobile
* 💻 Linux → 💻 Windows
* 📱 Android → 🍎 iPhone

Share photos, videos, documents, and text **instantly** without installing apps.

---

<img src="docs/pairdrop_screenshot_mobile.gif" alt="SwiftShare Demo" style="width:300px">

---

# 🧠 How SwiftShare Works

SwiftShare uses a **hybrid architecture** combining signaling servers with peer-to-peer communication.

### Connection Flow

1. Devices open SwiftShare in the browser.
2. The Node.js server helps discover nearby devices.
3. WebRTC establishes a **peer-to-peer connection**.
4. Files are transferred **directly between devices**.

This ensures:

* ⚡ Faster transfers
* 🔒 Better privacy
* 📡 Minimal server load

---

# 🛠 Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript (ES6)

### Backend

* Node.js
* WebSockets

### Core Technologies

* WebRTC
* Progressive Web App (PWA)
* IndexedDB
* Peer-to-Peer Networking

### Libraries

* zip.js
* cyrb53 hashing
* NoSleep.js
* heic2any

---

# 📂 Project Structure

```
SwiftShare
│
├── public/        # Frontend assets
│   ├── css
│   ├── js
│   └── images
│
├── server/        # Backend server
│
├── docs/          # Documentation
│
├── package.json
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```
git clone https://github.com/Satyam-Mishra-1/SwiftShare.git
cd SwiftShare
```

---

## 2️⃣ Install Dependencies

```
npm install
```

---

## 3️⃣ Start Server

```
npm start
```

---

## 4️⃣ Open in Browser

```
http://localhost:3000
```

Now open the same link on another device connected to the same network to start sharing files.

---

# 🔮 Future Improvements

Planned enhancements for SwiftShare:

* QR code device pairing
* End-to-end encryption
* File transfer progress tracking
* Chat with file sharing
* Desktop and mobile apps
* Drag-and-drop file support
* Multi-device transfer

---

# 🤝 Contributing

Contributions are welcome!

If you want to improve SwiftShare:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

You can also open an issue to suggest improvements.

---

# 📜 License

This project is licensed under the **GPL-3.0 License**.

---

# ⭐ Support

If you like this project, please consider giving it a ⭐ on GitHub.

Your support helps improve the project and build better open-source tools.
