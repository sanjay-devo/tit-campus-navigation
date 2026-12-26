<div align="center">

<img src="assets/images/tit-logo.webp" alt="TIT logo" width="360">

# TIT Bhopal Campus Navigation

### Find any place on campus

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Website-0c831f?style=for-the-badge)](https://sanjay-devo.github.io/tit-campus-navigation/)

![HTML5](https://img.shields.io/badge/HTML5-1f1f1f?style=flat-square&logo=html5&logoColor=f8cb46)
![CSS3](https://img.shields.io/badge/CSS3-1f1f1f?style=flat-square&logo=css3&logoColor=f8cb46)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-0c831f?style=flat-square&logo=github&logoColor=white)

`Slide 1 / 7`

</div>

---

## Slide 2 · Problem Statement

> New students and visitors don't know **where** places are, or **how** to reach them.

**Goal:**

- lists key campus locations
- shows a navigation graph
- explains route-finding algorithms

`Slide 2 / 7`

---

## Slide 3 · Objectives

| # | Objective |
|---|-----------|
| 1 | Show 9 campus locations as info cards |
| 2 | Model campus as a graph |
| 3 | Explain BFS, DFS, Dijkstra |

`Slide 3 / 7`

---

## Slide 4 · Tech Stack

| | |
|---|---|
| **HTML5** | semantic structure, inline SVG route map |
| **CSS** | Grid, Flexbox, media queries |
| **Hosted on GitHub Pages** | [sanjay-devo.github.io/tit-campus-navigation](https://sanjay-devo.github.io/tit-campus-navigation/) |

No JavaScript, no backend, no database.

`Slide 4 / 7`

---

## Slide 5 · Campus Locations

| Code | Location | Key info |
|------|----------|----------|
| MG | Main Gate | Anand Nagar, BHEL |
| AD | Admin Block | Director's office |
| AC | Academic Blocks | 337 smart classrooms\* |
| CS | CSE Department | Red Hat Academy |
| LB | Library | 48,000+ books |
| CL | Computer Labs | 5,915 computers\* |
| CN | Canteen | Central seating |
| AU | Auditorium | 1,500 seats\* |
| PK | Parking | 115-bus fleet\* |

\* Figure published for the whole TIT Group campus.

`Slide 5 / 7`

---

## Slide 6 · Campus Route Map

Each **place = node**, each **line = walkable link**, each **number = walking cost**.
Shortest walk: **Main Gate → Admin → Academic → CSE Dept → Comp. Labs = 7**

```
   Canteen ────2──── Library
    │    \             /
    2     3           2
    │      \         /
 Auditorium  Academic ──1── CSE Dept
      \         │              │
       5        2              1
        \       │              │
         └──── Admin       Comp. Labs
                │
                3
                │
 Parking ──2── Main Gate
```

> A teaching model, not a surveyed map.

`Slide 6 / 7`

---

<div align="center">

## Slide 7 · Thank You

**Live demo:** [sanjay-devo.github.io/tit-campus-navigation](https://sanjay-devo.github.io/tit-campus-navigation/)

Presentation: [`tit-navigation-project.pptx`](tit-navigation-project.pptx)

`Slide 7 / 7`

</div>
