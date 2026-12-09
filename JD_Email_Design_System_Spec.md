# Design System Spec: Job Description Email Family

**For:** any AI agent or designer building a new HTML email in the Job Description approval chain (HRBP, HR Ops, Compensation, manager notifications and so on).
**Owner:** Eric Diaz, HR Operations.
**Reference implementation:** `New_Position_HR_Review_Email.html`. Attach it with this spec. Every snippet below is copied from that file, or produced by the same code that generated it, so it matches exactly.

**Goal:** every new email must look like part of the same family, even when its content and section order are completely different. You change the words, the placeholders and which components appear. You don't change how the components look.

---

## 0. How to use this spec

1. **Start from the page skeleton in section 2.** Copy it exactly as written.
2. **Build the email from the components in section 5.** Copy each component's HTML exactly, then change only:
   - the visible text (follow the copy rules in section 6);
   - the `{{Placeholder}}` names;
   - which of a component's documented variants you use.
3. **If you need something that isn't here,** build it from the tokens in section 3 (colors, type, spacing, borders) and the layout rules in section 4. Don't introduce new colors, fonts, sizes or radii.
4. **Follow the template conventions in section 7** for placeholders, optional blocks and repeats.
5. **Run the QA checklist in section 9** before handing back.

**Hand back for every new email:**
- the template, as one `.html` file;
- one or more filled preview files;
- a placeholder list: every `{{…}}`, `BLOCK:` and `REPEAT:` name used, with any new names flagged;
- a short note of any component you changed, and why.

---

## 1. Rendering targets and hard technical rules

The emails are sent by Power Automate (Office 365 Outlook, "Send an email (V2)"). They must render in:
- classic desktop Outlook (Word rendering engine; the strictest target);
- new Outlook and Outlook on the web;
- Outlook mobile (iOS and Android);
- Gmail.

| Rule | Detail |
|---|---|
| Layout | `<table role="presentation" cellpadding="0" cellspacing="0" border="0">` only. No flexbox, grid, `position`, floats or `<div>` layout. The only `<div>` allowed is the hidden preheader. |
| Width | One centered column, 600px max. Outer table `width="100%"`, inner container `width="100%"` with `max-width:600px`, plus the MSO conditional 600px wrapper (see the skeleton). |
| CSS | Inline `style="…"` on every element. The only `<style>` block is the head block in the skeleton (reset, `.rich` list styling, mobile media query). Never add classes beyond those listed in section 4.4. |
| Backgrounds | Solid colors only. Set **both** `bgcolor="#HEX"` and `background-color:#HEX` on every colored cell. No images, gradients, shadows or animation. |
| Fonts | System fonts only: Tahoma (headings) and Arial (body). No web fonts. |
| Images | None. Icons are text glyphs in colored circles. |
| Buttons | The bulletproof pill pattern only (section 5.19): `mso-padding-alt` on the cell plus `display:inline-block` and padding on the link. |
| Rounded corners | Decoration only. Desktop Outlook shows them square, and nothing may depend on them. |
| Encoding | **ASCII-only file.** Every non-ASCII character is an HTML entity: `&#8217;` (’), `&#8220;` (“), `&#8221;` (”), `&middot;` (·), `&mdash;` (—), `&#9679;` (●), and so on. |
| Interactivity | No JavaScript, forms, inputs or iframes. Outlook strips them. |
| Size | Keep the final HTML well under 100 KB (Outlook clips long emails). The reference is about 58 KB. |
| Attributes | Quote every attribute value and close every non-void element. |

---

## 2. Page skeleton (copy exactly as written)

Every email in the family starts and ends like this. Sections go between the two halves, and **each section is one `<tr>…</tr>` row of the container table**. Change only the `<title>` text.

```html
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<title>New Position Request #{{RequestID}}</title>
<!--[if mso]><style>table,td,p,a{font-family:Arial,Helvetica,sans-serif;}</style><![endif]-->
<style>
body{margin:0;padding:0;}table{border-spacing:0;}td{padding:0;}
.rich ul{margin:0 0 0 20px;padding:0;}.rich li{margin:0 0 8px 0;}.rich p{margin:0 0 10px 0;}
@media only screen and (max-width:620px){
 .px{padding-left:16px !important;padding-right:16px !important;}
 .h1{font-size:24px !important;line-height:31px !important;}
 .col{width:100% !important;}
 .col-pad{padding:0 0 16px 0 !important;border-left:0 !important;}
 .stack{display:block !important;width:100% !important;text-align:left !important;}
 .stack-gap{padding:10px 0 0 0 !important;}
}
</style>
</head>
<body style="margin:0;padding:0;background-color:#E6E6E6;">
<div style="display:none;font-size:1px;line-height:1px;max-height:0;max-width:0;opacity:0;overflow:hidden;mso-hide:all;color:#E6E6E6;">{{Preheader}}</div>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#E6E6E6" style="background-color:#E6E6E6;"><tr><td align="center">

<!--[if mso]><table role="presentation" width="600" align="center" cellpadding="0" cellspacing="0" border="0"><tr><td><![endif]-->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" class="container" bgcolor="#FFFFFF" style="width:100%;max-width:600px;background-color:#FFFFFF;">

<!-- SECTION ROWS GO HERE: each section is one <tr>...</tr> -->

</table>
<!--[if mso]></td></tr></table><![endif]-->

</td></tr></table>
</body>
</html>
```

---

## 3. Design tokens

### 3.1 Colors

Use only these colors. "On" means the background the color is used against.

| Token | Hex | Used for |
|---|---|---|
| Page background | `#E6E6E6` | Area outside the 600px card, and the hidden preheader text color |
| Card | `#FFFFFF` | Container and white sections |
| Black band | `#000000` | Header and footer bands, header pill text |
| Ink | `#1A1A1A` | Headings, primary text, H1, dark buttons and borders, RESTRICTED badge, featured-card border |
| Body | `#333333` | Long body sentences (framings, explanations) |
| Hero sub | `#444444` | Hero subline, requester detail lines |
| Muted | `#555555` | Sublines, labels, eyebrows, help text, captions |
| Grey band | `#F4F4F4` | Info band, classification band, grey panels |
| Rule | `#E3E3E3` | Section dividers, label/value row lines |
| Card border | `#D4D4D4` | Quote cards, item cards, content cards |
| Document card border | `#CFCFCF` | Non-featured document card |
| Column divider | `#8C8C8C` | Vertical lines between band columns |
| Chip border | `#BDBDBD` | Neutral chips |
| Footer secondary | `#C8C8C8` | Footer small text |
| **Info** circle and accent | `#DCE6F3` / `#2B63B5` | Default icon circle (background / glyph); START HERE badge background |
| **Agent box** | `#EAF1FB` bg, `#2A4F8A` label, `#1F2A37` text | Agent analysis boxes |
| **Review** | `#FFF1CC` / `#7A5200` | Review icon circle, REVIEW badge, review chip, flags band background |
| Review (strong) | `#4A3200` heading text, `#3D2B00` chip text, `#C99A2E` chip border, `#E8C77A` list box border | Flags band |
| **Attention** | `#FDE8E4` / `#A12A12` | Attention icon circle and ATTENTION badge |
| Attention box | `#FDF3F1` bg, `#F0C8C0` border | Blocked-request alert box |
| Negative banner | `#FDE8E4` bg, `#7A1E0E` text, `#A12A12` solid circle | "Not Approved" status banner |
| **Positive** | `#E7F3EC` bg, `#0B4F28` text, `#00843D` solid circle | No-flags band, CONSISTENT badge |
| **Neutral** | `#E6E6E6` / `#3D3D3D` | Neutral icon circle and INFO badge |
| Primary green | `#00843D` | Approve button, the opening quote mark on quote cards |
| Destructive | `#B3261E` | Decline button border and text |
| Solid status pills | `#5F6368` (grey), `#8A4B00` (amber), `#2A4F8A` (blue), `#7A5200` (dark amber) | Per-item status pills with white text |
| Missing-document border | `#E0B54A` | Border of the "document missing" card |
| Redline legend | `#FFFF00` highlight, `#C00000` strikethrough | Only when explaining redlined documents |

### 3.2 Typography

