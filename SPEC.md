# ACT AS: Principal Full-Stack Software Architect (2026 Standards)

## PROJECT CODENAME: "Golden Screen" — Autonomous Classic Film Encyclopedia

---

## EXECUTIVE BRIEF

Build a production-grade **classic film deep-dive platform** targeting adults aged 45-70. This is the Turner Classic Movies demographic—people who grew up with the golden age of Hollywood and have deep emotional connections to films from the 1940s-1990s. They search for "[movie] behind the scenes", "[actor] movies", "whatever happened to [actor]", "[movie] filming locations", and "[movie] trivia".

**Revenue Model:** Premium display advertising (streaming services, DVD/Blu-ray retailers, classic film festivals, nostalgia merchandise). Affiliate commissions on physical media sales. CPM: $15-35.

**Content Formula:** `[Film] × [Content Type: Behind Scenes, Cast, Trivia, Locations, Legacy] + [Actor Profiles] + [Director Profiles] = Infinite Pages`

**Core Insight:** IMDb is comprehensive but sterile. Wikipedia is accurate but dry. Classic film fans want rich storytelling about the movies they love—the drama, the romance, the gossip, the craft.

---

## CRITICAL SUCCESS FACTORS

1. **Deep Content Matrix:** 5,000 classic films × 5 content types + 10,000 actor profiles + 1,000 director profiles = **40,000+ pages** at launch, infinitely expandable.
2. **SEO Dominance:** Target "[movie] trivia", "[movie] behind the scenes", "[actor] biography", "whatever happened to [actor]", "[movie] cast then and now".
3. **Zero Runtime AI:** All film content pre-generated into PostgreSQL. Pure SSR.
4. **Emotional Storytelling:** Focus on human drama—feuds, romances, struggles, triumphs—not just dry facts.
5. **Visual Richness:** Era-appropriate design that evokes golden age glamour.

---

## CORE TECH STACK (STRICT 2026 STANDARDS)

| Layer | Technology | Version | Notes |
|-------|------------|---------|-------|
| Framework | Next.js | 16.1+ | App Router, `use cache`, parallel routes |
| Runtime | React | 19 | Server Components, streaming |
| Language | TypeScript | 5.7+ | Strict mode |
| Styling | Tailwind CSS | 4.0 | CSS-native `@theme`, art deco influences |
| UI Components | ShadCN/UI | CLI 3.0 | Cards, Tabs, Carousel, Dialog |
| Database | PostgreSQL | 16+ | Neon Serverless |
| ORM | Prisma | 6.x | With Accelerate |
| Search | Meilisearch | 1.x | Full-text with filters |
| Images | Cloudflare R2 | - | Film stills, portraits |
| Content Gen | External Scripts | - | Claude API for narrative synthesis |

---

## DATABASE ARCHITECTURE

### Primary Models

1. **Film** — Core film entity
   - Identity: slug, title, originalTitle (if foreign), tagline
   - Classification: releaseYear, decade (computed), genres (JSON array), runtime, rating (G/PG/etc)
   - Production: studio, director (relation), budget, boxOffice
   - Content: synopsis, plotSummary, themes (JSON array)
   - Media: posterUrl, backdropUrl, trailerUrl
   - SEO: seo (JSON), schemaOrg (Movie schema)
   - Relations: hasMany FilmSection, hasMany CastCredit, belongsTo Director

2. **FilmSection** — Deep-dive content sections for each film
   - Fields: filmId, sectionType (ENUM below), slug
   - Types: BEHIND_SCENES, PRODUCTION_HISTORY, CAST_STORIES, TRIVIA, FILMING_LOCATIONS, LEGACY_IMPACT, AWARDS, SOUNDTRACK
   - Content: title, content (rich markdown), highlights (JSON array of key facts)
   - Media: images (JSON array with captions)

3. **Person** — Actors, directors, writers, etc.
   - Identity: slug, name, birthName, birthDate, deathDate, birthPlace
   - Bio: biography, earlyLife, careerOverview, laterLife, legacy
   - Career: knownFor (JSON array of film IDs), activeYears, totalFilms
   - Personal: spouses (JSON), children, notableRelationships
   - Media: headshotUrl, galleryImages (JSON)
   - Metadata: personType (ACTOR, DIRECTOR, WRITER, etc. — can be multiple)

4. **CastCredit** — Links Person to Film with role details
   - Fields: filmId, personId, character, billing (order), creditType (LEAD, SUPPORTING, CAMEO)
   - Content: behindTheScenes (how they got the role, on-set stories)

5. **Director** — Extended director profiles (extends Person)
   - Fields: personId, directorialStyle, influences, collaborators, filmography (JSON)
   - Content: careerPhases (JSON array of era descriptions)

