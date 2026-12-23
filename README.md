<div align="center">

<img src="assets/images/tit-logo.webp" alt="TIT logo" width="360">

# 🧭 TIT Bhopal Campus Navigation

### Technocrats Institute of Technology, Bhopal

**Campus locations + the graph algorithms behind route finding**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Website-318616?style=for-the-badge)](https://sanjay-devo.github.io/tit-campus-navigation/)

![HTML5](https://img.shields.io/badge/HTML5-f8cb46?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-318616?style=flat-square&logo=css3&logoColor=white)
![No JavaScript](https://img.shields.io/badge/JavaScript-none-5d5d5d?style=flat-square)
![Responsive](https://img.shields.io/badge/Responsive-all%20devices-5d5d5d?style=flat-square)

`Slide 1 / 10`

</div>

---

## 📌 Slide 2 — Problem Statement

> New students and visitors at TIT Bhopal often don't know **where** important places are, or **how** to get from one place to another.

**Goal:** a simple, fast, responsive page that

- lists the key campus locations with verified information
- shows how places connect as a **navigation graph**
- explains the algorithms that apps use to find routes

`Slide 2 / 10`

---

## 🎯 Slide 3 — Objectives

| # | Objective |
|---|-----------|
| 1 | Show 9 key campus locations as clean info cards |
| 2 | Model the campus as a **graph** (nodes + weighted edges) |
| 3 | Explain **BFS, DFS, Dijkstra, Shortest Path** with examples |
| 4 | Work on every screen: desktop, laptop, tablet, mobile |
| 5 | Use **only HTML + CSS** (no JS, no backend, no database) |

`Slide 3 / 10`

---

## 🛠️ Slide 4 — Tech Stack

| Layer | Used |
|-------|------|
| Structure | **HTML5** (semantic tags) |
| Styling | **CSS3**: Flexbox, Grid, Media Queries |
| Route map | Inline **SVG** with real campus photos as nodes |
| Images | Real TIT logo + campus photos in `assets/images/` (WebP) |
| Design | Blinkit design.md: yellow `#f8cb46` banners, leaf green `#318616` actions, soft 12px tiles |
| Font | Be Vietnam Pro (open match for Okra) |
| Hosting | **GitHub Pages** |
| JavaScript / Backend | ❌ None |

`Slide 4 / 10`

---

## 🗂️ Slide 5 — Website Sections

```
┌──────────────────────────────────────────────┐
│  Header  →  official TIT logo (no menu bar)   │
├──────────────────────────────────────────────┤
│  01  Home              intro + campus facts   │
│  02  Campus Locations  9 location cards       │
│  03  Route Map         photo graph + steps    │
│  04  Core Algorithms   BFS · DFS · Dijkstra · │
│                        Shortest Path          │
│  05  About             project + sources      │
└──────────────────────────────────────────────┘
```

`Slide 5 / 10`

---

## 🏫 Slide 6 — Campus Locations

| Code | Location | Key verified info |
|------|----------|-------------------|
| MG | Main Gate | Anand Nagar, in front of Hathaikheda Dam, BHEL, Bhopal 462021 |
| AD | Administrative Block | Director: Dr. Vikas Gupta · Admission: +91 755 2751679 |
| AC | Academic Blocks | 337 smart classrooms, 26 seminar halls *(Group)* |
| CS | CSE Department | HOD: Dr. Kiran Pandey · Red Hat Academy tie-up |
| LB | Library | 48,000+ books · 6,950 sq. ft. · DELNET |
| CL | Computer Labs | 5,915 computers · 552 Mbps leased line *(Group)* |
| CN | Canteen | Centrally located, spacious seating |
| AU | Auditorium | Seats 1,500 students *(Group)* |
| PK | Parking Area | 115-bus campus fleet *(Group)* |

> *(Group)* = figure published for the whole TIT Group campus.

`Slide 6 / 10`

---

## 🕸️ Slide 7 — Campus Route Map

Each **photo = a place (node)**, each **line = a walkable link (edge)**, each **number = walking cost (weight)**.
The **green path** with step numbers 1→5 is the shortest walk: Main Gate → Admin Block → Academic Blocks → CSE Dept → Computer Labs = **7**.

```
        Canteen ──2── Library
        /     \          /
       2       3        2
      /         \      /
 Auditorium   Academic Blocks ──1── CSE Dept
      \             |                  |
       5            2                  1
        \           |                  |
         └──── Admin Block        Computer Labs
                    |
                    3
                    |
 Parking ──2── Main Gate
```

> A teaching model, not a surveyed map.

`Slide 7 / 10`

---

## ⚙️ Slide 8 — Core Algorithms

| Algorithm | Data structure | Idea | Example from Main Gate |
|-----------|---------------|------|------------------------|
| **BFS** | Queue (FIFO) | Visit level by level | L1: Parking, Admin → L2: Academic, Auditorium → … |
| **DFS** | Stack / recursion | Go deep, then backtrack | Main Gate → Parking → *back* → Admin → Academic → CSE → Labs … |
| **Dijkstra** | Priority by distance | Pick nearest unvisited, relax edges | Labs = 7, Canteen = 8, Auditorium = 8 |
| **Shortest Path** | Parent links | Trace back from destination | Main Gate → Admin → Academic → CSE → Labs = **7** |

`Slide 8 / 10`

---

## 📱 Slide 9 — Responsive & Accessible

| Screen | Layout |
|--------|--------|
| 🖥️ Desktop (>1020px) | 3-column tiles, graph + side panel, top nav |
| 💻 Laptop (≤1020px) | 2-column tiles, graph full width |
| 📲 Tablet (≤820px) | photo on top of the hero, single-column algorithms |
| 📱 Mobile (≤600px) | 1 column, portrait (vertical) route map |
| 📱 Small phones (≤380px) | stacked info rows, no horizontal scroll |

**Accessibility:** semantic HTML · skip link · proper headings · visible keyboard focus · SVG with title/description · visible green focus ring · 44px+ touch targets.

`Slide 9 / 10`

---

## 🚀 Slide 10 — Run & Project Info

**Live:** https://sanjay-devo.github.io/tit-campus-navigation/

**Run locally:** download the repo and open `index.html` in any browser.

```
tit-campus-navigation/
├── index.html        → all content
├── style.css         → all styling + media queries
├── README.md         → this presentation
└── assets/images/    → TIT logo + real campus photos
```

| | |
|---|---|
| **Project** | TIT Bhopal Campus Navigation |
| **Institution** | Technocrats Institute of Technology, Bhopal |
| **Purpose** | Help students and visitors find campus places and learn route-finding algorithms |
| **Sources** | [technocratsbhopal.net](https://technocratsbhopal.net/) · [technocratsgroup.edu.in](https://technocratsgroup.edu.in/) · photos: [Collegedunia TIT gallery](https://collegedunia.com/college/15442-technocrats-institute-of-technology-tit-bhopal/gallery) |

<div align="center">

### 🙏 Thank You

`Slide 10 / 10`

</div>
