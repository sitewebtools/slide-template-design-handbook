# Building a Type, Color, and Spacing System

Consistency becomes useful when it carries meaning. This guide describes a small system that can be documented and maintained without turning every slide into an identical arrangement.

## Typography by Role

Define roles before sizes:

- display or opening title;
- ordinary slide title;
- section label;
- body explanation;
- data label and axis text;
- quotation;
- citation, source, or legal line.

Use as few type families as the content requires. Distinction can come from size, weight, spacing, and placement. Decorative display faces often have limited character sets, weak numerals, or poor readability at small sizes; reserve them for roles they can perform.

## Test Font Reality

Check whether the font:

- is licensed for the intended sharing and embedding;
- exists on presentation and recipient devices;
- includes required scripts, mathematical symbols, and punctuation;
- has sufficiently distinct characters such as I, l, 1, O, and 0;
- retains hierarchy when substituted;
- exports correctly to PDF and video.

Document a fallback stack or provide an approved alternative. Converting all text to outlines prevents editing and destroys semantic text access.

## Use Color as a Set of Roles

Define functional tokens, for example:

```text
surface-default
surface-emphasis
text-primary
text-secondary
accent-action
accent-evidence
status-positive
status-caution
status-critical
chart-series-1 ... chart-series-n
```

The actual values may change, but the roles remain understandable. Do not use a status color as decoration elsewhere if it would confuse meaning.

## Contrast and Context

Measure foreground/background combinations and test them in the real delivery environment. Thin type, gradients, transparency, textured images, and bright projection can reduce apparent contrast. A colored shape passing an automated ratio does not guarantee that small text on a projector is readable.

Never make color the sole difference between categories. Add labels, position, shape, pattern, or line style.

## Establish a Spacing Scale

Choose a base unit and a small family of intervals, such as 4, 8, 16, 24, 32, and 48 units. Use the scale for margins, gaps, component padding, and vertical rhythm. Exact values depend on slide dimensions and software; the important property is a repeatable relationship.

Spacing communicates grouping:

- smaller gaps connect label to content;
- medium gaps separate items within a group;
- larger gaps separate sections or ideas;
- outer margins protect content from projection and cropping.

Alignment should follow a visible grid. Centering every object independently often creates accidental, unstable relationships.

## Image Rules

State how photography, illustration, diagrams, and screenshots are treated:

- allowed aspect ratios and crop behavior;
- corner radius and border use;
- caption and credit placement;
- color treatment, if any;
- whether images may sit behind text;
- how informative images receive text alternatives;
- what kind of imagery is inappropriate or stereotypical.

Do not stretch an image to fill a placeholder. Crop with attention to the subject and retain enough resolution for the display.

## Data Display Rules

Charts need a related but distinct system. Define series colors, emphasis behavior, gridline strength, label format, missing-data treatment, source placement, and uncertainty display. Avoid styling charts only to resemble decorative shapes in the template.

## Create a System Sheet

Maintain one documented sheet or slide containing:

- all text roles using realistic long content;
- color roles and tested combinations;
- spacing scale and grid;
- image examples with credits;
- chart and table conventions;
- links, focus states, and status meanings;
- version, maintainer, and last review date.

Change tokens first, components second, and individual slides last. This order keeps adaptation coherent and makes future revisions less expensive.