**Font stacks** (always written in full):
- Headings, eyebrows, section labels, H1, header brand: `font-family:Tahoma,Verdana,Segoe,sans-serif;`
- Everything else: `font-family:Arial,Helvetica,sans-serif;`

Desktop Outlook also gets the head rule `table,td,p,a{font-family:Arial,…}`, so **every text element must carry its own inline font-family.**

| Role | Font | Size / line height | Weight | Letter spacing | Color | Case |
|---|---|---|---|---|---|---|
| Header brand | Tahoma | 19 / 24 | bold | 0 | `#FFFFFF` | As written ("Job Description Jarvis") |
| Header pill | Arial | 13 / 16 | bold | 0 | `#000000` on white | Title Case |
| Hero eyebrow | Arial | 12 / 16 | bold | 2px | `#555555` | UPPERCASE |
| Hero H1 | Tahoma | 30 / 38 (mobile 24 / 31) | normal | 0 | `#1A1A1A` | Title Case |
| Hero subline | Arial | 15 / 23 | normal | 0 | `#444444` | Title Case |
| Hero meta line | Arial | 15 / 22 | normal, *italic* | 0 | `#1A1A1A` | Title Case, `&middot;` between parts |
| Section label | Tahoma | 14 / 18 | bold | 2px | `#1A1A1A` | UPPERCASE |
| Section subline | Arial | 15 / 21 | normal | 0 | `#555555` | Title Case |
| Column or sub-label | Tahoma | 13 / 17 | bold | 1.5px | `#1A1A1A` | UPPERCASE |
| Box eyebrow (agent, quote) | Arial | 11 / 14 | bold | 1.5px | `#2A4F8A` agent / `#3D3D3D` quote | UPPERCASE, `&middot;` separator |
| Field label (label/value) | Arial | 12 / 19 | bold | 1px | `#555555` | UPPERCASE |
| Small field label | Arial | 11 / 14 | bold | 1–1.2px | `#555555` | UPPERCASE |
| Body | Arial | 15 / 23 | normal | 0 | `#333333` or `#1A1A1A` | Sentence case |
| Value in label/value | Arial | 15 / 21 | normal | 0 | `#1A1A1A` | As data |
| Summary (featured agent box) | Arial | 16 / 26 | normal | 0 | `#1F2A37` | Sentence case |
| Quote text | Arial | 15 / 23 | normal, *italic* | 0 | `#1A1A1A` | As written by the person |
| Decision-reason quote | Arial | 16 / 25 | normal (not italic) | 0 | `#1A1A1A` | As written |
| Chip | Arial | 13 / 17 | normal (bold for review chips) | 0 | `#1A1A1A` | Sentence or Title Case |
| Badge | Arial | 11 / 14 | bold | 1px | per badge | UPPERCASE |
| Button | Arial | 15 / 20 | bold | 0 | per button | Title Case |
| Help text, captions | Arial | 13 / 19 | normal | 0 | `#555555` | Sentence case |
| Text link | Arial | 15 / 21 (14 / 20 in bands) | bold | 0 | `#1A1A1A`, underlined | Title Case |
| Footer line 1 | Arial | 13 / 20 | bold | 0 | `#FFFFFF` | As written |
| Footer lines 2+ | Arial | 12 / 19 | normal | 0 | `#C8C8C8` | Sentence case |
| Icon glyph | Tahoma | 18 / 40 (14 / 28 small) | bold | 0 | per scheme | Glyph |

### 3.3 Spacing

| Where | Value |
|---|---|
| Container width | 600px. Inner content width is 552px (24px side padding). |
| Header band padding | `18px 24px` |
| Hero padding | `40px 32px 30px 32px` |
| Standard section padding | `28px 24px` |
| Featured or summary section | `26px 24px 28px 24px` |
| Grey band padding | `30px 24px 22px–28px 24px` |
| Decision section padding | `30px 24px 32px 24px` |
| Status band padding | `20px 24px` (flags: `22px 24px 20px 24px`) |
| Document card outer cell | `30px 24px 6px 24px`; inner `22px 22px 20px 22px` |
| Footer padding | `24px 24px 26px 24px` |
| Heading to first content | 16px (`padding-top:16px` on the next row) |
| Between stacked boxes or cards | 12px |
| Between items in a list of cards | 12px (`padding:0 0 12px 0` on each item row) |
| Icon circle to heading text | 14px (`padding-right:14px`) |
| Chip gap | 6px right and 6px bottom (`padding:0 6px 6px 0` on the chip wrapper) |
| Button gap | 10px right and 10px bottom |
| Label/value rows | `9px` vertical padding, 12px gap after the label column |
| Mobile side padding | 16px (from the `.px` class) |

### 3.4 Borders, radii and dividers

| Element | Border | Radius |
|---|---|---|
| Section divider | `border-top:1px solid #E3E3E3` on the section cell | — |
| Label/value row | `border-bottom:1px solid #E3E3E3` | — |
| Band column divider | `border-left:1px solid #8C8C8C` on columns 2+ | — |
| Quote card, item card | `1px solid #D4D4D4` | 6px quote, 8px item card |
| Content or document card | `1px solid #CFCFCF` | 8px |
| **Featured card** | `2px solid #1A1A1A` | 8px |
| Agent box, grey panel, alert box | none (alert: `1px solid #F0C8C0`) | 6px |
| Chip | `1px solid #BDBDBD` (review `#C99A2E`) | 14px |
| Badge or status pill | none | 12px |
| Header pill | none | 16px |
| Button | `2px solid` same as or contrasting the fill | 24px |
| Icon circle | none | half its size (20px for 40px) |
| Count bubble | none | 28px (56px circle) |

### 3.5 Icon glyphs

Icons are a glyph centered in a 40px circle (section 5.4). Use these glyphs consistently, and prefer ones from this list when adding a new section.

| Glyph | Entity | Meaning or section |
|---|---|---|
| @ | `@` | Requested by, person |
| ? | `?` | Why, reasons |
| § | `&#167;` | Sections, at a glance, what was submitted |
| ¶ | `&#182;` | Document |
| ≡ | `&#8801;` | Summary |
| ± | `&#177;` | Changes |
| “ | `&#8220;` | Someone's words, comments, notes |
| ≈ | `&#8776;` | Similarity, comparison |
| → | `&#8594;` | Title, direction |
| ↔ | `&#8596;` | Indirect or indicated fields |
| ↕ | `&#8597;` | Related levels |
| × | `&#215;` | Blocked, declined |
| ! | `!` | Problem, missing |
| # | `#` | Classification, codes |
| ✓ | `&#10003;` | Decision, approved, positive |
| $ | `$` | Compensation |
| ⚑ | `&#9873;` | Flag (prefix inside flag chips) |
| ▲ ■ ● | `&#9650;` `&#9632;` `&#9679;` | Badge prefixes: attention, review, info and agent |

Don't use emoji. U+25B6 (▶) and similar characters turn into emoji on iOS.

---

## 4. Layout system

### 4.1 Band types (each one is a row of the container table)

| Band | Background | Used for |
|---|---|---|
| Header | `#000000` | Always first |
| Hero | white, centered | Always second |
| Grey band | `#F4F4F4` | At-a-glance information (columns), and restricted or reference data |
| Status band | amber `#FFF1CC` (flags), green `#E7F3EC` (all clear), red `#FDE8E4` (not approved) | Directly under the hero or the info band |
| White section | `#FFFFFF` | Most content |
| Card row | white cell holding a bordered card | Document card, the featured item |
| Footer | `#000000` | Always last |

### 4.2 Section dividers

- A white section that follows another **white section** gets `border-top:1px solid #E3E3E3`.
- The first white section after a **band or card** (grey band, status band, document card) gets **no** top rule.
- Grey bands and status bands never get rules. Their color does the separating.
- An optional section that's removed must take its own rule with it, so the rule lives on the section's own cell, never on a neighbor.

### 4.3 Recommended order

1. Header
2. Hero
3. Info band (grey, 2–3 columns)
4. Status band (flags or all clear, approved or not)
5. **Featured action card** (the one thing the reader must open or do)
6. Summary (agent box)
7. Detail sections, ordered by severity: attention, then review, then info
8. Restricted or reference band (grey)
9. Decision section (buttons)
10. Footer

