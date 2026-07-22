# BrightPath Admin Dashboard

## Objective
A modern, responsive Admin Dashboard UI built with **Tailwind CSS only**, developed as part of the TechTide Summer Internship 2026 — Week 3, Day 3 assignment. The dashboard is designed for the fictional company **BrightPath Solutions** and demonstrates professional dashboard layout, reusable UI components, and full responsiveness across desktop, tablet, and mobile.

## Features
- **Sidebar navigation** with Dashboard, Users, Projects, Analytics, Messages, Settings, and Logout links
- **Top navigation bar** with company logo, search bar, notification icon, user profile, and a hover-activated profile dropdown (UI only)
- **4 statistic cards**: Total Users, Active Projects, Revenue, Tasks Completed — each with an icon, title, value, and short description
- **Recent Projects table** with 5 projects, showing Client, Status badges, Deadline, and animated progress bars
- **Team Members section** with 4 member cards (profile initials avatar, name, role, email, status badge)
- **Recent Activity feed** with 5 timestamped updates
- **Bonus challenge completed:** Collapsible sidebar (pure CSS, no JavaScript) + progress bars in the projects table

## Tailwind Components Used
- **Flexbox** — navbar, sidebar items, card headers, activity list rows
- **Grid** — stats cards, team member cards, responsive page sections
- **Responsive breakpoints** — `sm:`, `md:`, `lg:` used throughout for sidebar visibility, table overflow, grid column counts
- **Typography utilities** — `font-bold`, `tracking-wider`, `uppercase`, `text-xs` → `text-2xl`
- **Color utilities** — a light, professional palette using slate neutrals with a custom `brand` (teal/blue) accent color
- **Spacing utilities** — `p-`, `px-`, `py-`, `gap-`, `space-y-` for consistent rhythm
- **Shadows** — `shadow-sm`, `shadow-md`, `hover:shadow-md`
- **Rounded corners** — `rounded-lg`, `rounded-xl`, `rounded-full`
- **Badges** — status badges for project status and team member availability
- **Hover effects** — `hover:bg-`, `hover:text-`, `hover:shadow-md`, `hover:border-brand-200`
- **Transition utilities** — `transition-colors`, `transition-shadow`, `transition-all`, `duration-200`

## How to Run the Project
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox).
3. No build step is required — Tailwind CSS is loaded via the Tailwind CDN (`cdn.tailwindcss.com`), so an internet connection is needed the first time the page loads.
4. Resize the browser window (or open dev tools device toolbar) to see the responsive behavior across desktop, tablet, and mobile breakpoints.

## Project Structure
```
dashboard/
├── index.html      # Full dashboard page (Tailwind CDN, no custom CSS beyond scrollbar/collapse helpers)
├── README.md        # This file
└── assets/          # Reserved for any additional images/screenshots
```

## Author
Hafsa — BS Computer Science, Lahore Garrison University
TechTide Summer Internship 2026