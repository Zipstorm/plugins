# Plot: Requirement trade-offs

The **Requirement trade-offs** plot: what each requirement, or each place, costs in candidates. This is the plot alone, as one block
to place in any document. What the document holds around it, and which other
plots sit beside it, is decided in [write a document](../write-a-document.md).

## What it shows

The role as written at the top as the baseline, then each changed pool with its own count and its size as a multiple or share of the baseline.

It is drawn from one measurement: pool counts: the role as written first, then each change counted with only that one thing changed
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
  <img src="{{PLOT_IMAGE_FILE}}" alt="Requirement trade-offs: {{SCOPE}}" style="display:block;width:100%;height:auto;border:1px solid #e7e1da;border-radius:12px">
  <figcaption style="margin-top:8px;font:12px/1.45 -apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#69636f">
    <b style="color:#1d1721">Requirement trade-offs. {{CAPTION}}</b><br>
    {{SCOPE: role or company · criteria · place}} · Measured in SeekOut on {{DATE}} · Counts are indexed profiles that match, each pool its own search.
  </figcaption>
</figure>
```

- **Caption.** One sentence with the plot's main figure: the baseline's count, then the single change that opens the pool most, with its count.
- **Scope and date** are the measurement's own, as returned.

## Rules for its figures

These hold wherever the plot is placed, and for every sentence written about it.

- Each pool is its own search: never add pools together.
- A changed pool is a what-if, not an accepted requirement: label it as one. It becomes criteria only when the recruiter says so.
- Give each pool's count as returned. Give its multiple of the baseline only when the measurement returned one; otherwise give the two counts and leave the multiple out. A pool with no count is "not measured" with its reason, never 0.
- A count is indexed profiles that match, never availability or interest.
- Pool counts come back without a date or a source list. The date is the day they were counted in this conversation. The sources are the pools themselves: name each by its label and say what it searched (the role, its criteria and its place).
- Every figure follows the [evidence rules](../evidence.md).
