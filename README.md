# MUSÉA

A platform for a music academy and its store, live at **[museamusic.com](https://museamusic.com)**.

![The MUSÉA store](assets/store.png)

> This is a case study. The code is private because the site is in use.

## What it does

**Academy**
- Courses, enrollment and lesson schedules
- Homework and tuition payments
- A dashboard for each role: administrators, instructors, students and customers

**Store**
- Products, categories and stock control
- Guest checkout with cash on delivery
- Order approval by the team

The site works in English and Arabic, with a light and a dark theme.

![Choosing a lesson format](assets/lessons.png)

## How it works

```mermaid
flowchart LR
    V[Visitor or student] -->|HTTPS| N[Nginx]
    N --> P[PHP app]
    P <--> D[(MariaDB)]
    D --> B[Backups]
```

It runs on a Linux server that I set up, secured and maintain, with HTTPS, backups and monitoring. I deploy it with Dokploy.

## Tech

React · JavaScript · PHP · MariaDB · Nginx · Linux · Dokploy

---

Built by [Hussein Al Nemer](https://github.com/HusseinNemer) · [heliocastle.com](https://heliocastle.com)