6. **FilmConnection** — Relationships between films
   - Fields: filmAId, filmBId, connectionType (SEQUEL, PREQUEL, REMAKE, SPIRITUAL_SUCCESSOR, SAME_UNIVERSE)
   - Content: description

7. **Decade** — Decade overview pages
   - Fields: decade (1940s, 1950s, etc.), overview, majorTrends, definingFilms (JSON), technologicalChanges
   - Content: studioSystem, starSystem, genreEvolution

8. **Genre** — Genre deep-dive pages
   - Fields: slug, name, description, goldenAge, keyFilms (JSON), definingCharacteristics
   - Content: historyOverview, evolutionByDecade (JSON)

### Architectural Notes

- Use full-text search indexes on film titles, person names, content
- Create composite indexes for common queries (decade + genre, person + film)
- Denormalize decade onto Film for efficient filtering
- Use JSONB for flexible arrays (genres, highlights, images)

---

## EXTERNAL CONTENT GENERATION SYSTEM

### Directory Structure

```
golden-screen-generator/
├── src/
│   ├── index.ts
│   ├── generators/
│   │   ├── film-generator.ts         # Core film page
│   │   ├── section-generator.ts      # Behind scenes, trivia, etc.
│   │   ├── person-generator.ts       # Actor/director bios
│   │   ├── decade-generator.ts       # Decade overview pages
│   │   └── genre-generator.ts        # Genre exploration pages
│   ├── prompts/
│   │   ├── system-prompt.ts          # Film historian persona
│   │   ├── section-prompts/
│   │   │   ├── behind-scenes.ts
│   │   │   ├── trivia.ts
│   │   │   ├── filming-locations.ts
│   │   │   └── legacy.ts
│   │   ├── person-prompts/
│   │   │   ├── actor-bio.ts
│   │   │   └── director-bio.ts
│   │   └── era-context/
│   │       ├── 1940s.ts              # Studio system, war years
│   │       ├── 1950s.ts              # TV threat, widescreen
│   │       ├── 1960s.ts              # New Hollywood emerging
│   │       ├── 1970s.ts              # Auteur era
│   │       ├── 1980s.ts              # Blockbuster era
│   │       └── 1990s.ts              # Indies + CGI
│   ├── data/
│   │   ├── film-canon.json           # Seed list of 5,000 classic films
│   │   ├── actors.json               # Major classic film actors
│   │   └── directors.json            # Notable directors
│   ├── validators/
│   │   └── schemas.ts
│   └── db/
│       └── client.ts
├── scripts/
│   ├── seed-films.ts                 # Initial film database
│   ├── generate-film.ts              # Full film generation
│   ├── generate-person.ts
│   ├── bulk-generate-decade.ts
│   └── enrich-existing.ts            # Add sections to existing films
└── package.json
```

### Generation Strategy

1. **Film Seeding:** Import curated list of 5,000 classic films with basic metadata
2. **Core Pages First:** Generate film overview pages with synopsis, cast, basic info
3. **Section Enrichment:** Add behind-scenes, trivia, locations sections over time
4. **Person Profiles:** Generate actor/director bios linked to their filmography
5. **Connective Tissue:** Add decade overviews, genre pages, film connections

### System Prompt Guidance

The AI should act as a classic film historian and storyteller with:
- Deep knowledge of Hollywood history, studio system, star system
- Ability to tell compelling stories about production drama, on-set romances, career struggles
- Understanding of filmmaking craft (cinematography, direction, acting techniques)
- Balanced perspective on controversial figures and problematic content
- Focus on what makes each film special and enduring

---

## NEXT.JS 16 APPLICATION ARCHITECTURE

### Directory Structure

