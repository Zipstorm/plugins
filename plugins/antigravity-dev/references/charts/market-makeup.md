# Plot: Market overview

The **Market overview** plot: who makes up one market's pool. This is the plot alone, as one block
to place in any document. What the document holds around it, and which other
plots sit beside it, is decided in [write a document](../write-a-document.md).

## What it shows

The pool's size, then one ranked list each for its largest employers, titles, seniority levels, skills and locations, every bar with its count and its share of the pool.

It is drawn from one measurement: the market's makeup for the role in that place
([measure and answer](../measure-and-answer.md)).

## Getting the plot

Use the first of these that is available, and never redraw the plot from memory
or read numbers off a picture:

1. **Its image.** When the plot came as an image file with the request, that
   file is the plot: place it as it is, at full width.
2. **Its ready-made HTML.** Otherwise ask SeekOut for the same measurement with
   its ready-made HTML and paste that fragment in unchanged. This repeats a
   measurement already made, for its drawing only: keep the same role, criteria
   and places, and use the figures already in the conversation for the text.
3. **Drawn from the figures.** Only where neither can be placed (a slide tool
   that takes no image or HTML): draw it from the measurement's figures and
   check every value against them.

Do not ask the recruiter to upload anything.

## The block

Copy this block into the document where the plot belongs, once per plot. Its
styles are inline, so several blocks sit in one page without clashing. Replace
every `{{SLOT}}`.

```html
<figure style="margin:0 0 20px">
  <!-- The plot: this image, or SeekOut's HTML for the measurement pasted here unchanged in its place. -->
  <img src="{{PLOT_IMAGE_FILE}}" alt="Market overview: {{SCOPE}}" style="display:block;width:100%;height:auto;border:1px solid #e7e1da;border-radius:12px">
  <figcaption style="margin-top:8px;font:12px/1.45 -apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#69636f">
    <b style="color:#1d1721">Market overview. {{CAPTION}}</b><br>
    {{SCOPE: role or company · criteria · place}} · Measured in SeekOut on {{DATE}} · Counts are indexed profiles that match.
  </figcaption>
</figure>
```

- **Caption.** One sentence with the plot's main figure: the pool's size in the place, then the one concentration that matters (the share its largest employer or title holds).
- **Scope and date** are the measurement's own, as returned.

## Rules for its figures

These hold wherever the plot is placed, and for every sentence written about it.

- A list's buckets overlap (one person holds several skills and titles): never add them, and never call the largest bucket "the market".
- A share is of this pool only. Give it as returned; do not recompute it from rounded counts.
- When the largest title holds most of the pool and is not the role asked for, say so in the headline.
- Every figure follows the [evidence rules](../evidence.md).
