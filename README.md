# MUSÉA

A platform for a music academy and its store in Baalbek, Lebanon. It is live at **[museamusic.com](https://museamusic.com)**.

![The MUSÉA home page](assets/home.png)

The code is private because the site is in use.

## What it does

**Academy**
- Pages for piano, oud, guitar and vocals, with prices, levels and schedules
- Lessons in person or online, private or in a group
- Enrollment and lesson schedules
- Homework and tuition payments
- A dashboard for each role: administrators, instructors, students and customers

**Store**
- Products, categories and stock control
- Guest checkout with cash on delivery
- Order approval by the team

The site works in English and Arabic, with a light and a dark theme.

| Courses | Arabic version |
|:--|:--|
| ![Choosing an instrument](assets/courses.png) | ![The Arabic home page](assets/arabic.png) |
| **Store** | **Lesson formats** |
| ![The store](assets/store.png) | ![Choosing a lesson format](assets/lessons.png) |

## Security

- Every page uses HTTPS, and browsers are told to never use plain HTTP
- A content security policy limits which scripts and files can load
- Other sites cannot show it inside a frame
- Private pages are kept out of search engines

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