Short notification emails (for example "Returned To HRBP") use only steps 1, 2, a comments section, a compact grey reference band, the decision section and the footer.

### 4.4 Columns and mobile behavior

- **Columns** are "hybrid" tables: `<table align="left" width="N" class="col" style="width:Npx;">` with the content in `<td class="col-pad">`. Side by side, the widths must add up to **552px or less**. On phones they stack to full width.
- **Widths in use:**
  - three columns: `176 + 184 + 184`;
  - two columns: `258 + 286`;
  - two boxes inside a card: `250 + 250`;
  - Related-style rows: `236 + 300`.
- **Mobile classes.** Use exactly these; they're defined in the head block:
  - `.px`: section cell side padding becomes 16px.
  - `.h1`: the H1 becomes 24/31.
  - `.col`: a hybrid column becomes 100% wide.
  - `.col-pad`: column padding becomes `0 0 16px 0` and the left divider is removed.
  - `.stack`: a table cell becomes a full-width block (header brand and pill).
  - `.stack-gap`: a 10px top gap for a stacked cell.
  - `.rich`: styles `<ul>`, `<li>` and `<p>` inside flow-supplied HTML.
- **Phone width:** at a 375px-wide screen the email must not scroll sideways. Long unbreakable strings (file names) need `word-break:break-word;overflow-wrap:anywhere;`. Don't put a `white-space:nowrap` badge beside text that can't wrap; put it on its own line instead.

---

## 5. Components

Copy each snippet exactly, then change only the text and placeholders.

### 5.1 Header bar
Brand text left (`{{AgentName}}`, which the flow fills with "Job Description Jarvis"). White pill right; change only the pill text. Pill texts in use: `Confidential: HR Only`, `Confidential: HR &amp; Compensation`, `Action Needed`, `Returned To HRBP`.

```html
<tr><td class="px" bgcolor="#000000" style="background-color:#000000;padding:18px 24px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr>
<td class="stack" valign="middle" style="font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:19px;line-height:24px;font-weight:bold;color:#FFFFFF;">{{AgentName}}</td>
<td class="stack stack-gap" align="right" valign="middle" style="padding-left:12px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right" class="stack"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border-radius:16px;padding:7px 14px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:16px;font-weight:bold;color:#000000;white-space:nowrap;">Confidential: HR Only</td></tr></table>
</td>
</tr></table>
</td></tr>
```

### 5.2 Hero
- **Eyebrow:** the email type in caps (`NEW POSITION REQUEST`, `JOB DESCRIPTION UPDATE REQUEST`, `COMPENSATION REVIEW`).
- **H1:** who did what, in Title Case.
- **Subline:** what to do, in Title Case.
- **Meta line:** italic, with `&middot;` between parts.

```html
<tr><td class="px" align="center" style="padding:40px 32px 30px 32px;">
<p style="margin:0 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:16px;font-weight:bold;letter-spacing:2px;color:#555555;">NEW POSITION REQUEST</p>
<h1 class="h1" style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:30px;line-height:38px;font-weight:normal;color:#1A1A1A;">{{RequesterName}} Requested A New Position: {{RequestedTitle}}</h1>
<p style="margin:14px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#444444;">Review The Proposed Job Description, The Agent&#8217;s Checks And Any Flags Below, Then Choose An Action.</p>
<p style="margin:12px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:22px;font-style:italic;color:#1A1A1A;">Request #{{RequestID}} &middot; Submitted {{SubmittedDate}}</p>
</td></tr>
```

### 5.3 Info band (grey, columns)
Three hybrid columns. Each column has: an icon circle, then a column label, then content (lines, chips or stacked label/value rows), then an optional underlined link. Optional lines go in their own `<tr>` wrapped in a BLOCK, so they collapse cleanly. Full example:

```html
<tr><td class="px" bgcolor="#F4F4F4" style="background-color:#F4F4F4;padding:30px 24px 22px 24px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="176" class="col" style="width:176px;"><tr><td valign="top" class="col-pad" style="padding:0 14px 0 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">@</td></tr></table></td></tr><tr><td style="padding:14px 0 10px 0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:13px;line-height:17px;font-weight:bold;letter-spacing:1.5px;color:#1A1A1A;">REQUESTED BY</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;color:#1A1A1A;">{{RequesterName}}</td></tr><!--BLOCK:RequesterTitle--><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:20px;color:#444444;">{{RequesterTitle}}</td></tr><!--/BLOCK:RequesterTitle--><!--BLOCK:RequesterDept--><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:20px;color:#444444;">{{RequesterDept}}</td></tr><!--/BLOCK:RequesterDept--><tr><td style="padding-top:10px;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:20px;"><a href="mailto:{{RequesterEmail}}" target="_blank" style="color:#1A1A1A;text-decoration:underline;">Email {{RequesterName}}</a></td></tr></table></td></tr></table>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="184" class="col" style="width:184px;"><tr><td valign="top" class="col-pad" style="padding:0 12px 0 14px;border-left:1px solid #8C8C8C;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">?</td></tr></table></td></tr><tr><td style="padding:14px 0 10px 0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:13px;line-height:17px;font-weight:bold;letter-spacing:1.5px;color:#1A1A1A;">WHY IT&#8217;S NEEDED</td></tr><tr><td>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;">{{BusinessReasonCategory}}</td></tr></table></td></tr></table>
<!-- Request type: keep RequestTypeStandard when the type is New, otherwise keep RequestTypeReview. -->
<!--BLOCK:RequestTypeStandard--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;">Type: {{RequestType}}</td></tr></table></td></tr></table><!--/BLOCK:RequestTypeStandard--><!--BLOCK:RequestTypeReview--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border:1px solid #C99A2E;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;font-weight:bold;color:#7A5200;">&#9632; Type: {{RequestType}}</td></tr></table></td></tr></table><!--/BLOCK:RequestTypeReview-->
</td></tr></table></td></tr></table>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="184" class="col" style="width:184px;"><tr><td valign="top" class="col-pad" style="padding:0 12px 0 14px;border-left:1px solid #8C8C8C;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#167;</td></tr></table></td></tr><tr><td style="padding:14px 0 10px 0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:13px;line-height:17px;font-weight:bold;letter-spacing:1.5px;color:#1A1A1A;">POSITION AT A GLANCE</td></tr><tr><td style="padding:0 0 8px 0;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#555555;">DEPARTMENT</p><p style="margin:2px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:19px;color:#1A1A1A;">{{Department}}</p></td></tr><tr><td style="padding:0 0 8px 0;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#555555;">REPORTS TO</p><p style="margin:2px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:19px;color:#1A1A1A;">{{ReportsTo}}</p></td></tr><tr><td style="padding:0 0 8px 0;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#555555;">DIRECT REPORTS</p><p style="margin:2px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:19px;color:#1A1A1A;">{{DirectReports}}</p></td></tr><tr><td style="padding:0 0 8px 0;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#555555;">PEOPLE LEADERSHIP</p><p style="margin:2px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:19px;color:#1A1A1A;">{{PeopleLeadership}}</p></td></tr></table></td></tr></table>
</td></tr>
```

