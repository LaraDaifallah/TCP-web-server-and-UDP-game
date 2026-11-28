<div align="center">

# 🌐 TCP Web Server & 🎮 UDP Multiplayer Game
### Two networking projects, built from raw Python sockets

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TCP](https://img.shields.io/badge/TCP-web_server-2ecc71?style=for-the-badge)
![UDP](https://img.shields.io/badge/UDP-multiplayer_game-e67e22?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![No dependencies](https://img.shields.io/badge/dependencies-none_(standard_library)-27ae60?style=flat-square)
![Languages](https://img.shields.io/badge/🌍-English_%7C_العربية-4caf50?style=flat-square)
![Course](https://img.shields.io/badge/ENCS3320-Computer_Networks-555?style=flat-square)

**No frameworks, no libraries: an HTTP server that speaks English and Arabic, and a real-time guessing game where every round is a race.**

🌐 [Task 1: Web Server](#-task-1-tcp-web-server) · 🎮 [Task 2: UDP Game](#-task-2-udp-multiplayer-number-game)

</div>

---

## 🌐 Task 1: TCP Web Server

A socket-based HTTP server written from scratch. It serves **English and Arabic pages**, CSS and images, looks files up on request, and answers with proper **403 / 404 error pages**. Every request is logged with the client's address and the response status.

<table>
  <tr>
    <td align="center"><b>🇬🇧 English page</b></td>
    <td align="center"><b>🇵🇸 Arabic page (right to left)</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web-en.jpg" alt="English page served by the TCP server"></td>
    <td><img src="docs/screenshots/web-ar.jpg" alt="Arabic page served by the TCP server"></td>
  </tr>
</table>

### ✨ What it handles

| Request | Response |
| --- | --- |
| 🇬🇧 `/en` | English main page |
| 🇵🇸 `/ar` | Arabic main page |
| 🎨 `.css` files | Stylesheets with the right content type |
| 🖼️ `.png` / `.jpg` files | Images from `imgs/` |
| 🔒 private files | `403 Forbidden` page (English and Arabic) |
| ❓ anything missing | `404 Not Found` page (English and Arabic) |

### ▶️ Run it

Python 3 only, standard library. Run from the task folder so the server can find its pages and images:

```bash
cd task1-tcp-web-server
python server.py
```

Then open 👉 **http://localhost:5239/en** or **http://localhost:5239/ar**. Stop with `Ctrl+C`.

---

## 🎮 Task 2: UDP Multiplayer Number Game

A threaded UDP server and a command-line client. Can you pick a number nobody else has picked, before time runs out? ⏳

### 📜 Rules

- 👥 The game starts once **at least two players** join.
- ⏱️ Each round gives every player **60 seconds** to send a number from **1 to 100**.
- 🚫 A number accepted earlier in the game **can't be used again**.
- ❌ An invalid number or a missed deadline **eliminates** the player.
- 🏁 If two players send the same number, the server goes by **arrival order**, so the faster one wins it.
- 🏆 The game ends when one player (or none) is left, or every number is used.

### 🎬 A real round

Two players, `lara` and `shatha`, both pick **42**. Lara's packet arrives first:

```
=== ROUND 1 ===
[SUBMISSIONS]
lara submitted: 42
shatha submitted: 42
[INVALID] shatha's number is already used or invalid.
[ELIMINATED] shatha has been removed from the game.

[GAME OVER] Winner is: lara
```

### ▶️ Run it

In one terminal, start the server:

```bash
cd task2-udp-game
python server.py
```

In **two or more** other terminals, from the same folder:

```bash
python client.py
```

Enter `127.0.0.1` for a local server and a different username for each player. To play across machines, enter the server machine's IP address and allow **UDP port 5012** through its firewall. Stop clients with `Ctrl+C`; restart the server for a new game.

---

## 🧰 Built with

<div align="center">

![Python](https://img.shields.io/badge/Python_3-standard_library-3776AB?style=flat-square&logo=python&logoColor=white)
![Sockets](https://img.shields.io/badge/TCP_%2B_UDP-sockets-34495e?style=flat-square)
![Threading](https://img.shields.io/badge/threading-synchronization-8e44ad?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-CSS-E34F26?style=flat-square)

</div>

## 📁 Project structure

```
task1-tcp-web-server/
├── server.py        the http server
├── html/            english + arabic pages, 403 and 404 pages
├── css/style.css    page styles
└── imgs/            team avatars and topic image
task2-udp-game/
├── server.py        threaded game server
└── client.py        command-line player
```

---

## 👥 Credits

Task 1: **Lara Daifallah**, **Shatha Abualrub**, and **Alaa Awashra**.

> 📝 This repository keeps the submitted project code. It's an educational implementation meant for local or controlled network demos. IDE settings and virtual environments are excluded.

<div align="center">

<br>

**📡 Packets sent, pages served. Leave a ⭐ if you enjoyed it!**

</div>
