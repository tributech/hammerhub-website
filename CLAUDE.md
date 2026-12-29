# CLAUDE.md: HammerHub Website

Static marketing site for **hammerhub.com**.

## Stack
- **Framework**: Astro 5 (static output)
- **Styling**: Tailwind CSS 4 (via `@tailwindcss/vite`, no config file: theme in `src/styles/global.css`)
- **Interactivity**: React (for components needing client-side state)
- **Package manager**: pnpm exclusively
- **Node**: v20
- **Hosting**: Netlify (auto-deploy from `dist/`)
- **Forms**: Netlify Forms (`data-netlify="true"`)

## Commands
```bash
pnpm dev      # Dev server on localhost:4322
pnpm build    # Production build → dist/
pnpm preview  # Preview production build
```

## Structure
```
src/
├── assets/
│   ├── photos/                # Tournament photos
│   ├── owr/                   # Pictures of Old World Rankings. The event cards have dates, so refresh them
│   └── shots/                 # PLAY pictures, copied from hammerhub-play/marketing/shots
├── components/                # Header, Footer, PageHero, StatusList, AskForm, ...
├── layouts/
│   ├── Layout.astro           # Base HTML, fonts, meta tags, GA
│   └── Page.astro             # Layout plus Header and Footer
├── links.ts                   # Addresses of OWR and PLAY
├── pages/
│   ├── index.astro, tournaments.astro, play.astro, organisers.astro, about.astro, pro.astro, old-world-rankings.astro, privacy.astro
│   ├── brand.astro            # Brand kit. Unlisted: noindex and not in the sitemap. Files are in public/brand/
│   └── game-systems/          # Index, the-old-world, kings-of-war, the-9th-age
└── styles/global.css          # Theme colours and shared classes
```

## Design System
Colours are the `@theme` tokens in `src/styles/global.css`. Shared classes there: `.shell` (page width),
`.band` (section spacing), `.headline`, `.title`, `.lead`, `.btn-main`, `.btn-quiet`, `.text-link`, `.field`.

## Copy
- Never say or suggest that a game or its publisher is joining or working with HammerHub. Say what we are building.
- The home page says one thing: HammerHub is the tournament platform for tabletop games. PLAY and Old World Rankings
  are what people can use now. PLAY comes first and gets the main button. Don't put a table of game systems and their stages there.
- The Tournaments and For organisers pages show a little of Old World Rankings in pictures, then link there for the rest.
  Keep them short. Their pictures are in `src/assets/owr/`.
- Use words players use. Never "a table online" or "online table" for PLAY.
- The mission leads: more people playing more tabletop games, and meeting each other. PLAY adds to in-person play and to
  building and painting real armies. Never present it as a replacement or a cheaper option.
- Lists syncing from Old World Rankings into PLAY comes with HammerHub Pro or OWR Pro, not PLAY Pro.
- Two upgrades only. HammerHub Pro is the same as OWR Pro: lists, tournaments and syncing lists into PLAY. PLAY Pro is
  separate and is for online play.
- PLAY is a tabletop simulator: table, models, scenery, movement, measuring, dice. Never say or suggest it runs, checks
  or replaces a game's rules.
- Say "game system" for The Old World, Kings of War and so on. "Game" on its own means one game being played.
- Only call something live when people can use it. PLAY is in private beta, so don't write "Try PLAY" or
  suggest anyone can get in. The stages are Live, Private beta, In development and Planned.

## Environment Variables
```
PUBLIC_GA_ID        # Google Analytics 4 measurement ID (optional)
```

## Netlify Forms
The email form (`AskForm.astro`) uses Netlify Forms. The form name is `notify`, and it sends `game` and `email`.
Submissions appear in the Netlify dashboard under Forms → notify.
Its script sends the form with fetch and says whether it worked.

## Deployment (Netlify)
1. Connect the repo in Netlify
2. Build command: `pnpm build`
3. Publish directory: `dist`
4. Node version: 20 (set in `netlify.toml` and `.node-version`)
5. Set env vars: optionally `PUBLIC_GA_ID`
