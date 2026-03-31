# Family Tree App — Geni.com Style Platform

**Status:** 🔮 Future Project
**Created:** 2026-03-31
**Type:** Web Application
**Priority:** Medium

---

## Project Overview

Build a comprehensive, interactive family tree application similar to [Geni.com](https://www.geni.com) that allows the Clifford family (and eventually other families) to:

- Visualise family relationships in an intuitive, graphical tree format
- Collaboratively add and edit family information
- Upload photos, documents, and stories
- Search and browse family history
- Share access with family members

---

## Target Audience

**Primary:** Clifford family (immediate and extended)
**Secondary:** Other families who want to use the platform

---

## Core Features

### Phase 1 — MVP (Minimum Viable Product)
- [ ] **Interactive Family Tree Viewer**
  - Zoomable, pannable tree visualization
  - Click on any person to see details
  - Expand/collapse branches
  - Search for people by name

- [ ] **Person Profiles**
  - Name, dates (birth/death), photos
  - Biographical information
  - Relationships (parents, spouse, children)
  - Notes and stories

- [ ] **Add/Edit Family Members**
  - Simple form to add new people
  - Edit existing information
  - Link relationships (parents, spouses, children)

- [ ] **Import/Export**
  - Import from GEDCOM files (standard genealogy format)
  - Export data as GEDCOM
  - Export family tree as image/PDF

### Phase 2 — Collaboration
- [ ] **User Accounts**
  - Family member registration
  - Permission levels (view, edit, admin)
  - Profile management

- [ ] **Activity Feed**
  - Recent changes log
  - Who added what/when
  - Comments and discussions

- [ ] **Photo Gallery**
  - Upload photos for people
  - Tag people in photos
  - Album organisation

### Phase 3 — Advanced Features
- [ ] **Smart Matching**
  - Suggest possible duplicates
  - Hint at missing information
  - Relationship calculator (how are X and Y related?)

- [ ] **Timeline View**
  - Family events on a timeline
  - Historical context integration
  - Milestones and anniversaries

- [ ] **Privacy Controls**
  - Control visibility of living people
  - Hide sensitive information
  - Granular permissions per branch

---

## Tech Stack Considerations

### Frontend
- **Framework:** Next.js 14+ (App Router)
- **UI Components:** shadcn/ui (consistent with Eden Digital projects)
- **Tree Visualization:** D3.js, React Flow, or similar
- **Styling:** Tailwind CSS

### Backend
- **API:** Next.js API Routes or separate Node.js/Express backend
- **Database:** PostgreSQL (Neon via Vercel Marketplace) or Supabase
- **Authentication:** Clerk (via Vercel Marketplace) or Auth.js

### Hosting
- **Platform:** Vercel (existing account)
- **Domain:** family.clifford.edendigital.io or similar

### Data Storage
- **Database:** Neon Postgres (family tree data, relationships)
- **Storage:** Vercel Blob (photos, documents)
- **CDN:** Vercel Edge Network (static assets)

---

## Data Model (Initial Thoughts)

### Person Table
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| first_name | string | |
| last_name | string | Maiden name when applicable |
| birth_name | string | Full name at birth |
| birth_date | date | |
| death_date | date | Nullable |
| gender | enum | male, female, other, unknown |
| bio | text | Biographical notes |
| is_living | boolean | Privacy flag |
| created_at | timestamp | |
| updated_at | timestamp | |
| created_by | UUID | User who created |

### Relationships Table
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| person_id | UUID | Foreign key to Person |
| related_person_id | UUID | Foreign key to Person |
| relationship_type | enum | parent, child, spouse, sibling |
| created_at | timestamp | |

### Photos Table
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| person_id | UUID | Foreign key to Person |
| url | string | Vercel Blob URL |
| caption | text | |
| uploaded_at | timestamp | |
| uploaded_by | UUID | User who uploaded |

---

## Existing Resources

### Data Already Collected
- ✅ **Mum's Side (Virge/Fernandez/Rozario)** — Well documented
  - Detailed family tree in `./data/`
  - Mermaid diagrams created
  - Relationships mapped

- 🔄 **Dad's Side (Gomez)** — Placeholder, needs research

### Assets Ready to Import
- Mermaid diagrams (can be reference for structure)
- Markdown documentation (can seed initial data)

---

## Open Questions

1. **Scope:** Should this be Clifford-family-only or multi-family from day one?
2. **Hosting:** Use existing Eden Digital Vercel account or separate project?
3. **Authentication:** Simple invite-only or open registration?
4. **Monetisation:** Free for family, or consider paid features later?
5. **Mobile:** Responsive web only, or native apps eventually?

---

## Next Steps (When Ready to Build)

1. **Research Phase** (1 week)
   - [ ] Evaluate existing family tree platforms (Geni, Ancestry, MyHeritage)
   - [ ] Define feature priorities for MVP
   - [ ] Create detailed wireframes/UX mockups
   - [ ] Choose final tech stack

2. **Design Phase** (1-2 weeks)
   - [ ] Design database schema
   - [ ] Create UI mockups (tree viewer, person profile, forms)
   - [ ] Plan MVP features vs. future roadmap
   - [ ] Set up development environment

3. **Development Phase** (6-8 weeks for MVP)
   - [ ] Set up Next.js project with chosen stack
   - [ ] Implement database schema
   - [ ] Build tree visualization component
   - [ ] Create person profile pages
   - [ ] Build add/edit forms
   - [ ] Implement authentication
   - [ ] Add import/export functionality
   - [ ] Test with existing family data
   - [ ] Deploy to Vercel

4. **Launch Phase**
   - [ ] Onboard family members
   - [ ] Gather feedback
   - [ ] Iterative improvements

---

## Dependencies

- **Data:** Complete documentation in `./data/`
- **Design:** Eden Digital brand guidelines, shadcn/ui components
- **Hosting:** Vercel account, Neon database (via Marketplace)
- **Authentication:** Clerk or similar (via Marketplace)

---

## Notes

- This is a **personal/family project**, not a commercial product initially
- Focus on **usability for non-technical family members**
- **Privacy-first** approach — control over living people's information
- Can start with just the Clifford family and expand later

---

## Document History
| Date | Changes |
|------|---------|
| 2026-03-31 | Project created, initial spec and roadmap defined |
| 2026-03-31 | Moved from `~/AI_Library/` to `~/my-ai-projects/` |
| 2026-03-31 | Consolidated family data into `./data/` folder |

---

*See `./data/` for the family research and documentation that will seed this application.*
