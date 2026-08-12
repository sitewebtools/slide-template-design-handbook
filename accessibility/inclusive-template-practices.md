# Inclusive Template Practices

An accessible template does not guarantee an accessible presentation, but it can make correct authoring the easiest path. A poorly structured template forces every user to rediscover and repair the same defects.

## Build Accessibility Into Layouts

Each layout should provide:

- a unique slide-title placeholder;
- a logical default reading order;
- native text and content placeholders rather than flattened samples;
- sufficient space for readable text;
- high-contrast theme combinations;
- visible link and focus treatment where interaction is used;
- room for captions, source notes, and descriptions;
- instructions that do not depend on color or position alone.

Decorative elements should not interrupt the reading order. Persistent logos and footers should be tested for repetition and relevance rather than automatically exposed on every slide.

## Support More Than One Content Length

Templates often work only with short English sample text. Test titles, labels, and instructions in the languages and disciplines users actually need. Translation can expand text; scientific names, quotations, and institutional titles can be long.

Create an alternate layout rather than allowing automatic font shrinking below an agreed minimum. Do not tell users to “keep it short” when required terminology cannot be shortened responsibly.

## Color and Visual Perception

Use current WCAG guidance as a reference for contrast, while recognizing that slide projection differs from web display. Test common forms of color-vision deficiency and grayscale output. Provide non-color cues for categories, warnings, correct answers, and chart series.

Avoid flashing and unnecessary motion. If animation reveals a process, ensure the stable final state and equivalent explanation remain available.

## Image and Media Placeholders

An image placeholder should remind authors to:

- provide a meaningful alternative for informative content;
- mark purely decorative imagery appropriately;
- retain source and rights information;
- avoid text embedded in images when native text is possible;
- include captions for speech and meaningful sound;
- check that cropping does not remove labels or relevant context.

Placeholder prompts should be removed from the delivered presentation, but the authoring guidance should remain in template documentation.

## Tables, Charts, and Diagrams

Provide simple table layouts with clear header structure. Complex merged cells and empty spacer cells are difficult to navigate. Create chart examples that include units, source, descriptive title, direct labels, and a non-color distinction.

For diagrams, include a place for a concise textual explanation. Arrows, proximity, and color encode relationships that a screen reader cannot infer from separate shapes.

## Compatibility and Export

Accessibility metadata may change across PowerPoint, Google Slides, Keynote, LibreOffice, PDF export, learning platforms, and video. Name the supported authoring environment and test the actual delivery formats.

If a template must work in multiple applications, prefer stable native features and document known losses. “Opens without an error” is not an accessibility test.

## Template-Level Test

Create a test deck using every maintained layout and run:

1. the application's accessibility checker;
2. manual reading-order inspection;
3. keyboard navigation;
4. screen-reader review of representative slides;
5. contrast and non-color checks;
6. caption and transcript checks;
7. zoom and reflow behavior where supported;
8. PDF or video export inspection;
9. projection at realistic distance;
10. editing by a user who did not build the template.

Record the software version, date, defects, and repairs. Repeat the test after changes to masters, layouts, theme fonts, or export settings.

## Author Guidance Belongs With the File

Provide a short accessible guide explaining layout purposes, minimum recommended sizes, alternative-text expectations, image rights, chart rules, reading-order checks, and the process for reporting a defect. A template without guidance transfers hidden design assumptions to every user.
