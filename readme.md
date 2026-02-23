# 🐰 Bunny Hop – Mini Canvas Game

A retro-style browser game built using HTML5 Canvas and Vanilla JavaScript.  
Control the bunny, catch carrots 🥕 to gain points, and avoid bombs 💣 to survive.

Designed with a soft pastel console UI and pixel-inspired aesthetic.

---

## 🚀 Live Preview

> https://revanyangel.github.io/Bunny-mam-wortel/


<p align="center">
  <img src="preview.png" width="300">
</p>

---

## 🎮 Game Overview

Bunny Hop is a simple reflex-based arcade game where:

- The player controls a bunny
- Carrots fall from the top (increase score)
- Bombs fall randomly (end the game)
- Difficulty increases as score grows

The game runs entirely in the browser using HTML Canvas.

---

## ✨ Features

- 🎯 Score tracking system
- 🥕 Random carrot spawn (80%)
- 💣 Random bomb spawn (20%)
- 📈 Progressive difficulty scaling
- 🖥 Keyboard controls (Arrow keys)
- 📱 Touch support (mobile friendly)
- 🕹 Retro console UI design
- ✨ Scanline visual effect
- 🔁 Restart system with overlay screen

---

## 🛠 Tech Stack

- **HTML5** – Structure
- **CSS3** – UI styling & retro theme
- **JavaScript (Vanilla)** – Game logic
- **HTML5 Canvas API** – Rendering system

No frameworks. No libraries.

---


All styling and JavaScript logic are embedded directly inside the HTML file.

---

## 🧠 How It Works

### 1️⃣ Game Start
- Overlay screen appears
- Player clicks START
- Score resets
- Game loop begins using `requestAnimationFrame()`

### 2️⃣ Player Control
- Move left → ArrowLeft
- Move right → ArrowRight
- On mobile: tap left/right side of screen

### 3️⃣ Item System
- Every ~60 frames, a new item spawns
- 80% chance: 🥕 Carrot
- 20% chance: 💣 Bomb
- Items fall downward with speed scaling

### 4️⃣ Collision Detection
Simple box collision logic:
- Catch carrot → +1 score
- Hit bomb → Game Over

### 5️⃣ Difficulty Scaling
Speed increases every 10 points:

---

## 🎯 Controls

### Desktop
- ⬅ Left Arrow
- ➡ Right Arrow

### Mobile
- Tap left or right half of the screen

---

## 🖥 How to Run

1. Download the file
2. Open `index.html` in your browser
3. Click START
4. Survive as long as you can

No installation required.

---

## 📌 Concepts Practiced

- Canvas rendering
- Game loop with `requestAnimationFrame`
- Object-oriented structure (Item class)
- Collision detection
- Game state management
- Progressive difficulty scaling
- Touch event handling

---

## 🎨 Design Notes

- Retro console-inspired layout
- Pastel color palette
- Scanline effect overlay
- Pixel-style font (VT323)

---

## 👤 Author

Mini arcade project built for frontend practice.