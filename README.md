# Constellation Studio

A presentation system that takes scattered ideas, data points, and technical details and arranges them into clear, beautiful, executive-ready presentations and walking decks. Built for technical thinkers communicating to nontechnical audiences. Designed for personal use initially, with architectural flexibility to scale to teams and beyond.

## Core Problem and Solution

Technical experts often struggle to translate complex work into clear, visually compelling presentations for nontechnical audiences. Design perfectionism can consume hours without adding strategic value. Junior professionals lack frameworks for structuring technical information for executive audiences. Mid-career professionals need to balance speed with quality when communicating impact.

Constellation Studio provides modular, reusable presentation templates paired with a design system that maintains brand consistency and editorial clarity. Users input narrative briefs and raw data; the system generates complete deck structures with multiple design options, reducing design iteration time while preserving the ability to refine output.

## Target Audience

**Primary (Initial)**
Kate—analytics leader who demands high design fidelity but has limited time for design perfectionism.

**Secondary (Future Scale)**
Junior analysts and product professionals who understand the technical work but lack frameworks for translating it clearly to executives. Mid-career professionals balancing speed and quality in high-stakes presentations. Nontechnical product owners and leaders who need to communicate data-driven ideas with confidence and visual impact.

## Brand Voice and Tone

Approachable, warm, and playful without being frivolous. Solves real problems but in a human, accessible way—not corporate-sterile. Speaks to both junior professionals learning how to frame their work and seasoned leaders optimizing their communication. Confident but humble, recognizing that beautiful presentations amplify good ideas but don't replace them. Respects the user's time and intelligence.

## Design System Overview

Constellation Studio inherits its design system from the [Kate Haan brand book](https://github.com/kaitwaite/katehaan-brand-book/tree/main/design-system).

**Color Palette:** Pine, Fern, Sage, Bone, Linen, Mustard, Amber, Rust, Terra—an earthy, grounded palette that feels professional without being corporate.

**Typography:** Cormorant Garamond (display), Outfit (body), DM Mono (code/data).

### Core Design Principles

- **Editorial clarity:** Every slide has a clear takeaway or key message, even when dense with data.
- **Visual hierarchy:** Strategic use of color, scale, and whitespace guides the eye.
- **Variety in layout:** Consecutive slides vary in structure to maintain engagement and prevent monotony.
- **Chart design:** Charts and data visualizations prioritize readability and context over decoration.
- **Optional callouts:** Key insights are highlighted only when content density warrants emphasis.
- **Metadata clarity:** Data sources, date ranges, and context are always documented in footers.

### Unified Foundation, Distinct Expression

Constellation Studio uses a shared color palette, typography, and core design principles across all applications. However, each product or use case expresses these elements with its own personality and visual language. For example, a party planning tool might emphasize playful accents and celebration, while an analytics presentation system emphasizes clarity and restraint. The system is flexible enough to support these variations while maintaining brand cohesion.

## Template Inventory

### Core Templates

- **Title Slide** — 3 variations
- **Welcome Slide** — 3 variations
- **Table of Contents** — 1 layout
- **Section Divider** — 3 variations (editorial-heavy for light topics; editorial-left, text-right for denser content)
- **Data Slides** — Multiple variations with layout flexibility (text-left/chart-right as default with variance across consecutive slides)
- **Table Slides** — With visual interest such as sparklines, conditional formatting, in-cell bars
- **Scenario Tables** — Claude-recommended best practices for conservative/moderate/aggressive comparison layouts
- **Dense Editorial Slides** — Claude-recommended approaches for engineering diagrams, product releases, complex content
- **Appendix Slides** — Distinct visual treatment to signal "bonus material"
- **Closing Slide** — 3 variations for formal meetings

### Design System Components

- **Chart Design Principles and Style Guide** — To be refined after first build

## Output Modes

Every deck supports two output modes from a single source of truth:

- **Presentation Deck** — Visual, sparse, used live in meetings. Explanatory context lives in speaker notes.
- **Walking Deck** — Same layout structure, but explanatory text baked in as visible content for recipients who weren't in the meeting.

## Metadata

Every deck captures the following metadata via a template:

- **Presenter Name**
- **Date Range**
- **Data Source** (dashboard URL or source name)

## Success Metrics

- **Time to completion:** Full deck generation and refinement in half the time of traditional PowerPoint workflow.
- **Quality bar:** Output is immediately shareable and requires minimal tweaks; aesthetic matches or exceeds personal standards without additional design perfectionism.
- **Confidence:** User feels proud of the work and doesn't second-guess design choices.

## Future Roadmap

### Phase 1: Template Design and Refinement (Current)
Use Claude Design to build, test, and lock the complete template library and design system. Export working PPTX templates and document design intent for programmatic use.

### Phase 2: Programmatic Documentation
Document all templates, design principles, and layout logic in a format that can be consumed by an AI agent (Claude Code or similar). Create a specification for how narrative briefs and data inputs map to template selections and population.

### Phase 3: Web Application
Build a web interface where users input narrative briefs, data, and metadata. System calls Claude to generate complete decks based on Phase 1 templates and Phase 2 specifications. Users can download as PPTX, PDF, or share internally. Maintain design fidelity across all outputs.
