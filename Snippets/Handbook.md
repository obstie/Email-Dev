# My HTML Email Developer Handbook

*A personal reference book for building reliable HTML emails.*

## Chapter 1 – Understanding CSS Styling

CSS controls how HTML elements look and behave.

I don't need to memorise every CSS property. I need to understand what I want to achieve, identify the correct property and know how to use it.

My approach:

1. Identify the problem.
2. Find the property that controls it.
3. Understand what the property does.
4. Apply it.
5. Test the result.

---

## Chapter 2 – The Three Main Containers

### 1. Outer Wrapper

**Purpose:** Holds the entire email and controls the outside background.

| Property | Function |
|---|---|
| `width: 100%` | Uses the available width. |
| `margin: 0` | Removes outside margin. |
| `padding: 0` | Removes internal spacing. |
| `background-color` | Sets the outside background. |

### 2. Main Container

**Purpose:** Controls the overall width of the email.

| Property | Function |
|---|---|
| `width: 100%` | Allows the container to shrink on narrower screens. |
| `max-width: 600px` | Stops the container growing beyond 600px. |
| `margin: 0 auto` | Centres the container horizontally. |
| `background-color` | Sets the email's main background. |
| `box-sizing: border-box` | Includes padding and borders in the declared width. |

### 3. Content Wrapper

**Purpose:** Holds the actual email sections and controls their internal spacing and default text appearance.

| Property | Function |
|---|---|
| `width: 100%` | Uses the available content width. |
| `padding: 20px` | Creates space between content and container edges. |
| `box-sizing: border-box` | Includes padding and borders in the width. |
| `font-family` | Sets the default font for text inside. |
| `font-size` | Sets the default text size. |
| `line-height` | Controls the distance between lines. |
| `color` | Sets the default text colour. |

**Important:** These are starting defaults. Different email sections may need different spacing, colours and typography.

---

## Chapter 3 – Typography: Making Text Readable

Typography controls how text looks and how easily people can read it.

### 1. Font Family

Example: `font-family: Arial, Helvetica, sans-serif;`

**Purpose:** Chooses the typeface.

- Arial is a practical email-safe choice.
- Helvetica is a fallback.
- Sans-serif is the generic fallback.

### 2. Font Size

Example: `font-size: 16px;`

**Purpose:** Controls the size of the text.

Typical starting points:

| Text type | Starting size |
|---|---:|
| Main heading | 28–36px |
| Section heading | 20–24px |
| Body paragraph | 14–16px |
| Small supporting text | 12–14px |
| Button text | 14–16px |

These are guidelines, not fixed rules.

### 3. Line Height

Example: `line-height: 24px;`

**Purpose:** Controls the vertical spacing between lines of text.

For comfortable body text, a useful starting point is approximately 1.4–1.6 times the font size.

For example:
- Font size: 16px
- Line height: 24px

### 4. Font Weight

Examples:
- `font-weight: normal;`
- `font-weight: bold;`
- `font-weight: 700;`

**Purpose:** Controls how thick or bold the text appears.

Use boldness to establish importance and hierarchy.

### 5. Text Alignment

Examples:
- `text-align: left;`
- `text-align: center;`
- `text-align: right;`

**Purpose:** Controls horizontal text alignment inside an element.

It does not vertically centre content.

### 6. Text Colour

Example: `color: #1E2022;`

**Purpose:** Sets the colour of text.

Always consider contrast and readability.

---

## Chapter 4 – Paragraphs and Headings

### Paragraphs

A useful starting style:

- Font family: Arial, Helvetica, sans-serif
- Font size: 16px
- Line height: 24px
- Colour: #1E2022
- Margin: 0 0 16px

**Why use these properties?**

| Property | Function |
|---|---|
| `font-family` | Controls the typeface. |
| `font-size` | Controls text size. |
| `line-height` | Controls spacing between lines. |
| `color` | Controls text colour. |
| `margin` | Controls space outside the paragraph. |

I should explicitly set paragraph margins instead of relying on browser defaults.

### Headings

A useful starting style for a main heading:

- Font family: Arial, Helvetica, sans-serif
- Font size: 30px
- Line height: 36px
- Font weight: bold
- Margin: 0 0 16px
- Colour: #1E2022

