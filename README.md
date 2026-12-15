
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.responses import HTMLResponse
from pathlib import Path
import json

app = FastAPI()
users = {}
messages = []
connections = {}

@app.get("/")
async def home():
    return HTMLResponse(
        Path("index.html").read_text(encoding="utf-8")
    )

@app.post("/register")
async def register(data: dict):
    username = data.get("username", "").strip()
    if not username:
        return {"error": "Введите имя"}
    if username in users:
        return {"error": "Такой пользователь уже есть"}
    users[username] = True
    return {"ok": True, "username": username}

@app.get("/messages")
async def get_messages():
    return messages[-100:]

@app.websocket("/ws/{username}")
async def websocket_endpoint(ws: WebSocket, username: str):
    await ws.accept()
    connections[username] = ws
    try:
        while True:
            text = await ws.receive_text()
            message = {
                "username": username,
                "text": text
            }
            messages.append(message)

            for connection in list(connections.values()):
                await connection.send_json(message)

    except WebSocketDisconnect:
        connections.pop(username, None)