Column wrapper on its own (the first column has no divider):

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="176" class="col" style="width:176px;"><tr><td valign="top" class="col-pad" style="padding:0 14px 0 0;"><!-- first column content --></td></tr></table>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="184" class="col" style="width:184px;"><tr><td valign="top" class="col-pad" style="padding:0 12px 0 14px;border-left:1px solid #8C8C8C;"><!-- next column content --></td></tr></table>
```

Column label row and stacked label/value row:

```html
<tr><td style="padding:14px 0 10px 0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:13px;line-height:17px;font-weight:bold;letter-spacing:1.5px;color:#1A1A1A;">COLUMN LABEL</td></tr>
```

```html
<tr><td style="padding:0 0 8px 0;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#555555;">LABEL</p><p style="margin:2px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:19px;color:#1A1A1A;">Value</p></td></tr>
```

### 5.4 Icon circle
A 40px circle with the glyph centered. Use the four schemes for section headings. The solid dark circle is only for the single featured section, and the solid green one only for positive status bands.

```html
<!-- info (default) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#167;</td></tr></table>
<!-- review -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FFF1CC" style="width:40px;height:40px;border-radius:20px;background-color:#FFF1CC;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#7A5200;">&#8594;</td></tr></table>
<!-- attention -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FDE8E4" style="width:40px;height:40px;border-radius:20px;background-color:#FDE8E4;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#A12A12;">&#215;</td></tr></table>
<!-- neutral -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#E6E6E6" style="width:40px;height:40px;border-radius:20px;background-color:#E6E6E6;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#3D3D3D;">&#8220;</td></tr></table>
<!-- solid dark: the one featured section only -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#1A1A1A" style="width:40px;height:40px;border-radius:20px;background-color:#1A1A1A;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#FFFFFF;">&#182;</td></tr></table>
<!-- solid green: positive status bands only -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#00843D" style="width:40px;height:40px;border-radius:20px;background-color:#00843D;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#FFFFFF;">&#10003;</td></tr></table>
<!-- small 28px step number -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="28" height="28" align="center" valign="middle" bgcolor="#DCE6F3" style="width:28px;height:28px;border-radius:14px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:28px;font-weight:bold;color:#2B63B5;">1</td></tr></table>
```

### 5.5 Section wrapper
Each section is one row. Choose the divider variant according to section 4.2.

```html
<!-- white section, with the divider line above it -->
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;border-top:1px solid #E3E3E3;"><!-- heading + content --></td></tr>

<!-- white section, no divider (first white section after a band or card) -->
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;"><!-- heading + content --></td></tr>

<!-- grey band section -->
<tr><td class="px" bgcolor="#F4F4F4" style="background-color:#F4F4F4;padding:30px 24px 28px 24px;"><!-- heading + content --></td></tr>
```

### 5.6 Section heading
An icon, then a label (caps) and a subline (Title Case). An optional badge sits in a right-hand cell. The badge's scheme should match the icon's scheme (attention icon with ATTENTION badge, and so on).

```html
<!-- plain -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#8801;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">SECTION LABEL</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">Subline In Title Case.</p></td></tr></table>
<!-- with a status badge on the right -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FFF1CC" style="width:40px;height:40px;border-radius:20px;background-color:#FFF1CC;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#7A5200;">&#8594;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">SECTION LABEL</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">Subline In Title Case.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#7A5200;white-space:nowrap;">&#9632; REVIEW</td></tr></table></td></tr></table>
```

### 5.7 Badges
Uppercase with a prefix glyph. Pick by severity: **attention** (problems: overlap, blocked), **review** (needs judgment), **info** (context), **positive** (passed a check), **RESTRICTED** (HR-only data), **START HERE** (the featured section only, at most one per email). Solid status pills are for per-item statuses inside item cards; their background comes from a color placeholder.

```html
<!-- ATTENTION -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FDE8E4" style="background-color:#FDE8E4;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#A12A12;white-space:nowrap;">&#9650; ATTENTION</td></tr></table>
<!-- REVIEW -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#7A5200;white-space:nowrap;">&#9632; REVIEW</td></tr></table>
<!-- INFO -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E6E6E6" style="background-color:#E6E6E6;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#3D3D3D;white-space:nowrap;">&#9679; INFO</td></tr></table>
<!-- RESTRICTED -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#1A1A1A" style="background-color:#1A1A1A;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#FFFFFF;white-space:nowrap;">RESTRICTED</td></tr></table>
<!-- POSITIVE (e.g. CONSISTENT) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E7F3EC" style="background-color:#E7F3EC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#0B4F28;white-space:nowrap;">&#10003; CONSISTENT</td></tr></table>
<!-- START HERE (featured section only) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#2B63B5" style="background-color:#2B63B5;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#FFFFFF;white-space:nowrap;">START HERE</td></tr></table>
<!-- solid status pill used inside item cards (white text; background chosen per item) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#5F6368" style="background-color:#5F6368;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:15px;font-weight:bold;color:#FFFFFF;white-space:nowrap;">AS INDICATED</td></tr></table>
```

### 5.8 Chips
Short tags, floated so they wrap. Repeated chips sit inside one `<td>` of their own.

```html
<!-- neutral chip -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;">Chip text</td></tr></table></td></tr></table>
<!-- review chip -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border:1px solid #C99A2E;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;font-weight:bold;color:#7A5200;">&#9632; Type: Expanded</td></tr></table></td></tr></table>
<!-- flag chip (inside the amber flags band) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #C99A2E;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#3D2B00;">&#9873; Flag label</td></tr></table></td></tr></table>
<!-- label + value chip -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;"><span style="color:#555555;">Family</span> Specialist</td></tr></table></td></tr></table>
```

### 5.9 Status bands
**Flags or no flags** (mutually exclusive): an amber band with a count bubble, a label, a subline, flag chips and a white list box that holds flow-built HTML; or a calm green band.

```html
<!--BLOCK:Flags-->
<tr><td class="px" bgcolor="#FFF1CC" style="background-color:#FFF1CC;padding:22px 24px 20px 24px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr>
<td width="56" valign="top" style="width:56px;padding-right:16px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="56" height="56" align="center" valign="middle" bgcolor="#7A5200" style="width:56px;height:56px;border-radius:28px;background-color:#7A5200;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:26px;line-height:56px;font-weight:bold;color:#FFFFFF;">{{FlagCount}}</td></tr></table>
</td>
<td valign="top">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<tr><td style="font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#4A3200;">FLAGS RAISED</td></tr>
<tr><td style="padding:4px 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#4A3200;">This Request Needs A Closer Look. Each Flag Is Explained Further Down.</td></tr>
<tr><td>
<!--REPEAT:FlagChip--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #C99A2E;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#3D2B00;">&#9873; {{FlagChip}}</td></tr></table></td></tr></table><!--/REPEAT:FlagChip-->
</td></tr>
<tr><td style="padding-top:8px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#FFFFFF" class="rich" style="background-color:#FFFFFF;border:1px solid #E8C77A;border-radius:6px;padding:14px 16px 6px 16px;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:21px;color:#3D2B00;">{{FlagListHtml}}</td></tr></table>
</td></tr>
</table>
</td>
</tr></table>
</td></tr>
<!--/BLOCK:Flags-->
<!--BLOCK:NoFlags-->
<tr><td class="px" bgcolor="#E7F3EC" style="background-color:#E7F3EC;padding:20px 24px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr>
<td width="40" valign="middle" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#00843D" style="width:40px;height:40px;border-radius:20px;background-color:#00843D;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#FFFFFF;">&#10003;</td></tr></table></td>
<td valign="middle">
<p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#0B4F28;">NO FLAGS RAISED</p>
<p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#0B4F28;">Standard New Position Request. Nothing Needs Extra Attention.</p>
</td>
</tr></table>
</td></tr>
<!--/BLOCK:NoFlags-->
```

**Negative banner** (from the decline email, for "Not Approved" or a similar outcome):

```html
<tr><td class="px" bgcolor="#FDE8E4" style="background-color:#FDE8E4;padding:20px 24px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr>
<td width="40" valign="middle" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#A12A12" style="width:40px;height:40px;border-radius:20px;background-color:#A12A12;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:22px;line-height:40px;font-weight:bold;color:#FFFFFF;">&#215;</td></tr></table></td>
<td valign="middle">
<p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#7A1E0E;">NOT APPROVED</p>
<p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#7A1E0E;">No Changes Were Made To The Job Description.</p>
</td>
</tr></table>
</td></tr>
```

### 5.10 Featured action card (the document card)
This is the most important block in an email whose purpose is to open something. It has a **2px `#1A1A1A` border, a solid dark icon circle, a START HERE badge**, the file name (which may break across lines), a muted "Also attached" note, the primary dark button plus a secondary outline button, and a closing instruction line in 14/21 `#333333` above a divider. **Only one featured card per email.**

