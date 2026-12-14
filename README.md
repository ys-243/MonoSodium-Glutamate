<div align="center">

# PlanNUS

**An all-in-one community discovery, schedule syncing, and event coordination mobile app for university students.**

[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%7C%20PostgreSQL%20%7C%20Storage-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Android APK](https://img.shields.io/badge/Download-Release%20APK-3DDC84?logo=android&logoColor=white)](https://github.com/ys-243/MonoSodium-Glutamate/releases)

[Key Features](#-key-features) •
[Screenshots](#-screenshots) •
[Architecture & Data Model](#-architecture--data-model) •
[Engineering Decisions](#-engineering--ux-decisions) •
[Getting Started](#-getting-started) •
[Roadmap](#-roadmap)

</div>

---

## Overview

Coordinating meetups on a large campus typically requires bouncing between messaging apps (Telegram, Discord) and external calendars (Google Calendar), while student interest groups remain fragmented across different channels.

**PlanNUS** consolidates campus social planning into a single mobile workflow:
* **Discover & join communities** with tiered privacy and built-in moderation.
* **Sync academic timetables** directly from NUSMods alongside personal commitments and community RSVPs.
* **Create, discuss, and RSVP to events** without needing to switch messaging apps.

> **Demo Video:** [Watch the walkthrough](https://bit.ly/PlanNUS_demo)  
> **Android Builds:** Pre-built APKs are available on the [GitHub Releases](https://github.com/ys-243/MonoSodium-Glutamate/releases) page.



## Key Features

### Unified Calendar & NUSMods Integration
* **NUSMods Timetable Import:** Parses NUSMods share links to automatically populate lectures, tutorials, venues, and module metadata into the user's personal calendar.
* **Consolidated Home Schedule:** Aggregates imported classes, manually created personal events, and RSVPed community events into a single interactive monthly view on the Home screen.

### Tiered-Privacy Communities & Moderation
* **Three Privacy Tiers:** Privacy settings are tiered to each communities preferance. 
  * **Open:** Publicly discoverable, instant join, actively moderated.
  * **Closed:** Discoverable, requires admin approval of join requests, access-gated content, actively moderated.
  * **Intimate:** Invite-only private spaces for study groups and close friend circles.
* **Discovery & Discussions:** Search and filter communities by membership and privacy tier, with threaded community discussions and replies.
* **Role-Based Admin Controls:** Community owners and admins can review pending join requests, remove members, and triage user-reported posts (dismiss reports, delete posts, or kick users).

### Event Management & RSVPs
* **Streamlined Event Creation:** Uses native Flutter date/time pickers with defensive input validation (enforcing chronological start/end constraints) to prevent malformed schedules.
* **One-Tap RSVPs:** Tracks attendance per event and automatically surfaces committed events on each attendee's personal schedule.

### Authentication & Personalisation
* **Secure Auth:** Email/password registration and session management powered by Supabase Auth, with email-based 2FA support ready for production deployment.
* **User Profiles & Settings:** Onboarding flow for academic metadata (school, major, year of study), gallery avatar uploads, light/dark theme switching, notification toggles, online status privacy controls, and friend connections.

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="readmephotos/home_schedule.png" width="210" alt="Home Schedule"/><br/><sub><b>Unified Home Calendar</b></sub></td>
      <td align="center"><img src="readmephotos/personal_calendar_nusmods.png" width="210" alt="NUSMods Import"/><br/><sub><b>NUSMods Timetable Import</b></sub></td>
      <td align="center"><img src="readmephotos/communities.png" width="210" alt="Communities Discovery"/><br/><sub><b>Tiered Community Discovery</b></sub></td>
    </tr>
  </table>
</div>

---

## Architecture & Data Model

### Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Client** | Flutter & Dart | Cross-platform mobile UI, light/dark theming, native date/time pickers |
| **Auth** | Supabase Auth | User authentication, session lifecycle, optional email 2FA |
| **Database** | Supabase (PostgreSQL) | Relational persistence with database-level access policies (RLS) |
| **Storage** | Supabase Storage | User profile avatar uploads |
| **Design** | Figma | UI/UX wireframing and component iteration |

### Relational Schema Overview

The backend models users, schedules, communities, moderation workflows, events, and social connections across **11 PostgreSQL tables** linked to `auth.users`:

| Domain | Tables | Key Responsibilities |
| :--- | :--- | :--- |
| **Users & Social** | `profiles`, `friendships`, `messages` | Academic profile metadata, avatar URLs, friend request states, and direct messaging records |
| **Personal Schedule** | `personal_calendar_events` | Manual entries and parsed NUSMods lessons (`module_code`, `lesson_type`, `class_no`, `venue`, `start_at`, `end_at`, `academic_year`, `semester`) |
| **Communities & Moderation** | `communities`, `community_members`, `posts`, `post_replies`, `post_reports` | Enum-enforced privacy tiers (`community_level`), RBAC roles (`community_role`), threaded discussions, and report triage |
| **Events** | `events`, `event_attendees` | Event metadata, capacity, archiving flags (`is_archived`), and member RSVP statuses |

<details>
<summary><b>View Entity-Relationship (ER) Diagram</b></summary>
<br/>
<p align="center">
  <img src="readmephotos/er_diagram.png" alt="PlanNUS Supabase ER Diagram" width="800"/>
</p>
</details>

---

## Engineering & UX Decisions

* **Iterative Home & Calendar Redesign:** User testing on early builds showed that a static feature-card landing page felt barren and a plain list of upcoming commitments lacked overview. We consolidated personal schedules, NUSMods imports, and community RSVPs into an interactive monthly calendar directly on the Home tab to reduce navigation friction.
* **Database-Enforced Access Control:** Rather than relying solely on client-side UI hiding, community visibility, join-request approval, and moderation actions are backed by relational roles (`OWNER` / `MEMBER`) and Supabase database policies.
* **Defensive Input Validation:** Replaced manual date/time text fields with native Flutter pickers and enforced chronological validation (`end_time > start_time`) before database writes to guarantee schedule integrity.

---

## Getting Started
* Current release: v0.1

Latest release version can be found in ["Release"](https://github.com/ys-243/MonoSodium-Glutamate/releases) tab of GitHub repository. Download the latest release `.apk` onto an Android device and install it.

## Contributors
Built by Team MonoSodium Glutamate for NUS Orbital (CP2106 — Gemini):
* Sean Chin
* Yong See