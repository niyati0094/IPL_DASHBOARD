# BOUNDARY

> **WHERE EVERY INNING HAS A STORY.**

BOUNDARY is a premium, editorial IPL experience built for exploring franchises, players, rivalries, matches, seasons, records, legends, venues, and cricket statistics.

## Screenshots

### Homepage

![BOUNDARY homepage](public/screenshots/01-home.png)

The homepage introduces the IPL universe through a cinematic hero, historic league statistics, a featured franchise carousel, and editorial cricket stories.

### Franchise World

![IPL franchise directory](public/screenshots/02-teams.png)

Explore the ten IPL franchises represented in the latest competition landscape.

### Franchise Profile

![Chennai Super Kings profile](public/screenshots/03-team-profile.png)

Dedicated franchise profiles include championship history, team statistics, season journeys, and franchise identity.

### Player Gallery

![Player gallery](public/screenshots/04-players.png)

Search and filter players by role and franchise through a premium editorial player directory.

### Player Profile

![Player profile](public/screenshots/05-player-profile.png)

Player profiles present career context, playing style, key statistics, and season-wise production charts.

### Rivalry Room

![IPL rivalries](public/screenshots/06-rivalries.png)

Navigate major franchise rivalries, compare head-to-head wins, and review historical match timelines.

### Match Explorer

![Match explorer](public/screenshots/07-matches.png)

Browse league matches, finals, and eliminators with season and match-status filtering.

### Match Scorecard

![Match scorecard](public/screenshots/08-match-scorecard.png)

Match scorecards display team totals, result summaries, player-of-the-match information, and innings batting records.

### Season Journey

![IPL season journey](public/screenshots/09-seasons.png)

Select an IPL season to review champions, runners-up, final results, and points-table standings.

### Record Book

![IPL record book](public/screenshots/10-records.png)

Browse batting, bowling, fielding, team, and historical records through categorized record lists.

### Cricket Lab

![Cricket Lab](public/screenshots/11-cricket-lab.png)

Explore batting, bowling, and team analysis views with interactive phase-comparison charts.

### Venue Explorer

![Venue explorer](public/screenshots/12-venues.png)

Search IPL stadiums and inspect cities, seating capacity, home franchises, and matches hosted.

### Legacy Collection

![IPL legends](public/screenshots/13-legends.png)

A prestigious archive-style collection featuring legendary IPL players and landmark careers.

### Global Search

![Global search results](public/screenshots/14-search.png)

Search across players and franchises from the global navigation and navigate directly to relevant profiles.

## Core Features

- React and React Router single-page navigation
- Responsive desktop, tablet, and mobile layouts
- Premium warm-sand, forest-green, graphite, cream, and burnt-orange visual identity
- Global player and team search
- Franchise carousel and detailed franchise profiles
- Searchable, role-filtered, and team-filtered player directory
- Player profiles with career statistics and Recharts visualizations
- Interactive rivalry explorer and match timelines
- Match explorer with status filtering and detailed scorecards
- Selectable season journeys and points tables
- Categorized record book
- Batting, bowling, and team analysis sections
- Stadium and venue search
- Legacy player collection
- Accessible keyboard focus and semantic navigation

## Demonstration Data

BOUNDARY currently uses a structured local demonstration dataset for the project showcase. Historical and profile values are presented as demonstration editorial information, not as a live tournament feed or a replacement for an official statistical source.

No live score is fabricated, and the interface should be connected to verified APIs or licensed data services before production use.

## Technology

- React 19
- TypeScript
- Vite
- React Router
- Recharts
- Custom responsive CSS

## Getting Started

### Requirements

- Node.js 20 or newer
- npm

### Install

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Open `http://127.0.0.1:5173`.

### Production build

```bash
npm run build
npm run preview
```

## Main Routes

| Route | Experience |
|---|---|
| `/` | Homepage |
| `/teams` | Franchise world |
| `/teams/:id` | Franchise profile |
| `/players` | Player gallery |
| `/players/:id` | Player profile |
| `/rivalries` | Rivalry Room |
| `/matches` | Match Explorer |
| `/matches/:id` | Match scorecard |
| `/seasons` | Season Journey |
| `/records` | Record Book |
| `/lab` | Cricket Lab |
| `/venues` | Venue Explorer |
| `/legends` | Legacy Collection |
| `/search?q=term` | Global search results |

## Project Structure

```text
public/
  screenshots/       Captured feature previews
src/
  App.tsx            Application routes and structured UI data
  App.css            BOUNDARY visual system and responsive layouts
  index.css          Global reset and base styles
  main.tsx           React entry point
```

## Accessibility

- Semantic sections, headings, lists, links, and controls
- Visible keyboard focus states
- Labeled search and filter inputs
- Responsive navigation behavior
- Descriptive image alternative text
- Text-based player, team, match, record, and navigation interactions

- ## GITHUB Link - https://github.com/niyati0094/IPL_DASHBOARD
- ## AUTHOR - Niyati Kharbanda