```html
<tr><td class="px" style="padding:30px 24px 6px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #1A1A1A;border-radius:8px;"><tr><td style="padding:22px 22px 20px 22px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#1A1A1A" style="width:40px;height:40px;border-radius:20px;background-color:#1A1A1A;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#FFFFFF;">&#182;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">JOB DESCRIPTION DOCUMENT</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">The Complete Proposed Job Description.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#2B63B5" style="background-color:#2B63B5;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#FFFFFF;white-space:nowrap;">START HERE</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding:18px 0 4px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;color:#1A1A1A;word-break:break-word;overflow-wrap:anywhere;">{{DocName}}</td></tr><tr><td style="padding:0 0 16px 0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:20px;color:#555555;">Also attached to this email.</td></tr><tr><td>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#1A1A1A" style="background-color:#1A1A1A;border:2px solid #1A1A1A;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{DocViewUrl}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#FFFFFF;text-decoration:none;border-radius:24px;">Open In Word</a></td></tr></table></td></tr></table>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #1A1A1A;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{DocDownloadUrl}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#1A1A1A;text-decoration:none;border-radius:24px;">Download</a></td></tr></table></td></tr></table>
</td></tr><tr><td style="padding-top:6px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;border-top:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:21px;color:#333333;">Review the new job description here, and return to this email after reviewing it to Approve or Decline the request.</td></tr></table></td></tr></table></td></tr></table></td></tr>
```

Fallback state (no document): amber icon and a `#E0B54A` border, with no START HERE badge.

```html
<tr><td class="px" style="padding:30px 24px 6px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #E0B54A;border-radius:8px;"><tr><td style="padding:22px 22px 20px 22px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FFF1CC" style="width:40px;height:40px;border-radius:20px;background-color:#FFF1CC;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#7A5200;">!</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">JOB DESCRIPTION DOCUMENT</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">The Document Could Not Be Generated.</p></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding:16px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#333333;">The job description document couldn&#8217;t be generated for this request. Open the request in SharePoint to review the proposed text.</td></tr><tr><td style="padding:12px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;"><a href="{{RequestItemUrl}}" target="_blank" style="color:#1A1A1A;text-decoration:underline;">Open Request In SharePoint</a></td></tr></table></td></tr></table></td></tr>
```

Card wrapper on its own (featured, then standard):

```html
<tr><td class="px" style="padding:30px 24px 6px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #1A1A1A;border-radius:8px;"><tr><td style="padding:22px 22px 20px 22px;"><!-- card content --></td></tr></table></td></tr>

<tr><td class="px" style="padding:30px 24px 6px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #CFCFCF;border-radius:8px;"><tr><td style="padding:22px 22px 20px 22px;"><!-- card content --></td></tr></table></td></tr>
```

### 5.11 Agent analysis box
Always labelled `&#9679; AGENT ANALYSIS &middot; WHAT IT IS`. Use it for anything the AI produced: summaries, assessments, comparisons, suggestions. Never style the agent's words like a person's words.

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#EAF1FB" style="background-color:#EAF1FB;border-radius:6px;padding:14px 16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#2A4F8A;">&#9679; AGENT ANALYSIS &middot; WHAT THIS MEANS</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1F2A37;">The agent&#8217;s neutral analysis goes here.</td></tr></table></td></tr></table>
```

The summary section is a white section with no rule, and its agent box has larger text (16/26) and more padding (18px 20px):

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:26px 24px 28px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#8801;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">HR SUMMARY</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">The agent&#8217;s overview of the newly proposed job description.</p></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#EAF1FB" style="background-color:#EAF1FB;border-radius:6px;padding:18px 20px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#2A4F8A;">&#9679; AGENT ANALYSIS &middot; SUMMARY FOR HR</td></tr><tr><td class="rich" style="font-family:Arial,Helvetica,sans-serif;font-size:16px;line-height:26px;color:#1F2A37;">{{HRSummary}}</td></tr></table></td></tr></table></td></tr></table></td></tr>
```

