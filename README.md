# Real-Time Collaborative Code Editor

## Overview
This project is a real-time collaborative code editor that enables multiple users to write, edit, and synchronize code simultaneously. It provides a seamless multi-user experience through low-latency communication and room-based collaboration.

The application is designed to simulate a shared coding environment where participants can join a session, make changes in real time, and view updates instantly across all connected clients.

---

## Features

- Real-time code synchronization across multiple users  
- Room-based collaboration for isolated coding sessions  
- Low-latency communication using WebSockets  
- Live updates without requiring manual refresh  
- Simple and intuitive user interface  
- Multi-user session handling  

---

## Architecture

The system follows a client-server architecture:

- The frontend provides the code editor interface and handles user interactions  
- The backend manages WebSocket connections and event broadcasting  
- A room-based mechanism ensures that updates are shared only among relevant users  

Real-time communication is achieved through event-driven message passing between clients and the server.

---

## Tech Stack

### Frontend
- HTML, CSS, JavaScript  
- Code editor integration (e.g., Monaco Editor or similar)

### Backend
- Node.js  
- Express.js  
- Socket.IO (for real-time communication)

---

## How It Works

1. A user creates or joins a room using a unique identifier  
2. The server establishes a WebSocket connection  
3. Any code change made by a user is emitted as an event  
4. The server broadcasts the update to all users in the same room  
5. All connected clients update their editor state in real time  

---

## Installation and Setup

### Prerequisites
- Node.js installed on your system  

### Steps

```bash
git clone https://github.com/sahiithiii/real-time-code-editor.git
cd real-time-code-editor
npm install
