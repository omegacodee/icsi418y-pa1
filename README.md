# icsi418y-pa1
# Task List App

A lightweight task manager built with vanilla HTML, CSS, and JavaScript — no frameworks or libraries. Built for ICSI 418Y (Software Engineering) at the University at Albany.

## Features

- **Add tasks** with a name and a priority level (Low, Medium, or High)
- **Color-coded priorities** so high-priority work stands out at a glance
- **Mark tasks complete** (and undo) with a single click
- **Delete tasks** you no longer need
- **Input validation** — blank tasks are ignored

## How It Works

Tasks are stored in an in-memory JavaScript array. Each form submission creates a task object (`name`, `priority`, `completed`), and the list is re-rendered from that array whenever a task is added, completed, or deleted, so the UI always reflects the current state.

## Run It

No install or build step needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/omegacodee/icsi418y-pa1.git
   ```
2. Open `index.html` in any web browser.

## Tech Stack

HTML5 · CSS3 · JavaScript (ES6, DOM manipulation)
