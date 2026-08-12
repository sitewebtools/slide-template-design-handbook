# Template Anatomy: From Theme to Slide

A presentation template is more than a set of finished example slides. Understanding its layers makes adaptation faster and prevents one-off formatting from slowly breaking the system.

## Five Layers to Inspect

### Theme

The theme contains global assets and defaults: typefaces, color roles, background styles, effects, and sometimes language or size settings. Theme colors should have functional names or stable roles, not simply a collection of attractive swatches.

Ask whether changing a theme value updates all appropriate objects. If dozens of shapes keep a manually assigned color, the system is difficult to maintain.

### Master

The master controls elements shared across layouts: background, guides, footer positions, logos, and default placeholder styling. Content that appears on every slide may belong here, but persistent elements can consume space, confuse reading order, or become impossible for an ordinary editor to remove.

### Layout

A layout defines a recurring information structure such as title, section transition, comparison, image with explanation, or evidence chart. A strong layout describes a function, not a topic. “Comparison with evidence” is more reusable than “Marketing comparison.”

### Placeholder

Placeholders signal editable roles for titles, body text, images, charts, and media. They support consistent replacement and can improve accessibility when used correctly. Loose text boxes may look identical but do not behave like structured placeholders.

### Component

Components are repeated patterns within or across layouts: callouts, quotation blocks, process steps, data labels, citations, and navigation markers. Office presentation formats may not support formal component libraries, so maintainers need documented construction rules.

## Run an Anatomy Audit

Open a copy of the file and record:

```text
Slide size and orientation:
Theme fonts and fallback fonts:
Theme color roles:
Number of masters:
Number of layouts:
Layouts with unique educational functions:
Persistent master elements:
Placeholder types and reading order:
Repeated components:
Hidden slides or sample content:
External links, media, and embedded fonts:
```

Delete nothing during the first inspection. Some apparently unused masters support copied slides or alternate language versions.

## Detect a Weak System

Warning signs include:

- many nearly identical layouts with unclear names;
- manually formatted titles that ignore the master;
- image boxes that crop faces, labels, or diagrams unpredictably;
- colors used by appearance rather than semantic role;
- footer text too small to read or edit;
- logo placement that competes with titles and data;
- decorative shapes included in the reading order;
- layouts that depend on unavailable fonts;
- sample charts whose styles disappear when data are replaced;
- every example working only with short placeholder text.

These are maintenance problems, not merely aesthetic flaws.

## Name Layouts by Communication Job

Useful names reveal intent:

- Opening question
- Section orientation
- Claim with evidence
- Two-position comparison
- Process with decision point
- Full-width data figure
- Annotated artifact
- Practice instructions
- Reflection and next action
- Sources and image credits

Avoid numbering layouts without descriptions. Editors should not have to remember that “Layout 14” is the accessible chart option.

## Placeholder Stress Test

Replace sample content with realistic material:

- a two-line title containing a long technical term;
- a portrait and landscape image;
- a table with meaningful row and column labels;
- a quotation requiring source attribution;
- a chart with several series and long category names;
- a paragraph in a language that expands relative to English;
- a slide requiring a visible limitation or uncertainty statement.

Record whether content reflows, becomes unreadable, overlaps, or loses hierarchy. Do not shrink text until it fits; first decide whether the layout is appropriate.

## Minimum Documentation for a Shared Template

Include the intended slide size, supported software versions, installed or substitute fonts, color roles, layout index, image-cropping behavior, chart conventions, accessibility expectations, and licensing information. Add a change log when the template is maintained across courses or terms.

A documented modest template is more useful than an elaborate file that only its original designer can safely edit.
