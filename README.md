<div align="center">

  <a href="https://satyamkrjha.site">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&width=720&lines=Explore%20the%20Folk%20%26%20Classical%20Music%20of%20India.;Interactive%20SVG%20Map%20%2B%20Howler.js%20%2B%20Zustand%20%2B%20Supabase.;Built%20by%20Satyam%20Kumar%20Jha." alt="Typing SVG" />
  </a>

  <br />

  <a href="https://satyamkrjha.site">
    <img src="https://img.shields.io/badge/PORTFOLIO-SATYAMKRJHA.SITE-6C63FF?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://senostudio.in">
    <img src="https://img.shields.io/badge/SENO_STUDIO-SENOSTUDIO.IN-1F2937?style=for-the-badge&logo=googlechrome&logoColor=white" alt="SENO Studio" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Tech Badge" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="Tech Badge" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="Tech Badge" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tech Badge" />
  <img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Tech Badge" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Tech Badge" />

</div>

---

<h2 align="center">✦ What is SUR-SANSAR?</h2>

```text
███████╗██╗   ██╗██████╗       ███████╗ █████╗ ███╗   ██╗███████╗ █████╗ ██████╗ 
██╔════╝██║   ██║██╔══██╗      ██╔════╝██╔══██╗████╗  ██║██╔════╝██╔══██╗██╔══██╗
███████╗██║   ██║██████╔╝█████╗███████╗███████║██╔██╗ ██║███████╗███████║██████╔╝
╚════██║██║   ██║██╔══██╗╚════╝╚════██║██╔══██║██║╚██╗██║╚════██║██╔══██║██╔══██╗
███████║╚██████╔╝██║  ██║      ███████║██║  ██║██║ ╚████║███████║██║  ██║██║  ██║
╚══════╝ ╚═════╝ ╚═╝  ╚═╝      ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝
```

> **Sur-Sansar** (*Bharat Ke Sur*) is an interactive cultural discovery platform built with **Next.js**, **Howler.js**, **Zustand**, and **Supabase**. Click any Indian state or union territory on the interactive SVG map to listen to its regional folk and classical music tradition.

---

## 🎯 Core Highlights

| 🗺️ Interactive India Map | 🎵 Howler Audio Engine | 🌐 Community Rooms |
| :---: | :---: | :---: |
| Clickable, hover-responsive SVG map powered by `@svg-maps/india` covering states & UTs. | Seamless playback, queue sync, and floating audio controls managed via Zustand. | Synchronized listening rooms (`/community/[roomId]`) backed by Supabase. |

---

## 🛠️ Features

- **Regional Sound Discovery:** Click any state in `IndiaMap` to open `StatePanel` and stream its local musical heritage
- **Floating Audio Player:** Smooth track transitions and playback state without overlapping streams
- **Synchronized Community Rooms:** Real-time room hooks (`useRoom`, `usePlayerSync`, `useQueueSync`) for listening together
- **Automated Track Maintenance:** GitHub Actions workflow (`fetch-music.yml`) and dead-link detector hook

---

## ⚡ Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Audio & State:** Howler.js, Zustand
- **UI & Map:** Tailwind CSS, Framer Motion, Lucide React, `@svg-maps/india`
- **Backend:** Supabase (`@supabase/supabase-js`)

---

## 🗂️ Project Structure

```text
SUR-SANSAR/
├── app/
│   ├── community/[roomId]/ # Live shared listening rooms
│   └── page.tsx            # Interactive India map & discovery view
├── components/
│   ├── map/                # IndiaMap & StatePath SVG components
│   ├── panel/              # StatePanel regional info drawer
│   └── player/             # AudioPlayer controls
├── hooks/                  # Player sync, queue sync & dead-link hooks
└── lib/                    # Supabase client & queries
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/sa50tyam11/SUR-SANSAR.git
cd SUR-SANSAR
npm install
npm run dev
```

---

## 👨‍💻 Made By

<div align="center">

### **Satyam Kumar Jha**
*Full-Stack Developer & Founder of SENO Studio*

<a href="https://satyamkrjha.site">
  <img src="https://img.shields.io/badge/Visit_Portfolio-satyamkrjha.site-6C63FF?style=for-the-badge&logo=safari&logoColor=white" alt="Satyam Kumar Jha Portfolio" />
</a>
<a href="https://senostudio.in">
  <img src="https://img.shields.io/badge/SENO_Studio-senostudio.in-84CC16?style=for-the-badge&logo=sparkles&logoColor=black" alt="SENO Studio" />
</a>
<a href="https://github.com/sa50tyam11">
  <img src="https://img.shields.io/badge/GitHub-sa50tyam11-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

---

<sub>Crafted with intention by <a href="https://satyamkrjha.site"><b>Satyam Kumar Jha</b></a> · <a href="https://senostudio.in"><b>SENO Studio</b></a></sub>

</div>
