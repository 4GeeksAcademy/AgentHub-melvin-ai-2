# SPECS.md — AgentHub Admin Panel

> Source requirements checklist:
>
> ![AgentHub SPECS.md requirements checklist](https://hebbkx1anhila5yf.public.blob.vercel-storage.com/Screenshot%202026-06-24%20at%208.38.45%E2%80%AFPM-B1YZH1ZqTygqb4M7dwGI4MFqMeQwaA.png)

## 1. Product Description

**AgentHub** is a web-based admin panel for a platform that rents AI agents to client businesses. Each agent is composed of reusable "skills" (capabilities) and is rented to clients under contracts. The panel is the internal control surface for the platform.

**The admin user** is an internal operator/administrator of the AgentHub platform (not an end client). From a single interface they monitor revenue and agent health, manage registered users, configure agents and their skills, review rental contracts, and triage execution errors across all clients.

This document specifies a **front-end prototype** of that panel using hardcoded/mock data only.

---

## 2. Tech Stack & Constraints

- **Markup:** Plain HTML (static — no build step).
- **Styling:** Tailwind CSS loaded via CDN. Use Tailwind's `dark:` utilities for theming.
- **Scripting:** Vanilla JavaScript only (DOM APIs, event listeners). No bundlers required.
- **No frameworks:** No React, Vue, Svelte, Angular, Next.js, or any UI framework.
- **No backend:** No server, no database, no API calls. All data is hardcoded in JS/HTML.
- **No persistence required** beyond optional `localStorage` for the dark-mode preference.
- **Self-contained:** The prototype must run by opening the HTML file in a browser.

---

## 3. Layout & Global Behavior

- A **persistent left sidebar** provides navigation between the six sections; the active section is visually highlighted.
- A **top bar** contains a **light/dark mode toggle** that switches the entire interface using Tailwind `dark:` utilities.
- Only one section's content is visible at a time; selecting a sidebar item swaps the visible section without a full page reload.

---

## 4. Section Specifications

> Each section lists at least three concrete visual/interactive requirements. A good entry names a component, describes its contents, and defines its behavior.

### 4.1 Dashboard
1. **Metric cards** — four cards in a responsive 2×2 grid (single column on mobile), each with an icon, a text label, and a hardcoded value: *Total Revenue (this month)*, *Discount & Coupon Losses*, *Active Agents (all clients)*, *Failing Agents*.
2. **Accent styling** — cards use distinct accent colors per metric type and include a subtle shadow and rounded corners; the "Failing Agents" card uses a warning/danger accent.
3. **Weekly activity chart** — below the cards, a full-width placeholder div with a dashed border and a centered label (e.g. "Weekly Activity Chart") represents the chart area.

### 4.2 User Management
1. **Users table** — a table listing all registered users with columns: *Name*, *Email*, *Plan*, *Status*. Status is shown as a colored badge.
2. **Row action dropdown** — each row has a `⋮` button that opens a small menu with at least two options: **"View detail"** and **"Delete"**.
3. **User detail modal** — choosing "View detail" opens a modal overlay showing the full user record; the modal closes via a close button **and** by clicking the backdrop.

### 4.3 Agent Management
1. **Agents list** — a listing of all agents showing *Agent Name*, *Owner*, *Current Status* (active / inactive / failing as a badge), and a **collapsed skill list**.
2. **Collapsible skills** — each agent's skills are hidden by default; clicking an expand control reveals the full skill list with a smooth height/opacity transition, and collapses again on a second click.
3. **Action dropdown with Configure modal** — each agent has a `⋮` menu with **"Configure"** (opens a modal showing the agent's system prompt) and **"Delete"**.

### 4.4 Skills
1. **Skill catalog** — a section listing available skills, each shown with a *name*, a *short description*, and an indicator of **how many agents currently have it enabled**.
2. **In-panel explanation** — a brief explanatory block defining what a "skill" means in this platform (a capability that can be attached to agents).
3. **Action dropdown** — each skill has a `⋮` menu with **"View detail"** and **"Delete"**; "View detail" opens a modal with the skill's full information.

### 4.5 Agent Contracts
1. **Contracts table** — a table of all active and past rental contracts with columns: *Client*, *Rented Agent*, *Contracted Skills*, *Contract Dates*, *Total Amount Paid*.
2. **Row action dropdown** — each row has a `⋮` menu including **"View detail"**.
3. **Contract detail modal** — "View detail" opens a modal with the full contract breakdown, including an **itemized list of contracted skills and their individual prices**, plus the total; closes via button and backdrop.

### 4.6 Error Log
1. **Errors list** — a log of agent execution errors showing *Timestamp*, *Agent Name*, *Error Type*, and a *short description*.
2. **Color-coded severity badges** — errors are visually categorized by type/severity using color-coded badges (e.g. info / warning / critical).
3. **Action dropdown** — each entry has a `⋮` menu with **"View detail"** (opens a modal with the full error trace) and **"Mark as resolved"** (visually marks the entry resolved).

---

## 5. Component Inventory

Reusable UI components shared across sections:

| Component | Description |
| --- | --- |
| **Sidebar** | Persistent left navigation listing the six sections, with active-state highlighting. |
| **Metric Card** | Card with icon, label, and value; accent-colored; used on the Dashboard. |
| **Action Dropdown** | `⋮`-triggered menu attached to table rows / list items; configurable option set. |
| **Modal** | Centered overlay with a backdrop; closes via close button and backdrop click; reused for user, agent, contract, skill, and error detail views. |
| **Badge** | Small color-coded label for statuses and error severities. |
| **Collapsible Skill List** | Expand/collapse control revealing an agent's skills with a smooth transition. |
| **Dark Mode Toggle** | Top-bar control that switches the whole interface via Tailwind `dark:` utilities. |

---

## 6. Acceptance Criteria

The prototype is considered complete when all of the following are verifiably true:

1. All six sections (Dashboard, User Management, Agent Management, Skills, Agent Contracts, Error Log) are reachable from the persistent sidebar, and the active item is highlighted.
2. The Dashboard shows four metric cards with hardcoded values plus a dashed-border placeholder for the weekly activity chart.
3. **Dark mode:** Toggling the top-bar control switches the entire interface between light and dark themes using Tailwind `dark:` utilities, and the toggle state persists across navigation.
4. **Action dropdown:** Clicking a `⋮` button opens its menu; clicking elsewhere or selecting an option closes it; menus appear in every section that has rows/items.
5. **Modal:** Selecting "View detail" / "Configure" opens the correct modal populated with that record's data, and the modal closes both via its close button and by clicking the backdrop.
6. **Collapsible:** In Agent Management, an agent's skill list is hidden by default and toggles open/closed with a smooth transition when the expand control is clicked.
7. The User Management modal displays the full user record matching the selected row.
8. The Agent Management "Configure" modal displays the selected agent's system prompt.
9. The Skills section shows each skill's name, description, and enabled-agent count, plus an in-panel explanation of what a skill is.
10. The Agent Contracts "View detail" modal shows an itemized list of contracted skills with individual prices and a total.
11. **Badges:** Error Log entries display color-coded severity badges, and "Mark as resolved" visibly updates the entry's state.
12. The entire prototype runs from static HTML using Tailwind via CDN and vanilla JS, with no frameworks, no backend, and no network data calls.
