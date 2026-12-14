<div align="center">

# 🖥️ Aliyans OS

**A complete virtual operating system that runs inside your browser.**
Built to teach how an OS *actually works* — scheduling, memory, deadlocks, processes, files, a real shell and more.

![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3-38bdf8?logo=tailwindcss&logoColor=white)
![Backend](https://img.shields.io/badge/backend-none-success)
![Network](https://img.shields.io/badge/external%20APIs-none-success)
![Tests](https://img.shields.io/badge/tests-133%20passing-brightgreen)

*No backend. No external APIs. No ads. Everything is stored in your browser (`localStorage`).*

</div>

---

## 📖 Table of contents
1. [What is this?](#-what-is-this)
2. [Quick start](#-quick-start)
3. [Feature overview](#-feature-overview)
4. [The learning labs](#-the-learning-labs)
5. [Terminal and C++](#-terminal-and-c)
6. [Everyday apps and games](#-everyday-apps-and-games)
7. [Desktop experience](#-desktop-experience)
8. [Security and login](#-security-and-login)
9. [Keyboard shortcuts](#-keyboard-shortcuts)
10. [Project structure](#-project-structure)
11. [Testing](#-testing)
12. [How the simulation is honest](#-how-the-simulation-is-honest)
13. [Known limitations](#-known-limitations)
14. [Demo ideas for a class](#-demo-ideas-for-a-class)
15. [Roadmap](#-roadmap)
16. [Tech stack](#-tech-stack)

---

## 🎯 What is this?

Aliyans OS is a desktop-style operating system simulator for **university OS courses and for teaching kids** how computers work.
You get a full desktop (windows, taskbar, Start menu, widgets, login screen) plus interactive labs that run the *real algorithms* from the textbook, and a Linux-like terminal with **164 commands**.

Everything that is only an approximation (hardware numbers, network commands) is clearly labelled **SIMULATED**, so learners are never misled.

## 🚀 Quick start

**Requirements:** [Node.js](https://nodejs.org) 18 or newer.

```bash
git clone https://github.com/<your-username>/aliyans-os.git
cd aliyans-os
npm install
npm run dev
```

Open the address that Vite prints (usually `http://localhost:5173`).

**Windows shortcut:** double-click `run.bat`. It installs dependencies (first time only) and starts the app.

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check + production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run typecheck` | TypeScript check only |
| `npm test` | Run all test suites (133 tests) |

On first launch you create an **administrator account** (password rules apply). That is the only setup.

## ✨ Feature overview

| Area | Highlights |
|---|---|
| **Desktop** | Draggable/resizable windows, snapping, minimize animation, taskbar on any edge, auto-hide, widgets, wallpapers, right-click menu |
| **Labs** | CPU Scheduling, Memory, Deadlock (Banker's), Kernel (fork/exec/wait) |
| **Terminal** | 164 commands, pipes, redirects, jobs, `sudo`, `apt`, `systemctl`, `man` with "how it works" |
| **C++ Terminal** | Own C++ interpreter, runs a teaching subset with line-numbered errors |
| **Apps** | Calculator, Notes, Calendar, Clock, Paint, Image Viewer, Music (offline), Games |
| **System** | Task Manager, Dashboard, System Monitor, Log Viewer, File Explorer |
| **Personalise** | Theme packs, text size, high contrast, reduce motion, animated wallpaper, sounds, welcome tour |
| **Security** | Hashed passwords, lockout, idle auto-lock, multiple accounts |

## 🧪 The learning labs

### CPU Scheduling Lab
- **FCFS, SJF, SRTF, Round Robin, Priority** (preemptive option)
- Animated Gantt chart, waiting / turnaround / response time with averages
- *Compare all* algorithms side by side, import live processes from the Task Manager
- After running: **"Run in C++ Terminal"** shows easy C++ code for your exact inputs

### Memory Lab
- First / Best / Worst Fit with split, coalesce and compaction
- Fixed-partition comparison
- Paging with logical → physical address translation
- Page replacement: **FIFO, LRU, Optimal** (Belady's anomaly reproduced)

### Deadlock Lab
- **Banker's algorithm**: safety check, safe sequence, resource-request test
- Deadlock **detection**, wait-for graph, **recovery** by terminating a victim
- Editable matrices and presets, plus generated C++ code for the current inputs

### Kernel Simulator
Step through `fork()` → `exec()` → `wait()` → zombie → reaped, with the C code line, a process table (PID, PPID, state) and a plain-language reason for each step.

### Task Manager and Dashboard
Create, pause, resume and end processes with priority, states, CPU and memory. The Dashboard and System Monitor show live charts (per-core CPU, memory, busiest processes).

## 💻 Terminal and C++

### Linux-like shell
A bash-style engine with:
- pipes `|`, redirects `> >> <`, `&&`, `||`, `;`, variables, `$(...)`, globs, history, Tab completion
- background jobs (`&`, `jobs`, `fg`, `bg`), `sudo`, `/proc`, `systemctl`, `apt`
- `man <command>` pages with a **"HOW IT WORKS"** section, and `explain <command>`
- Commands that cannot be real in a browser (`ping`, `curl`, `lspci`, …) print output labelled `# simulated output`

### C++ Terminal (own interpreter)
Write, run and save C++ in the browser. Supports variables, loops, functions, recursion, arrays, `vector`, `queue`, `stack`, `pair`, `string`, `struct`/`class` (constructors, init lists), lambdas, `sort`, `cin`/`cout`/`printf`.
Errors look like a compiler's (missing `;`, undeclared name, with line numbers) plus runtime guards (divide by zero, out-of-range, infinite loop/recursion).
From the shell: `g++ file.cpp -o prog` then `./prog` (pipe input: `echo 5 | ./prog`).

> Not supported (a clear message is shown): pointers, templates, `map`/`set`/`list`/`deque`/`priority_queue`, `new`/`delete`, `try`/`throw`.

## 🧰 Everyday apps and games

| App | Notes |
|---|---|
| **File Explorer** | Icon grid + details view, drag & drop, copy/cut/paste, 100 MB simulated volume, double-click opens in the right app |
| **Calculator** | Basic + scientific, keyboard input, history |
| **Notes** | Auto-save, search, export to Documents as `.txt` |
| **Calendar** | Month view with events |
| **Clock** | Clock, stopwatch with laps, countdown timer |
| **Paint** | Pen, eraser, colours, undo, saves PNG to Pictures |
| **Image Viewer** | Open images from Files or import from your computer |
| **Music** | **Fully offline**: tunes generated live with WebAudio + your own audio files. No internet, no ads |
| **Games** | Snake, 2048, Tetris (touch pad on phones, best scores saved) |
| **Log Viewer** | Sign-ins, notifications, shell history. Passwords are never logged |

## 🎨 Desktop experience

- **Taskbar:** bottom / top / left / right, small / medium / large, floating or docked, **auto-hide** (`Ctrl+Alt+B`)
- **Desktop icons:** hidden by default; choose exactly which apps appear, plus size and style (rounded, flat, outline)
- **Widgets:** analog clock, digital clock, calendar, CPU & memory, sticky note. Right-click the desktop or use Settings. Drag to move; positions are saved
- **Start menu quick settings:** sounds, volume, light/dark, taskbar position
- **Theme packs**, wallpapers (including an animated starfield), text size, high contrast, reduce motion
- **Interface sounds** (off by default, generated in the browser)
- **Welcome tour** for first-time users; turn off with *Show hints and descriptions*

## 🔐 Security and login

- Passwords stored only as **salted PBKDF2-SHA256** hashes (150,000 iterations, WebCrypto)
- Constant-time comparison; unknown users take the same time as known ones
- Lockout: 3 free tries, then 5 s, 10 s, 20 s … up to 5 minutes (kept across reloads)
- Password policy: 8+ characters, no common passwords, must not contain the username
- Lock screen, idle auto-lock, multiple accounts, change password, forgot password → factory reset

> ⚠️ **Honest note:** this is a browser-only simulator. Anyone with access to the browser profile can read `localStorage`, so this protects the *simulation*, not real secrets. Do not reuse a real password.

## ⌨️ Keyboard shortcuts

Press **`?`** on the desktop for the full list. Highlights:

| Keys | Action |
|---|---|
| `Ctrl+Alt+T` | Terminal |
| `Ctrl+Alt+F` | File Explorer |
| `Ctrl+Alt+C` | C++ Terminal |
| `Ctrl+Alt+L` | Lock |
| `Ctrl+Alt+B` | Toggle taskbar auto-hide |
| `Alt+←` / `Alt+→` | Snap window to left / right half |
| `Alt+↑` / `Alt+↓` | Maximize toggle / minimize |
| `Ctrl+Alt+↑` / `↓` | Cycle windows |

## 🗂️ Project structure

```
aliyans-os/
├── index.html
├── run.bat                  # Windows one-click start
├── src/
│   ├── App.tsx              # desktop, login overlay, global hooks
│   ├── store.ts             # main Zustand store (windows, processes, files, prefs)
│   ├── authStore.ts         # accounts, sessions, lockout
│   ├── apps/                # one file per app (labs, terminal, games, …) + registry.tsx
│   ├── components/          # Taskbar, Window, Desktop, Widgets, LoginScreen, Extras
│   └── lib/
│       ├── scheduling.ts    # CPU scheduling algorithms
│       ├── memory.ts        # allocation, paging, page replacement
│       ├── deadlock.ts      # Banker's, detection, recovery
│       ├── auth.ts          # PBKDF2 hashing, password policy
│       ├── fs.ts            # virtual file system
│       ├── shell/           # shell engine + command groups
│       ├── cpp/             # lexer, parser, checker, interpreter, code generators
│       ├── games/logic.ts   # pure game logic (tested)
│       └── sound.ts, layout.ts, log.ts, sim.ts
└── tests/                   # algorithms, shell, auth, cpp, games
```

**Adding an app:** create `src/apps/MyApp.tsx`, then add one entry to the list in `src/apps/registry.tsx` (id, title, icon, gradient, size, component). It shows up in the Start menu, taskbar and desktop-icon chooser automatically.

## ✅ Testing

```bash
npm test
```

| Suite | Tests | Covers |
|---|---|---|
| `algorithms` | 30 | scheduling, allocation, paging, page replacement, Banker's, detection |
| `shell` | 41 | pipes, redirects, jobs, file commands, `g++` |
| `auth` | 15 | hashing, policy, lockout, accounts |
| `cpp` | 42 | interpreter, errors, and generated C++ **matches** the TypeScript algorithms on 200+ random inputs |
| `games` | 5 | 2048 moves, Tetris collisions/line clear, Snake |

Verified textbook results: Banker's (A=10, B=5, C=7) safe sequence **P1, P3, P0, P2, P4**; page replacement (3 frames, classic string) **FIFO 15 / LRU 12 / OPT 9** faults.

## 🧭 How the simulation is honest

| Real | Simulated (and labelled) |
|---|---|
| Scheduling, memory and deadlock algorithms | CPU / RAM / network numbers on the Dashboard |
| The shell engine, pipes, redirects, file system | `ping`, `curl`, `lspci`, hardware commands |
| The C++ interpreter and generated C++ code | Per-core CPU split in System Monitor |
| Password hashing | Output of `ls` in the Kernel Simulator (example) |

## ⚠️ Known limitations

- C++ interpreter is a teaching subset (see above), not a full compiler
- Data lives in your browser's `localStorage` (about 5 MB): large images/audio will not fit
- Clearing browser data erases the OS; use the in-app factory reset to start fresh
- Mobile layout is basic; the desktop experience is designed for laptops
- Windows keep their position when you move the taskbar; drag one back if it ends up at an edge

## 🛣️ Roadmap

- [ ] Mobile layout (full-screen windows)
- [ ] Sound packs and richer themes
- [ ] More live-wallpaper choices
- [ ] Semaphore / producer-consumer lab
- [ ] Process visualiser and boot sequence
- [ ] More games and a code-editor syntax theme

## 🎓 Demo ideas for a class

1. Terminal: `spawn render 512 8 60`, then `ps` / `top`. The process appears in Task Manager and the Dashboard.
2. Task Manager → create processes → CPU Scheduling Lab → **Import live** → **Compare all**.
3. Deadlock Lab: load the textbook preset, request `P1 (1,0,2)`, then **Run in C++ Terminal**.
4. Kernel Simulator: step through fork → exec → wait and discuss zombies.
5. Terminal: `mkdir demo`, `echo hello > demo/a.txt`, then see it in File Explorer.

## 🧱 Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · Framer Motion · Recharts · Zustand (persist) · Lucide icons · WebCrypto · WebAudio · `tsx` for tests.

---

<div align="center">

Made for learning. If this helped you, give the repo a ⭐

</div>