```
golden-screen-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                      # Homepage with featured films
│   ├── globals.css
│   ├── sitemap.ts
│   │
│   ├── film/
│   │   └── [slug]/
│   │       ├── page.tsx              # Film overview
│   │       ├── @sections/            # Parallel route for sections
│   │       │   └── [section]/
│   │       │       └── page.tsx
│   │       ├── cast/
│   │       │   └── page.tsx          # Full cast with stories
│   │       └── trivia/
│   │           └── page.tsx          # Dedicated trivia page
│   │
│   ├── person/
│   │   └── [slug]/
│   │       ├── page.tsx              # Person bio
│   │       └── filmography/
│   │           └── page.tsx          # Complete filmography
│   │
│   ├── decade/
│   │   └── [decade]/
│   │       └── page.tsx              # Decade overview
│   │
│   ├── genre/
│   │   └── [genre]/
│   │       └── page.tsx              # Genre exploration
│   │
│   ├── browse/
│   │   └── page.tsx                  # Browse by year, genre, etc.
│   │
│   ├── search/
│   │   └── page.tsx
│   │
│   └── api/
│       ├── search/
│       │   └── route.ts
│       └── revalidate/
│           └── route.ts
│
├── components/
│   ├── ui/                           # ShadCN primitives
│   │
│   ├── features/
│   │   ├── film-hero/
│   │   │   ├── film-hero.tsx         # Large film header with poster
│   │   │   └── film-metadata.tsx     # Year, runtime, rating, studio
│   │   ├── section-navigation/
│   │   │   ├── section-tabs.tsx      # Overview | Behind Scenes | Trivia
│   │   │   └── section-content.tsx
│   │   ├── cast-grid/
│   │   │   ├── cast-grid.tsx         # Filterable cast display
│   │   │   └── cast-filters.tsx
│   │   ├── filmography/
│   │   │   ├── filmography-timeline.tsx
│   │   │   └── filmography-grid.tsx
│   │   └── decade-explorer/
│   │       ├── decade-nav.tsx
│   │       └── decade-highlights.tsx
│   │
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── decade-nav.tsx
│   │   └── breadcrumbs.tsx
│   │
│   └── presentational/               # Pure leaf components
│       ├── film-card.tsx             # Poster, title, year, rating
│       ├── film-poster.tsx           # Responsive poster with fallback
│       ├── person-card.tsx           # Headshot, name, years active
│       ├── person-headshot.tsx
│       ├── decade-badge.tsx
│       ├── genre-tag.tsx
│       ├── rating-badge.tsx          # G, PG, R, etc.
│       ├── runtime-display.tsx
│       ├── trivia-item.tsx
│       ├── quote-block.tsx           # Famous quotes with attribution
│       ├── award-badge.tsx           # Oscar, Golden Globe icons
│       └── streaming-badge.tsx       # Where to watch
│
├── lib/
│   ├── db.ts
│   ├── queries/
│   │   ├── films.ts
│   │   ├── persons.ts
│   │   ├── decades.ts
│   │   └── genres.ts
│   └── utils.ts
│
├── stores/
│   └── browse-store.ts               # Filter state for browse pages
│
└── prisma/
    └── schema.prisma
```

### Component Architecture

**Feature Components (Smart):**
- `film-hero/` — Fetches film data, renders cinematic header
- `section-navigation/` — Manages active section, URL sync
- `cast-grid/` — Handles filtering by role type, sorting
- `filmography/` — Timeline vs grid view toggle, decade filtering

**Presentational Components (Pure):**
- `film-card.tsx` — Props: poster, title, year, rating → Renders card
- `person-card.tsx` — Props: headshot, name, knownFor → Renders card
- `trivia-item.tsx` — Props: fact, source → Renders styled fact
- `quote-block.tsx` — Props: quote, speaker, film → Renders blockquote

**State Management:**
- Server State: All content via Server Components with `use cache`
- URL State: Section selection, filters, pagination via `nuqs`
- Client State: Minimal Zustand for ephemeral UI (expanded cards, modals)

### Key Page Templates

**Film Page (`/film/[slug]`):**
```
┌─────────────────────────────────────────────────┐
│ ┌─────────────────────────────────────────────┐ │
│ │           CINEMATIC HERO SECTION            │ │
│ │  ┌────────┐                                 │ │
│ │  │POSTER  │  FILM TITLE (YEAR)              │ │
│ │  │        │  ★★★★☆  |  Runtime  |  Rating   │ │
│ │  │        │  Studio  •  Director             │ │
│ │  │        │  [Genre Tags]                    │ │
│ │  └────────┘  "Tagline in elegant italic"    │ │
│ └─────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────┤
│ [Section Tabs]                                  │
│ Overview | Behind the Scenes | Trivia | Cast    │
├─────────────────────────────────────────────────┤
│ SYNOPSIS                                        │
│ [Rich plot description]                         │
├─────────────────────────────────────────────────┤
│ THE CAST                                        │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │
│ │Photo │ │Photo │ │Photo │ │Photo │ │Photo │  │
│ │Name  │ │Name  │ │Name  │ │Name  │ │Name  │  │
│ │Role  │ │Role  │ │Role  │ │Role  │ │Role  │  │
│ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘  │
├─────────────────────────────────────────────────┤
│ DID YOU KNOW?                                   │
│ [3-4 highlighted trivia facts]                  │
├─────────────────────────────────────────────────┤
│ [AD: Stream on [Service]]                       │
├─────────────────────────────────────────────────┤
│ MORE FROM [DECADE]                              │
│ [Film Cards]                                    │
└─────────────────────────────────────────────────┘
```