### 5.12 Quote card (a person's words)
White, with a `#D4D4D4` border and a green opening quote mark. The label is `WHOSE WORDS &middot; WHAT` (`MANAGER&#8217;S WORDS &middot; …`, `HR&#8217;S WORDS`, `YOUR WORDS &middot; BUSINESS REASON`, `HR OPS&#8217; WORDS`). The text is italic. Decision reasons that the reader must act on use the **non-italic 16px** variant. To attribute the quote, add a right-aligned `&mdash; {{Name}}` row (14/20 `#555555`) under the card.

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; DAY-TO-DAY WORK</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">The person&#8217;s own words go here.</td></tr></table></td></tr></table>
<!-- decision-reason variant (e.g. HR'S WORDS): 16px/25px, NOT italic -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">HR&#8217;S WORDS</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:16px;line-height:25px;color:#1A1A1A;">Reasons go here.</td></tr></table></td></tr></table>
```

Several stacked quote cards (12px apart) in one section:

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#E6E6E6" style="width:40px;height:40px;border-radius:20px;background-color:#E6E6E6;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#3D3D3D;">&#8220;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">IN THE MANAGER&#8217;S WORDS</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">What The Manager Told The Agent About The Role.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E6E6E6" style="background-color:#E6E6E6;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#3D3D3D;white-space:nowrap;">&#9679; INFO</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; DAY-TO-DAY WORK</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">{{ManagerDailyWork}}</td></tr></table></td></tr></table></td></tr><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; WHAT THE ROLE OWNS</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">{{ManagerOwnedScope}}</td></tr></table></td></tr></table></td></tr><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; DECISIONS AND ESCALATIONS</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">{{ManagerDecisions}}</td></tr></table></td></tr></table></td></tr></table></td></tr>
```

### 5.13 Label/value rows and the two-column grid
Use these for record data. Labels are caps, 12px, `#555555`. Values are 15px `#1A1A1A`. Rows are separated by a bottom rule. A pending value can be shown as `<span style="color:#555555;font-style:italic;">Determined by HR Ops</span>`. A qualifier after a value uses `<span style="font-family:Arial,Helvetica,sans-serif;font-size:12px;color:#555555;">(indicated)</span>`.

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">LABEL ONE</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">Value</td></tr><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">LABEL TWO</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">Value</td></tr></table>
```

The two-column grid inside a grey restricted band, with a RESTRICTED badge:

```html
<tr><td class="px" bgcolor="#F4F4F4" style="background-color:#F4F4F4;padding:30px 24px 28px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">#</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">CLASSIFICATION</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">New Position: To Be Determined By HR. Restricted: Do Not Share With The Requester.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#1A1A1A" style="background-color:#1A1A1A;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#FFFFFF;white-space:nowrap;">RESTRICTED</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="258" class="col" style="width:258px;"><tr><td valign="top" class="col-pad" style="padding:0 14px 0 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="118" valign="top" style="width:118px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">JOB CODE</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;"><span style="color:#555555;font-style:italic;">Determined by HR Ops</span></td></tr><tr><td width="118" valign="top" style="width:118px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">GRADE</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;"><span style="color:#555555;font-style:italic;">Determined by HR Ops</span></td></tr><tr><td width="118" valign="top" style="width:118px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">SALARY TYPE</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;"><span style="color:#555555;font-style:italic;">Determined by HR Ops</span></td></tr><tr><td width="118" valign="top" style="width:118px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">STATUS</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">{{Status}}</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="286" class="col" style="width:286px;"><tr><td valign="top" class="col-pad" style="padding:0 0 0 14px;border-left:1px solid #8C8C8C;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">PEOPLE MGMT</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">{{PeopleMgmt}} <span style="font-family:Arial,Helvetica,sans-serif;font-size:12px;color:#555555;">(indicated)</span></td></tr><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">SALES TYPE</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">{{SalesType}} <span style="font-family:Arial,Helvetica,sans-serif;font-size:12px;color:#555555;">(indicated)</span></td></tr><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">RELATIONSHIP MGR</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">{{RelationshipMgr}} <span style="font-family:Arial,Helvetica,sans-serif;font-size:12px;color:#555555;">(indicated)</span></td></tr><tr><td width="150" valign="top" style="width:150px;padding:9px 12px 9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">NMLS REQUIRED</td><td valign="top" style="padding:9px 0;border-bottom:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">{{NMLS}} <span style="font-family:Arial,Helvetica,sans-serif;font-size:12px;color:#555555;">(indicated)</span></td></tr></table></td></tr></table></td></tr>
</table></td></tr>
```

### 5.14 Item cards with a header and a status chip (repeatable)
One card per item: a bold title with a status chip on the right, then label/value rows divided by rules. The chip colors come from per-item color placeholders. Full section with the attention badge, the agent box and an optional quote:

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FDE8E4" style="width:40px;height:40px;border-radius:20px;background-color:#FDE8E4;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#A12A12;">&#8776;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">SIMILAR EXISTING JOBS</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">How This Position Compares With Jobs That Already Exist.</p></td><td valign="top" align="right" style="padding-left:10px;"><!--BLOCK:ComparisonOverlap--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FDE8E4" style="background-color:#FDE8E4;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#A12A12;white-space:nowrap;">&#9650; {{ComparisonStatusLabel}}</td></tr></table><!--/BLOCK:ComparisonOverlap--><!--BLOCK:ComparisonDistinct--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E6E6E6" style="background-color:#E6E6E6;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#3D3D3D;white-space:nowrap;">&#9679; {{ComparisonStatusLabel}}</td></tr></table><!--/BLOCK:ComparisonDistinct--></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<!--REPEAT:ComparedJob--><tr><td style="padding:0 0 12px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:8px;"><tr><td style="padding:14px 16px 6px 16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td valign="middle" style="padding-bottom:10px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;color:#1A1A1A;">{{ComparedTitle}}</td><td valign="middle" align="right" style="padding-left:10px;padding-bottom:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="{{ComparedSimilarityBg}}" style="background-color:{{ComparedSimilarityBg}};border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:{{ComparedSimilarityColor}};white-space:nowrap;">{{ComparedSimilarity}} SIMILARITY</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="92" valign="top" style="width:92px;padding:8px 10px 8px 0;border-top:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">SHARED</td><td valign="top" style="padding:8px 0;border-top:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:21px;color:#1A1A1A;">{{ComparedShared}}</td></tr><tr><td width="92" valign="top" style="width:92px;padding:8px 10px 8px 0;border-top:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:19px;font-weight:bold;letter-spacing:1px;color:#555555;">DIFFERENT</td><td valign="top" style="padding:8px 0;border-top:1px solid #E3E3E3;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:21px;color:#1A1A1A;">{{ComparedDifferent}}</td></tr></table></td></tr></table></td></tr><!--/REPEAT:ComparedJob-->
</table></td></tr><tr><td style="padding-top:4px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#EAF1FB" style="background-color:#EAF1FB;border-radius:6px;padding:14px 16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#2A4F8A;">&#9679; AGENT ANALYSIS &middot; WHAT THIS MEANS</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1F2A37;">{{ComparisonAssessment}}</td></tr></table></td></tr></table></td></tr><!--BLOCK:ComparisonResponse--><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; RESPONSE TO THE OVERLAP</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">{{ComparisonManagerResponse}}</td></tr></table></td></tr></table></td></tr><!--/BLOCK:ComparisonResponse--></table></td></tr>
```

Empty state for the same section (a one-line neutral row):

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:24px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#E6E6E6" style="width:40px;height:40px;border-radius:20px;background-color:#E6E6E6;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#3D3D3D;">&#8776;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">SIMILAR EXISTING JOBS</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">No closely related existing jobs were found.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E6E6E6" style="background-color:#E6E6E6;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#3D3D3D;white-space:nowrap;">&#9679; INFO</td></tr></table></td></tr></table></td></tr>
```

### 5.15 Two-box item card (repeatable)
A header with a solid status pill. Below it, a grey "what was stated" box on the left and an optional quote box on the right (an item-level block). The boxes stack on phones.

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px 16px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FFF1CC" style="width:40px;height:40px;border-radius:20px;background-color:#FFF1CC;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#7A5200;">&#8596;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">MANAGER-INDICATED CLASSIFICATIONS</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">What The Manager Said. HR Makes The Final Determination.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#7A5200;white-space:nowrap;">&#9632; REVIEW</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<!--REPEAT:Indicated--><tr><td style="padding:0 0 12px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:8px;"><tr><td style="padding:14px 16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td valign="middle" style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;color:#1A1A1A;">{{IndicatedField}}</td><td valign="middle" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="{{IndicatedChipBg}}" style="background-color:{{IndicatedChipBg}};border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:15px;font-weight:bold;color:#FFFFFF;white-space:nowrap;">{{IndicatedStatus}}</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="250" class="col" style="width:250px;"><tr><td valign="top" class="col-pad" style="padding:0 6px 0 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#F4F4F4" style="background-color:#F4F4F4;border-radius:6px;padding:10px 12px;"><p style="margin:0 0 4px 0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.2px;color:#555555;">WHAT THE MANAGER INDICATED</p><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;font-weight:bold;color:#1A1A1A;">{{IndicatedValue}}</p></td></tr></table></td></tr></table><!--BLOCK:IndicatedNotes--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left" width="250" class="col" style="width:250px;"><tr><td valign="top" class="col-pad" style="padding:0 0 0 6px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;padding:9px 12px;"><p style="margin:0 0 4px 0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.2px;color:#3D3D3D;"><span style="color:#00843D;">&#8220;</span> MANAGER&#8217;S WORDS</p><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:21px;font-style:italic;color:#1A1A1A;">{{IndicatedNotes}}</p></td></tr></table></td></tr></table><!--/BLOCK:IndicatedNotes--></td></tr></table></td></tr></table></td></tr><!--/REPEAT:Indicated-->
</table></td></tr></table></td></tr>
```

### 5.16 Grey panel with part chips, and finding rows
A grey panel holds a label, a large bold value and label+value chips. Finding rows have a rule chip above a sentence and are divided by rules. This example also shows result-badge block pairs in the heading.

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FFF1CC" style="width:40px;height:40px;border-radius:20px;background-color:#FFF1CC;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#7A5200;">&#8594;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">TITLE AND LEVEL REVIEW</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">The Agent Checked The Requested Title Against Title And Level Governance.</p></td><td valign="top" align="right" style="padding-left:10px;"><!--BLOCK:TitleConsistent--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#E7F3EC" style="background-color:#E7F3EC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#0B4F28;white-space:nowrap;">&#10003; {{TitleResultLabel}}</td></tr></table><!--/BLOCK:TitleConsistent--><!--BLOCK:TitleConcerns--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FFF1CC" style="background-color:#FFF1CC;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#7A5200;white-space:nowrap;">&#9632; {{TitleResultLabel}}</td></tr></table><!--/BLOCK:TitleConcerns--></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#F4F4F4" style="background-color:#F4F4F4;border-radius:6px;padding:14px 16px 10px 16px;"><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#555555;">REQUESTED TITLE</p><p style="margin:4px 0 10px 0;font-family:Arial,Helvetica,sans-serif;font-size:17px;line-height:24px;font-weight:bold;color:#1A1A1A;">{{RequestedTitle}}</p><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td>
<!--BLOCK:TitleFamily--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;"><span style="color:#555555;">Family</span> {{TitleFamily}}</td></tr></table></td></tr></table><!--/BLOCK:TitleFamily--><!--BLOCK:TitleLevel--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;"><span style="color:#555555;">Level</span> {{TitleLevel}}</td></tr></table></td></tr></table><!--/BLOCK:TitleLevel--><!--BLOCK:TitleTier--><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 6px 6px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:5px 11px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:17px;color:#1A1A1A;"><span style="color:#555555;">Tier</span> {{TitleTier}}</td></tr></table></td></tr></table><!--/BLOCK:TitleTier-->
</td></tr></table></td></tr></table></td></tr><!--BLOCK:TitleFindings--><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<!--REPEAT:TitleFinding--><tr><td style="padding:12px 0;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #BDBDBD;border-radius:14px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:16px;font-weight:bold;color:#1A1A1A;">{{TitleFindingRule}}</td></tr></table><p style="margin:8px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1A1A1A;">{{TitleFindingText}}</p></td></tr><!--/REPEAT:TitleFinding-->
</table></td></tr><!--/BLOCK:TitleFindings--><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td bgcolor="#EAF1FB" style="background-color:#EAF1FB;border-radius:6px;padding:14px 16px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#2A4F8A;">&#9679; AGENT ANALYSIS &middot; ASSESSMENT</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1F2A37;">{{TitleAssessment}}</td></tr></table></td></tr></table></td></tr><!--BLOCK:TitleResponse--><tr><td style="padding-top:12px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:1px solid #D4D4D4;border-radius:6px;"><tr><td width="30" valign="top" style="width:30px;padding:12px 0 0 14px;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:40px;line-height:40px;font-weight:bold;color:#00843D;">&#8220;</td><td valign="top" style="padding:14px 16px 14px 8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-bottom:6px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1.5px;color:#3D3D3D;">MANAGER&#8217;S WORDS &middot; RESPONSE</td></tr><tr><td style="font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-style:italic;color:#1A1A1A;">{{TitleManagerResponse}}</td></tr></table></td></tr></table></td></tr><!--/BLOCK:TitleResponse--></table></td></tr>
```

### 5.17 Alert box
For things that were refused or must not happen: a light red box inside an attention section.

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:28px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#FDE8E4" style="width:40px;height:40px;border-radius:20px;background-color:#FDE8E4;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#A12A12;">&#215;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">BLOCKED REQUESTS</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">Asked For, Declined By The Agent, Logged For HR.</p></td><td valign="top" align="right" style="padding-left:10px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="right"><tr><td bgcolor="#FDE8E4" style="background-color:#FDE8E4;border-radius:12px;padding:4px 10px;font-family:Arial,Helvetica,sans-serif;font-size:11px;line-height:14px;font-weight:bold;letter-spacing:1px;color:#A12A12;white-space:nowrap;">&#9650; ATTENTION</td></tr></table></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding:16px 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#333333;">The manager asked for the following, which can&#8217;t be set through a new position request. <b style="color:#1A1A1A;">Nothing was set.</b> Follow up if needed.</td></tr><tr><td bgcolor="#FDF3F1" class="rich" style="background-color:#FDF3F1;border:1px solid #F0C8C0;border-radius:6px;padding:14px 16px 6px 16px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1A1A1A;">{{HardStops}}</td></tr></table></td></tr>
```

### 5.18 Long-form content card parts
For showing structured text such as a full document. Wrap the parts in a standard content card (section 5.10 wrapper, `#D4D4D4` border, padding `22px 22px 6px 22px`). Each part has a caps label and its content, and parts after the first are divided by rules. The numbered and bullet lists are table rows inside a REPEAT. Never use `<ol>` or `<ul>` for content you control.

```html
<tr><td style="padding:0 0 18px 0;"><p style="margin:0 0 8px 0;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:16px;font-weight:bold;letter-spacing:1.5px;color:#555555;">FIRST PART LABEL</p><p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1A1A1A;">Paragraph text.</p></td></tr>
<tr><td style="padding:18px 0;border-top:1px solid #E3E3E3;"><p style="margin:0 0 8px 0;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:16px;font-weight:bold;letter-spacing:1.5px;color:#555555;">NUMBERED LIST</p><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<!--REPEAT:Duty--><tr><td width="28" valign="top" style="width:28px;padding:0 0 10px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;font-weight:bold;color:#555555;">{{DutyNumber}}.</td><td valign="top" style="padding:0 0 10px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1A1A1A;">{{DutyText}}</td></tr><!--/REPEAT:Duty-->
</table></td></tr>
<tr><td style="padding:18px 0;border-top:1px solid #E3E3E3;"><p style="margin:0 0 8px 0;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:16px;font-weight:bold;letter-spacing:1.5px;color:#555555;">BULLET LIST</p><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<!--REPEAT:Experience--><tr><td width="18" valign="top" style="width:18px;padding:0 0 8px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#555555;">&#8226;</td><td valign="top" style="padding:0 0 8px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:23px;color:#1A1A1A;">{{ExperienceLine}}</td></tr><!--/REPEAT:Experience-->
</table></td></tr>
```

### 5.19 Buttons and the decision section
Each button is its own floated table, so buttons wrap on phones and are easy to add or remove (copy or delete one table). Labels are Title Case verbs.

```html
<!-- primary positive (Approve) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#00843D" style="background-color:#00843D;border:2px solid #00843D;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{ActionUrl_Approve}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#FFFFFF;text-decoration:none;border-radius:24px;">Approve</a></td></tr></table></td></tr></table>
<!-- primary neutral (Open In Word, Open The Agent, Resend) -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#1A1A1A" style="background-color:#1A1A1A;border:2px solid #1A1A1A;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{DocViewUrl}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#FFFFFF;text-decoration:none;border-radius:24px;">Open In Word</a></td></tr></table></td></tr></table>
<!-- secondary -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #1A1A1A;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{DocDownloadUrl}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#1A1A1A;text-decoration:none;border-radius:24px;">Download</a></td></tr></table></td></tr></table>
<!-- destructive -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #B3261E;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{ActionUrl_Decline}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#B3261E;text-decoration:none;border-radius:24px;">Decline</a></td></tr></table></td></tr></table>
```

The decision section: a heading with the ✓ icon, the buttons, then a 13px help line (`{{ActionHelpText}}`).

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:30px 24px 32px 24px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#10003;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">HR DECISION</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">Choose An Action For Request #{{RequestID}}.</p></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:18px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#00843D" style="background-color:#00843D;border:2px solid #00843D;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{ActionUrl_Approve}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#FFFFFF;text-decoration:none;border-radius:24px;">Approve</a></td></tr></table></td></tr></table>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#FFFFFF" style="background-color:#FFFFFF;border:2px solid #B3261E;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{ActionUrl_Decline}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#B3261E;text-decoration:none;border-radius:24px;">Decline</a></td></tr></table></td></tr></table>
</td></tr><tr><td style="padding-top:4px;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:19px;color:#555555;">{{ActionHelpText}}</td></tr></table></td></tr>
```

Numbered steps with a primary button and a contact line (from the decline email):

```html
<tr><td class="px" bgcolor="#FFFFFF" style="background-color:#FFFFFF;padding:30px 24px 32px 24px;border-top:1px solid #E3E3E3;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="40" valign="top" style="width:40px;padding-right:14px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="40" height="40" align="center" valign="middle" bgcolor="#DCE6F3" style="width:40px;height:40px;border-radius:20px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:18px;line-height:40px;font-weight:bold;color:#2B63B5;">&#8635;</td></tr></table></td><td valign="middle"><p style="margin:0;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:18px;font-weight:bold;letter-spacing:2px;color:#1A1A1A;">HOW TO RESUBMIT</p><p style="margin:4px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#555555;">Three Steps To Revise And Resubmit.</p></td></tr></table><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td style="padding-top:18px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%"><tr><td width="32" valign="top" style="width:32px;padding:0 12px 12px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="28" height="28" align="center" valign="middle" bgcolor="#DCE6F3" style="width:28px;height:28px;border-radius:14px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:28px;font-weight:bold;color:#2B63B5;">1</td></tr></table></td><td valign="top" style="padding:4px 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">Review HR&#8217;s comments and the suggested fixes.</td></tr><tr><td width="32" valign="top" style="width:32px;padding:0 12px 12px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="28" height="28" align="center" valign="middle" bgcolor="#DCE6F3" style="width:28px;height:28px;border-radius:14px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:28px;font-weight:bold;color:#2B63B5;">2</td></tr></table></td><td valign="top" style="padding:4px 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">Open the Job Description agent and start a new update for <b>{{JobTitle}}</b>.</td></tr><tr><td width="32" valign="top" style="width:32px;padding:0 12px 12px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td width="28" height="28" align="center" valign="middle" bgcolor="#DCE6F3" style="width:28px;height:28px;border-radius:14px;background-color:#DCE6F3;font-family:Tahoma,Verdana,Segoe,sans-serif;font-size:14px;line-height:28px;font-weight:bold;color:#2B63B5;">3</td></tr></table></td><td valign="top" style="padding:4px 0 12px 0;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:21px;color:#1A1A1A;">Make the changes, then submit again.</td></tr></table></td></tr><!--BLOCK:AgentLink--><tr><td style="padding-top:8px;"><table role="presentation" cellpadding="0" cellspacing="0" border="0" align="left"><tr><td style="padding:0 10px 10px 0;"><table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" bgcolor="#1A1A1A" style="background-color:#1A1A1A;border:2px solid #1A1A1A;border-radius:24px;mso-padding-alt:12px 26px;"><a href="{{AgentUrl}}" target="_blank" style="display:inline-block;padding:12px 26px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:20px;font-weight:bold;color:#FFFFFF;text-decoration:none;border-radius:24px;">Open The Agent</a></td></tr></table></td></tr></table></td></tr><!--/BLOCK:AgentLink--><tr><td style="padding-top:14px;font-family:Arial,Helvetica,sans-serif;font-size:15px;line-height:22px;color:#333333;">Questions About This Decision? Contact HR At <a href="mailto:{{HRContactEmail}}" target="_blank" style="color:#1A1A1A;text-decoration:underline;font-weight:bold;">{{HRContactEmail}}</a>.</td></tr></table></td></tr>
```

### 5.20 Footer
Black band. Line 1 is bold white (request number and date). Lines 2+ are 12px `#C8C8C8`: who generated the email, and the confidentiality notice for HR-only emails. Recipients outside HR get no confidentiality wording. SharePoint links appear only when the recipient has access.

```html
<tr><td class="px" bgcolor="#000000" style="background-color:#000000;padding:24px 24px 26px 24px;">
<p style="margin:0;font-family:Arial,Helvetica,sans-serif;font-size:13px;line-height:20px;font-weight:bold;color:#FFFFFF;">Request #{{RequestID}} &middot; Submitted {{SubmittedDate}}</p>
<p style="margin:8px 0 0 0;font-family:Arial,Helvetica,sans-serif;font-size:12px;line-height:19px;color:#C8C8C8;">Generated by the {{AgentName}} agent.<br>Contains confidential job classification data. Do not forward outside HR.</p>
</td></tr>
```

---

## 6. Copy and voice rules

- **Case:**
  - Eyebrows, section labels, box labels and badges: UPPERCASE (written in uppercase in the HTML, not with `text-transform`).
  - H1, sublines, buttons and links: **Title Case** ("Review The Details Below, Then Choose An Action.").
  - Body sentences, help text and data: sentence case.
- **Three voices, always visually distinct:**
  1. **A person's words** (manager, HR, HR Ops): quote card.
  2. **The agent's analysis:** blue agent box with the `AGENT ANALYSIS` label.
  3. **Record data** (names, dates, codes, classification): plain label/value rows.
- **Tone:** neutral and professional. No marketing language and no exclamation marks. Never imply the agent approved or decided anything; HR makes the final call. Messages to managers stay supportive, and the status must still be unambiguous ("Not Approved").
- **Color is never the only signal.** Every colored badge, chip or band also carries words (`&#9650; ATTENTION`, `NEEDS REVIEW`).
- **Restricted data** (grade, job code, salary type, FLSA, status, people management, sales type, relationship manager, NMLS) appears only in HR-only emails, inside a grey band with a RESTRICTED badge. Never put it in an email to a manager.
- **Punctuation:** `&middot;` between parts of meta lines, `&mdash;` before attributions, curly apostrophes and quotes as entities.

---

## 7. Template conventions (for Power Automate)

- **Placeholders:**
  - Format: `{{PascalCaseName}}`, with double braces and no spaces. Names are case-sensitive.
  - The flow fills them with plain `replace()`.
  - Values arrive already HTML-escaped, with line breaks turned into `<br>`.
  - Values that arrive as HTML (lists) go in a cell with `class="rich"`.
- **Optional blocks:**
  - Format: `<!--BLOCK:Name-->…<!--/BLOCK:Name-->`. The flow keeps or removes everything between the markers.
  - Markers wrap a **complete `<tr>` or a complete `<table>`**, so removal never breaks the HTML or leaves a gap or rule.
  - Blocks may sit inside other blocks (the flow processes the outer one first), but must never overlap.
- **Repeats:**
  - Format: `<!--REPEAT:Name-->…<!--/REPEAT:Name-->` around one self-contained unit (a full `<tr>` or a full `<table>`). The flow copies it once per item.
  - **Never put a REPEAT inside a REPEAT.** Use a flow-built HTML placeholder instead (for example `{{FlagListHtml}}` holding `<p><b>Group</b></p><ul><li>…</li></ul>`).
- **Item-level block:** a BLOCK inside a REPEAT that the flow keeps or removes separately for each copy (for example `IndicatedNotes`). Use it sparingly and document it in an HTML comment.
- **Variable colors:**
  - A chip or badge that appears **once** gets a **pair of blocks**, one per state, and the flow keeps one (`TitleConsistent` / `TitleConcerns`).
  - A chip inside a **REPEAT** gets **color placeholders** (`{{ComparedSimilarityBg}}`, `{{ComparedSimilarityColor}}`, `{{IndicatedChipBg}}`), used in both `bgcolor` and `background-color`.
- **Mutually exclusive pairs:** document them with an HTML comment above them (`<!-- Flags and NoFlags are mutually exclusive -->`).
- **No sample data in the template.** Every dynamic value is a placeholder. Preview files are separate.

---

## 8. Accessibility and contrast

All text and background pairs in the palette meet WCAG AA (4.5:1 or better). Measured ratios:

| Text on background | Ratio |
|---|---|
| `#1A1A1A` on white | 17.4 |
| `#333333` on white | 12.6 |
| `#555555` on white / on `#F4F4F4` | 7.5 / 6.8 |
| White on `#00843D` (Approve) | 4.8 |
| `#B3261E` on white (Decline) | 6.5 |
| White on `#2B63B5` (START HERE) | 5.9 |
| `#2A4F8A` / `#1F2A37` on `#EAF1FB` (agent box) | 7.1 / 12.8 |
| `#7A5200` on `#FFF1CC` (review) | 6.2 |
| `#A12A12` on `#FDE8E4` (attention) | 6.2 |
| `#7A1E0E` on `#FDE8E4` (negative banner) | 8.8 |
| `#0B4F28` on `#E7F3EC` (positive) | 8.5 |
| `#3D3D3D` on `#E6E6E6` (neutral) | 8.7 |
| White on `#5F6368` / `#8A4B00` / `#7A5200` (status pills) | 6.0 / 6.8 / 6.9 |
| `#C8C8C8` on black (footer) | 12.6 |

Any new color pair must also be 4.5:1 or better. Add `role="presentation"` to every layout table.

---

## 9. QA checklist before handing back

- [ ] The skeleton is copied exactly: the head `<style>` block, the MSO wrapper, the hidden preheader, the 600px container.
- [ ] Tables only, with inline CSS and an inline font-family on every text element. No new classes, colors, fonts or radii.
- [ ] `bgcolor` and `background-color` on every colored cell.
- [ ] Buttons use the bulletproof pattern (`mso-padding-alt` plus an inline-block link).
- [ ] The file is ASCII-only (check with `grep -P '[^\x00-\x7F]'`, which should find nothing).
- [ ] Every BLOCK wraps a full `<tr>` or `<table>`; every REPEAT is self-contained; no REPEAT inside a REPEAT; every marker appears exactly once.
- [ ] Removing any optional block leaves no gap, orphan heading or double rule (check a preview with all optional blocks removed).
- [ ] Every remaining placeholder is in the placeholder list, and new names are flagged.
- [ ] At most one featured card and one START HERE badge.
- [ ] The three voices are visually distinct; agent content is always labelled.
- [ ] Color is never the only signal.
- [ ] No restricted data in emails to non-HR recipients.
- [ ] At a 375px screen width there's no sideways scroll; columns stack.
- [ ] Final size is well under 100 KB.
- [ ] Previews are filled with realistic sample data, including at least one "everything shown" and one "minimal / empty states" version.

---

## 10. Common mistakes to avoid

- Using `<div>`, flexbox or `margin` on tables for layout. Outlook ignores them; use cell padding.
- Putting a border or divider on a neighboring row, so it stays behind when an optional section is removed.
- Raw `’ “ ” · —` characters instead of entities.
- Putting a nowrap badge beside a long title on the same line (it overflows on phones).
- Emoji or arrow characters that iOS turns into emoji.
- Inventing a new badge color for one case. Pick the nearest severity.
- Rewording the agent's analysis to sound like a decision. The agent flags; HR decides.
