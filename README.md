# real-time-communication
Communication

realtime-chat/
│
├── server/
│   ├── package.json
│   └── index.js
│
├── client/
│   ├── package.json
│   └── src/
│       ├── App.js
│       └── index.js
│
├── .gitignore
└── README.md


---

## Project structure

```
realtime-chat/
│
├── server/
│   ├── package.json
│   └── index.js
│
├── client/
│   ├── package.json
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── App.js
│       └── index.js
│
├── .gitignore
└── README.md
```

---

## Root: .gitignore

```
node_modules/
build/
dist/
.env
client/node_modules/
server/node_modules/
```

---

## Root: README.md

```
# Realtime Chat App

Simple real-time chat app using React (frontend) and Node.js + Socket.IO (backend).

## Run locally

### 1) Start server
cd server
npm install
node index.js

Server runs at http://localhost:5000

### 2) Start client
cd client
npm install
npm start

Client runs at http://localhost:3000

Open two browser tabs and test realtime messaging.
```

---

## server/package.json

```json
{
  "name": "realtime-chat-server",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "socket.io": "^4.7.2"
  }
}
```

---

## server/index.js

```js
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);

// Allow CORS from client
const io = new Server(server, {
  cors: {
    origin: '*',
    methods: ['GET','POST']
  }
});

// Simple health route
app.get('/', (req, res) => {
  res.send('Realtime chat server running');
});

io.on('connection', (socket) => {
  console.log('User connected:', socket.id);

  // join room (optional) - client can emit 'join' with room/name
  socket.on('join', ({ name, room }) => {
    if (room) socket.join(room);
    const who = name || 'Someone';
    const target = room || 'global';
    io.to(room || socket.id).emit('message', `${who} joined ${target}`);
  });

  // receive a message and broadcast
  socket.on('sendMessage', (data) => {
    // data can be { room, name, text }
    if (data && data.room) {
      io.to(data.room).emit('message', { from: data.name || 'Anon', text: data.text, time: Date.now() });
    } else if (typeof data === 'string') {
      io.emit('message', { from: 'Anon', text: data, time: Date.now() });
    } else {
      io.emit('message', data);
    }
  });

  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

## client/package.json

```json
{
  "name": "realtime-chat-client",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "react-scripts": "5.0.1",
    "socket.io-client": "^4.7.2"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

---

## client/public/index.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Realtime Chat</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

---

## client/src/index.js

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

## client/src/App.js

```js
import React, { useEffect, useRef, useState } from 'react';
import { io } from 'socket.io-client';

// Change URL if your server is deployed
const SOCKET_URL = 'http://localhost:5000';

function App() {
  const [name, setName] = useState('');
  const [room, setRoom] = useState('');
  const [msg, setMsg] = useState('');
  const [chat, setChat] = useState([]);
  const socketRef = useRef(null);
  const messagesEndRef = useRef(null);

  useEffect(() => {
    // connect once when component mounts
    socketRef.current = io(SOCKET_URL);

    socketRef.current.on('connect', () => {
      console.log('connected to server', socketRef.current.id);
    });

    socketRef.current.on('message', (m) => {
      setChat((prev) => [...prev, m]);
    });

    return () => {
      socketRef.current.disconnect();
    };
  }, []);

  useEffect(() => {
    // scroll to bottom on new message
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [chat]);

  const handleJoin = () => {
    socketRef.current.emit('join', { name, room });
    setChat((prev) => [...prev, { from: 'System', text: `You joined ${room || 'global'}` }]);
  };

  const handleSend = () => {
    if (!msg.trim()) return;
    const payload = { room: room || null, name: name || 'You', text: msg };
    socketRef.current.emit('sendMessage', payload);
    setChat((prev) => [...prev, { from: 'You', text: msg, time: Date.now() }]);
    setMsg('');
  };

  return (
    <div style={{ maxWidth: 700, margin: '20px auto', fontFamily: 'Arial, sans-serif' }}>
      <h2>Realtime Chat App</h2>

      <div style={{ display: 'flex', gap: 10, marginBottom: 10 }}>
        <input placeholder="Your name" value={name} onChange={(e) => setName(e.target.value)} />
        <input placeholder="Room (optional)" value={room} onChange={(e) => setRoom(e.target.value)} />
        <button onClick={handleJoin}>Join</button>
      </div>

      <div style={{ border: '1px solid #ccc', height: 350, overflowY: 'auto', padding: 10 }}>
        {chat.map((c, i) => (
          <div key={i} style={{ marginBottom: 8 }}>
            <strong>{c.from || c.name || 'Anon'}:</strong> <span>{c.text || c}</span>
            {c.time && (
              <div style={{ fontSize: 11, color: '#666' }}>{new Date(c.time).toLocaleTimeString()}</div>
            )}
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div style={{ display: 'flex', gap: 8, marginTop: 10 }}>
        <input
          style={{ flex: 1 }}
          value={msg}
          onChange={(e) => setMsg(e.target.value)}
          placeholder="Type a message"
          onKeyDown={(e) => { if (e.key === 'Enter') handleSend(); }}
        />
        <button onClick={handleSend}>Send</button>
      </div>

      <div style={{ marginTop: 12, color: '#555' }}>
        Tip: Open this page in two browser tabs to simulate two users.
      </div>
    </div>
  );
}

export default App;
```

---


### Run steps (concise)

1. Terminal 1:

```
cd realtime-chat/server
npm install
node index.js
```

2. Terminal 2:

```
cd realtime-chat/client
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000)

---