**Person Page (`/person/[slug]`):**
```
┌─────────────────────────────────────────────────┐
│ ┌─────────────┐  PERSON NAME                    │
│ │             │  Born: Date, Place              │
│ │  HEADSHOT   │  Died: Date (Age) [if applicable]│
│ │             │  Active: Years                  │
│ └─────────────┘  Known For: [Film], [Film]      │
├─────────────────────────────────────────────────┤
│ BIOGRAPHY                                       │
│ [Rich narrative bio in sections]                │
│ • Early Life                                    │
│ • Rise to Fame                                  │
│ • Career Highlights                             │
│ • Later Years / Legacy                          │
├─────────────────────────────────────────────────┤
│ FILMOGRAPHY                                     │
│ [Timeline view or Grid view toggle]             │
│ [Filterable by decade, genre, role type]        │
├─────────────────────────────────────────────────┤
│ [AD: Classic Film DVDs]                         │
├─────────────────────────────────────────────────┤
│ FREQUENT COLLABORATORS                          │
│ [Person Cards of co-stars/directors]            │
└─────────────────────────────────────────────────┘
```

---

## STYLING REQUIREMENTS (TAILWIND V4)

### Theme Configuration

```css
@import "tailwindcss";

@theme {
  /* Golden age Hollywood palette */
  --color-cinema-50: #faf9f7;
  --color-cinema-100: #f2f0eb;
  --color-cinema-200: #e3ded4;
  --color-cinema-300: #cfc7b8;
  --color-cinema-400: #b5a78f;
  --color-cinema-500: #9d8b6e;
  --color-cinema-600: #8a7860;
  --color-cinema-700: #726350;
  --color-cinema-800: #5e5244;
  --color-cinema-900: #4d4339;
  
  /* Accent: Art deco gold */
  --color-gold-400: #d4af37;
  --color-gold-500: #c5a028;
  --color-gold-600: #a6861f;
  
  /* Film noir shadows */
  --color-noir-800: #1a1a1a;
  --color-noir-900: #0d0d0d;
  
  /* Typography */
  --font-display: "Playfair Display", ui-serif, serif;
  --font-sans: "Inter", ui-sans-serif, system-ui;
}

/* Art deco decorative elements */
.deco-border {
  border-image: linear-gradient(
    to right,
    transparent,
    var(--color-gold-500),
    transparent
  ) 1;
}
```

### Visual Treatment
- Film posters with elegant shadows and borders
- Art deco inspired decorative elements
- High contrast for readability
- Cinematic aspect ratios for hero images
- Elegant serif typography for titles

---

## DEPLOYMENT & AUTOMATION

### GitHub Actions Workflow

```yaml
name: Generate Classic Film Content

on:
  schedule:
    - cron: '0 3 * * 2,5'  # Tuesday and Friday
  workflow_dispatch:
    inputs:
      film:
        description: 'Film slug to generate/enrich'
        required: false
      decade:
        description: 'Decade to bulk generate'
        required: false

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - name: Generate content
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          if [ -n "${{ inputs.film }}" ]; then
            npx tsx scripts/generate-film.ts "${{ inputs.film }}"
          elif [ -n "${{ inputs.decade }}" ]; then
            npx tsx scripts/bulk-generate-decade.ts ${{ inputs.decade }}
          else
            npx tsx scripts/enrich-existing.ts
          fi
```

### Content Expansion Strategy

1. **Phase 1:** 500 most iconic classic films with full sections
2. **Phase 2:** Expand to 2,000 films, add 1,000 actor profiles
3. **Phase 3:** Complete 5,000 film database, all major actors
4. **Phase 4:** Deep enrichment—every film gets all section types

---

## REVENUE OPTIMIZATION

- **Streaming Affiliates:** "Watch on [Service]" buttons with affiliate links
- **Physical Media:** Amazon affiliate links for DVDs, Blu-rays, Criterion Collection
- **Film Festival Advertising:** TCM, local classic film festivals
- **Merchandise:** Vintage poster reproductions, classic film apparel
- **Schema.org Movie Markup:** Rich results with ratings, cast, streaming availability

---

## EXPECTED OUTPUT

When executing this prompt, the AI agent should produce:

1. Complete Prisma schema with film, person, section models
2. Generator scripts with era-specific prompts
3. Next.js 16 app with film/person/decade routes
4. Component library with cinematic presentational components
5. Tailwind v4 theme with art deco influences
6. Search implementation with genre/decade facets
7. GitHub Actions for content generation and enrichment

**START BUILDING.**
