# Swipe-Based Idea & Problem-Solving Platform — AI Build Guide
<br>

Use this reusable prompt blueprint to build an interactive, card-swiping community brainstorming app modeled after Uncommon Sense Bureau.
<br>

## 1. App Brief (Fill This In First)
- App Name: [e.g., Uncommon Sense Bureau]
- Tagline: [e.g., Real problems, niche solutions.]
- Target Audience: [e.g., Creative thinkers, gift-givers, and everyday problem-solvers]
- Core Interaction: [e.g., Swipe or click Pass vs. I Have an Idea on community problem cards]
- Visual Aesthetic: [e.g., Playful editorial card deck, bold typography, vibrant accent stickers, clean mobile-first feed]
<br>

## 2. Core Layout & UI Components
- Header & Live Ticker: Display the app logo, beta badge, and an optional scrolling ticker highlighting active challenges and recent idea activity.
- Interactive Card Deck: Show one rich problem card at a time with user avatar, location, category tags, media preview (photo or video), live viewer count, and idea counter.
- Decision Controls: Place prominent Pass and I Have an Idea action buttons directly beneath the card, paired with a live passed/live counter.
- Idea Submission Drawer or Modal: Open a clean input form when a user clicks I Have an Idea so they can write and submit their pitch without losing their place.
- Navigation Tabs: Include simple views for Feed (card deck), Bounce (browse all open challenges), and My Hub (saved challenges and submitted ideas).
<br>

## 3. Feed, Swiping & Community Logic
- Card Progression: Clicking Pass advances smoothly to the next card and updates the session counter; submitting an idea increments the card's idea count immediately.
- Category & Context Metadata: Support tags (such as Gifts, Personal, or Creative) and short descriptions so contributors understand constraints before pitching.
- Persistent Storage (Optional): Connect a database (such as Supabase) to store user-submitted problems and pitches, or pre-load rich sample cards for instant testing.
<br>

## 4. Instructions for the AI Builder
1. Read the App Brief above and propose the card deck states, database schema, and visual layout before generating code.
2. Pre-populate the feed with 6 to 8 realistic, specific sample challenges and existing idea counts so the platform feels active immediately.
3. Ensure card swiping, button controls, and idea submission modals work smoothly on both desktop and mobile screens.

