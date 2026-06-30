# HabitFlow — UI/UX Case Study

A habit-tracking app designed to make consistency feel rewarding, not stressful.

🔗 Live Figma Prototype: [https://www.figma.com/proto/i7MsN9ZNqhzRO8LPSqWmkc/Habitflow?node-id=0-1&t=sBS3AG8NaOXq4TBU-1]

**Tools used:** Figma, Claude
**Role:** UI/UX Designer (Self Learning project)

---

## Overview

HabitFlow is a mobile habit-tracking app that helps people build consistent daily routines without the guilt-driven streak anxiety common in most habit apps. It focuses on quick logging, clear progress visualization, and a calm, encouraging visual tone.

## The Problem

Most habit-tracking apps turn habit-building into a chore. Streak counters create pressure rather than motivation, logging a habit often takes too many taps, and the visual language (red streak warnings, aggressive notifications) makes users feel punished for missing a day instead of encouraged to keep going.

## Goals

- **User goal:** Make logging a habit take under 5 seconds, with progress that feels rewarding rather than punishing.
- **Design goal:** Practice end-to-end flow design, branding, and interactive prototyping in Figma.

## Research / Competitive Look

| App | What works | What doesn't |
|---|---|---|
| Habitica | Gamification keeps users engaged | Visually cluttered, steep learning curve |
| Streaks | Extremely simple, fast logging | Streak-loss anxiety, minimal visual feedback |
| Way of Life | Clean color-coded tracking | Limited detail per habit, dated UI |

**Takeaway:** Users want speed and clarity, but also need positive reinforcement that doesn't rely on fear of breaking a streak.

## User Persona

**Harish, 27** — junior software developer
> "I want to build better habits, but most apps make me feel bad the moment I miss a day."

- **Frustration:** Streak-based apps feel punishing rather than motivating.
- **Goal:** Build 3-4 small daily habits without the app adding stress to his day.

## User Flow

![User Flow](screens/user-flow.png)

The flow follows a standard onboarding-to-engagement pattern: new users see 3 onboarding slides communicating the app's value before authenticating. The Home Dashboard acts as the central hub, surfacing today's progress at a glance. From there, users can add a new habit, view a specific habit's streak and calendar, check aggregate statistics, or manage their profile and settings.

Habit creation was intentionally kept to a single screen (name, category, reminder, repeat days, color) rather than split across multiple steps, to reduce friction at the exact moment a user is motivated to commit to a new habit.

## Branding

![Branding overview](branding/branding-overview.png)

**Logo:** A house-and-heart mark, symbolizing that habits are built into daily life and personal wellbeing rather than treated as pure productivity tasks.

**Color palette:** An indigo-purple primary was chosen to feel calm and trustworthy rather than aggressive — many habit apps lean on red/orange streak-anxiety colors, which can make tracking feel stressful. Green is reserved specifically for positive completion states (e.g. 85% completion rate, checkmarks), reinforcing reward rather than guilt. Coral, pink, teal, and blue are used only as habit category tags, giving users a fast visual system to distinguish habit types at a glance.

**Typography:** Clean sans-serif, bold headers paired with lighter body text, keeping hierarchy clear without feeling cluttered.

**Illustration style:** Soft, flat illustrations on onboarding screens — friendly and approachable rather than corporate.

## Final Screens

![Onboarding](screens/onboarding.png)
*Onboarding — introduces the app's value in 3 simple slides before sign-up.*

![Home Dashboard](screens/home.png)
*Home dashboard — surfaces today's progress and habit list immediately on open.*

![Add Habit](screens/add-habit.png)
*Add new habit — kept to a single screen to minimize friction.*

![Habit Detail](screens/habit-detail.png)
*Habit detail — shows streak and a monthly calendar view for context.*

![Statistics](screens/statistics.png)
*Statistics — weekly/monthly toggle, completion rate, and a simple trend chart.*

![Profile & Settings](screens/profile.png)
*Profile — habit count, achievements, and access to account settings.*

## Key Decisions & Challenges

- **Single-screen habit creation vs. multi-step wizard:** Initially considered a 3-step modal for adding a habit, but simplified to one screen to reduce drop-off at the moment of highest user motivation.
- **Color as reward, not warning:** Deliberately avoided red/orange as primary progress colors to keep the emotional tone encouraging rather than alarming.
- **Category tagging:** Added color-coded tags (health, work, personal, etc.) after realizing a flat habit list became hard to scan once a user had 5+ habits.
- **Balancing simplicity and depth:** Statistics screen needed enough detail to feel meaningful (weekly/monthly toggle, completion %) without overwhelming a casual user — kept to one chart and one key metric per view.

## Reflection / What's Next

This project was a chance to practice the full flow from branding through interactive prototyping in Figma. Next steps would include testing the add-habit flow with a few real users to validate the single-screen approach, and exploring a "gentle reminder" notification system that nudges without guilt-tripping.
