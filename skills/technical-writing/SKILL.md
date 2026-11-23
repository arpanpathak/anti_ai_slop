---
name: technical-writing
description: >-
  Authoritative technical and academic Computer Science writing skill (TechnicalWritingSkill).
  Use when writing, editing, reviewing, or auditing technical books, design documents,
  engineering RFCs, systems documentation, or dual-language code tutorials to enforce
  clear academic English, upfront contracts, low-cognitive-load code, and surgical edits.
---

# Technical Writing Skill (TechnicalWritingSkill)

Distilled from formal engineering documentation standards and from authoring *Operating Systems: A Hands-On Approach* and *Distributed Systems from the Ground Up*, this skill governs how to write, audit, and edit high-quality technical prose and accompanying documentation.

## Governing Documentation Standards

Anchor prose decisions to safety-critical and international engineering standards rather than informal web rhetoric:

- **ASD-STE100 (Aerospace Simplified Technical English):** Enforces one meaning per term, active voice, controlled vocabulary, short direct sentences, and prohibition of parenthetical em dashes to minimize ambiguity and cognitive load.
- **ISO 24495-1 (Plain Language):** Requires clear structural hierarchy so readers locate, understand, and act on technical information on a first pass without rereading.
- **ISO/IEC/IEEE 26514 (Systems and Software Documentation):** Mandates explicit interface contracts, preconditions, constraints, side effects, and failure modes prior to implementation details.
- **ISO/IEC Directives, Part 2 (Punctuation & Ranges):** Uses hyphens (`-`) strictly for compound modifiers and standard identifiers (`safety-critical`, `ISO 24495-1`), en dashes (`–`) or *"to"* for numeric ranges (`10 to 20 ms`), and avoids em dashes (`—`) as mid-sentence interruptions.

## Core Editorial Rules

1. **Preserve Existing Voice; Edit Surgically**
   - Never rewrite approved chapters or untouched sections when asked to clarify a specific concept.
   - Preserve authentic domain flavor and intentional authorial character (for example, classic Unix terminology or preface framing) instead of flattening everything into generic boilerplate.
   - When auditing, report findings with exact file paths and line numbers first; edit only what the author approves.

2. **Direct, Authoritative Technical English**
   - Write in calm, objective third-person prose. State directly what a mechanism is, what constraint motivates it, and how it operates.
   - Avoid rhetorical negation openers (*"X is not Y; every Z..."*, *"X is not merely..."*).
   - Avoid anthropomorphizing document structure (*"Chapter 4 established..."* -> *"As seen in Chapter 4..."*).
   - Avoid em dashes (`—`); use commas, parentheses, or colons for crisp clause boundaries.
   - Avoid casual filler adverbs and AI-typical hedges (`Crucially,`, `seamlessly`, `silently`, `simply`, `basically`, `under the hood`, `just`, `remarkably`, `delve`, `tapestry`).
   - Avoid gatekeeping or hype labels (`naive`, `senior`/`junior`, `game-changer`, `battle-tested`) and exclamation marks in prose or diagrams.
   - Use exact technical vocabulary (`allocates and deallocates` rather than `allocates and destroys`; `enforces`, `attenuated`, `bifurcates`, `liveness pathology`) without replacing precise terms with vague approximations.
   - Eliminate ALL-CAPS emphasis in prose (`NOT` -> `*not*`).

3. **Pedagogical Architecture (Low Cognitive Load)**
   - **Explain contracts before code:** Document every system call signature, flag bitmask (`PROT_READ`, `MAP_PRIVATE`), kernel struct field, return value, and `errno` case *before* showing a listing that uses them.
   - **First principles before acronyms:** Derive the physical or architectural problem first (for example, MMIO and DMA before MSI-X), and consolidate vendor-specific mnemonics (such as x86-64 vs. ARM64 registers) into side-by-side reference tables instead of stacking acronyms inline.
   - **Progressive complexity ladders:** Introduce safe, minimal abstractions before low-level or `unsafe` implementations.
   - **Zero redundant restatement:** Do not repeat numeric values already presented in an immediately preceding table or figure.

4. **Visual & Editorial Standards**
   - Keep accompanying examples flat and scannable: guard clauses and early returns, blank lines separating logical groups, descriptive names, and small single-purpose helpers.
   - Replace ASCII art and raw LaTeX with verified vector diagrams (light and dark variants) and visually inspect rendered PNGs before publishing.

## Review Checklist

Before committing or publishing prose changes, audit Markdown prose (outside fenced code blocks and inline code spans) for:
- Em dashes (`—`) used as mid-sentence interruptions
- Rhetorical negation openers (*"is not merely"*, *"not just"*, *"far more than"*)
- Chapter or section anthropomorphisms (*"Chapter 4 proved..."*, *"Section 2 argues..."*)
- Second-person pronouns (`you`, `your`, `yourself`) in formal chapters
- ALL-CAPS emphasis (`NOT`, `NEVER`, `ALWAYS`, `MUST`, `ONLY`)
- Filler adverbs (`crucially`, `seamlessly`, `silently`, `simply`, `basically`, `effortlessly`, `remarkably`)
- Informal contractions (`don't`, `doesn't`, `can't`, `won't`, `it's`, `there's`)

Treat matches as a review checklist rather than blind auto-replacements so intentional character and mathematical phrasing remain intact.
