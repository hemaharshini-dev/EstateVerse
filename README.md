# EstateVerse

**An interactive residential property discovery experience built with Next.js and Web3D.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Project-e79561?style=for-the-badge)](https://estate-verse-nextgen.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-16-111111?style=for-the-badge&logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232a?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

EstateVerse is a portfolio MVP that demonstrates how a residential buyer can discover, compare, and visually explore a home in a single browser experience.

The concept property is **Aurelia Heights**, a fictional residential development in Hyderabad, India. Buyers can filter a 15-unit local inventory, select homes in a 3D development, open a furnished apartment cutaway, and inspect individual rooms.

> **Demo notice:** Aurelia Heights, its apartments, prices, layouts, and availability data are fictional. EstateVerse is an independent concept project and is not an official Flux Real product.

---

## Demo video

[![Watch the EstateVerse demo](https://img.shields.io/badge/Demo%20Video-Watch%20on%20Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1868uWZhdaaUZH7g1I8JFNihDQc7h2EbF/view?usp=sharing)

## Why this project

EstateVerse explores the product and engineering challenges behind digital property discovery:

- Helping buyers narrow an inventory without a conventional results-only form
- Connecting list-based filtering to a spatial 3D view
- Providing transparent search results instead of AI-generated listing claims
- Turning a static property showcase into an interactive buyer journey
- Measuring prototype engagement without a backend or analytics service

## Key features

### Interactive property discovery

- Filter 15 fictional apartments by budget, area, bedrooms, facing, and availability
- Sort homes by tower/floor or price
- Search with natural-looking phrases or exact unit IDs
- Receive clear feedback when a query is unsupported or no homes match

### 3D development and apartment views

- Explore a procedurally generated three-tower residential scene
- Orbit, zoom, and reset the camera
- Highlight matching apartments and distinguish the selected unit
- Move from the development overview into a furnished 2-bedroom or 3-bedroom apartment cutaway
- Select a room to highlight the corresponding area

### Room and floor-plan navigation

- Open an illustrative floor plan for the selected apartment
- Connect floor-plan room selection to the 3D cutaway
- Switch back to the development view at any point

### Guided onboarding

- Follow a six-step quick tour covering search, filters, inventory, 3D exploration, room selection, and session insights

### Visit-level engagement overview

- Track apartment selections, room selections, searches, filter changes, and floor-plan opens
- Display counts through a Recharts interaction chart
- Keep all metrics in memory for the current browser visit

## Recommended walkthrough

1. Open the live demo or run it locally.
2. Start **Quick tour** for a guided overview.
3. Try `2 BHK under 80 lakh`, `north facing`, `available`, or `A-0402`.
4. Select a unit from the inventory or development scene.
5. Open **View in 3D** and select a room.
6. Open **Floor plan**, choose a room, and inspect it in the 3D flat.
7. Open **Session insights** to review the interactions recorded during the visit.

## Search behavior

The search is intentionally rule-based rather than AI-generated. It recognizes specific local criteria and reports which criteria it understood:

- Bedroom count: `2 BHK` or `3 BHK`
- Budget: `under`, `below`, `less than`, `up to`, or a value such as `80 lakh`
- Facing: `north facing`, `east facing`, and similar queries
- Availability: `available`, `reserved`, or `sold`
- Unit ID: for example, `A-0402`

Unsupported text is rejected instead of returning invented property information.

## Technology

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 App Router |
| UI | React 19, TypeScript |
| 3D rendering | React Three Fiber, Three.js, Drei |
| Animation | Framer Motion |
| Charts | Recharts |
| Icons | Lucide React |
| Styling | Tailwind CSS 4 plus project CSS |
| Data | Typed local TypeScript records |

## Engineering highlights

- **Single source of truth:** apartment inventory is defined with typed records in `src/data/apartments.ts`.
- **Derived filtering:** search rules and UI filters produce the visible inventory from the same local dataset.
- **Synchronized state:** inventory selection, 3D highlighting, room controls, floor-plan state, and selected-unit details stay connected.
- **Procedural scenes:** towers and furnished interiors are generated in code rather than relying on external 3D assets.
- **Transparent matching:** search parsing and criteria feedback make the system predictable for users.
- **Privacy-friendly demo:** no backend, database, external API, lead form, or persistent analytics is used.
- **Responsive interface:** dedicated layouts adapt the discovery panel, 3D workspace, and inventory for desktop and mobile widths.

## Project structure

```text
estateverse/
├── src/
│   ├── app/
│   │   ├── page.tsx             # Main discovery experience and application state
│   │   ├── layout.tsx           # Root layout and page metadata
│   │   └── globals.css          # Responsive visual system
│   ├── components/
│   │   ├── DevelopmentScene.tsx # Generated 3D development and apartment scenes
│   │   └── GuidedTour.tsx       # Interactive onboarding tour
│   └── data/
│       └── apartments.ts        # Typed fictional inventory
├── public/                       # Static assets
├── package.json
└── next.config.ts
```

## Run locally

### Requirements

- Node.js 20 or newer
- npm

### Setup

```bash
cd estateverse
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Available commands

```bash
npm run dev    # Start the development server
npm run build  # Create a production build
npm run start  # Run the production build
npm run lint   # Run ESLint
```

## Scope and limitations

- The project uses local sample data; it is not connected to a live listings feed
- Property prices and unit availability are illustrative
- The apartment interiors and floor plans are conceptual visualizations, not construction documents
- Search uses a fixed set of supported rules and does not use an LLM
- Session insights are held in React state and reset when the page reloads
- No visitor data is transmitted or persisted

## Future enhancements

The prototype provides a strong foundation for a production-minded property experience:

- Ground flexible AI-assisted search in verified listing data
- Add follow-up questions for selected properties
- Introduce saved homes and account-based buyer shortlists
- Connect approved lead details to a CRM
- Replace sample inventory with a live API or database
- Add multilingual and voice-assisted discovery
- Use consented analytics and real visit attribution

Any AI layer added in the future should separate generated explanations from verified listing facts and clearly disclose uncertainty.

## Live demo

**[Open EstateVerse](https://estate-verse-nextgen.vercel.app/)**