**Remember:** Headings have default browser margins too. Set their margins deliberately.

---

## Chapter 5 – Spacing

Spacing is one of the most important parts of email layout.

### Margin

**Purpose:** Creates space outside an element.

Use it when you want distance between separate elements.

Example situations:
- Space below a paragraph.
- Space below a heading.
- Space between two sections.

### Padding

**Purpose:** Creates space inside an element, between its content and its boundary.

Example situations:
- Space around text inside a section.
- Space inside a button.
- Space between content and a container edge.

### Margin vs Padding

| Margin | Padding |
|---|---|
| Outside the element | Inside the element |
| Separates elements | Gives content breathing room |
| Does not create internal space | Can increase the element's total size |

### Common spacing values

A useful starting scale:

- 4px – very small gap
- 8px – small gap
- 12px – compact spacing
- 16px – standard spacing
- 20px – comfortable spacing
- 24px – larger spacing
- 32px – section spacing

I should use consistent spacing instead of choosing random values throughout an email.

---

## Chapter 6 – Width and Alignment

### Width

Example: `width: 100%;`

Controls the width an element tries to occupy.

### Max Width

Example: `max-width: 600px;`

Sets an upper limit on the element's width.

### Box Sizing

Example: `box-sizing: border-box;`

Makes padding and borders count within the declared width.

This helps prevent elements from becoming wider than expected.

### Vertical Alignment

Example: `vertical-align: top;`

Controls alignment of inline-level and table-cell content.

It is useful for inline-block columns and table cells.

It does not centre an image vertically inside an ordinary block container.

### Text Alignment

Example: `text-align: center;`

Centres inline content, such as text and inline images, horizontally.

It does not control vertical positioning.

---

## Chapter 7 – Images

Useful image defaults:

| Property | Function |
|---|---|
| `display: block` | Removes the small inline-image gap below an image. |
| `width` | Controls displayed image width. |
| `height: auto` | Preserves the image's proportions. |
| `border: 0` | Helps avoid unwanted image borders. |
| `alt` | Provides alternative text if the image cannot be displayed. |

Images should have meaningful alternative text where they convey information.

For email layouts, images are often best displayed as block elements.

---

## Chapter 8 – Links and Buttons

### Links

Useful properties:

- `color` – controls link text colour.
- `text-decoration` – controls underlining.
- `font-family` – controls the typeface.
- `font-size` – controls text size.

### Buttons

A button-style email link commonly uses:

- `display: inline-block`
- `padding`
- `background-color`
- `color`
- `text-decoration: none`
- `font-size`
- `line-height`
- `font-weight`

**Important:** Many email buttons are styled anchor (`<a>`) elements, not ordinary form buttons.

---

## Chapter 9 – Email Development Rules

1. Set explicit typography and spacing rather than relying on browser defaults.
2. Use simple, predictable layouts.
3. Use inline CSS for important styling.
4. Don't assume every email client renders HTML the same way.
5. Don't use `min-height` as a substitute for proper spacing.
6. Don't use arbitrary padding to position images.
7. Don't assume `vertical-align` works on every element.
8. Test columns at their actual available widths.
9. Use tables where reliable email-client layout requires them.
10. Remember that classic Outlook for Windows uses a different rendering approach from modern email clients.

### Outlook reminder

A div-based layout is useful for modern email clients, but it is not a complete solution for classic Outlook for Windows.

I will learn how to create suitable table-based Outlook alternatives using MSO conditional comments.

I should not assume that every Outlook application uses the same rendering engine.

---

## Chapter 10 – How I Should Use This Handbook

I should not blindly paste every property into every element.

Instead:

1. Start with my three-container foundation.
2. Identify the element I am building.
3. Consult the relevant chapter.
4. Choose the properties that serve a purpose.
5. Apply the styles.
6. Preview and test.
7. Record any mistakes and corrections.

### My learning rule

I don't have to memorise every CSS property.

I do need to understand:
- What the property does.
- Why I am using it.
- Which element needs it.
- What happens if I remove or change it.

This handbook is my reference. My projects are where I develop the skill.