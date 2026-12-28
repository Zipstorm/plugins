# Plot: Company talent flow

The **Company talent flow** plot: where a company hires from and where its people go. This is the plot alone, as one block
to place in any document. What the document holds around it, and which other
plots sit beside it, is decided in [write a document](../write-a-document.md).

## What it shows

Three columns: where its people came from, the company with its current headcount in the middle, and where its alumni went; below, what its people do now, recent hires' titles and where recent leavers went.

It is drawn from one measurement: the company's talent flow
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
  <img src="{{PLOT_IMAGE_FILE}}" alt="Company talent flow: {{SCOPE}}" style="display:block;width:100%;height:auto;border:1px solid #e7e1da;border-radius:12px">
  <figcaption style="margin-top:8px;font:12px/1.45 -apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#69636f">
    <b style="color:#1d1721">Company talent flow. {{CAPTION}}</b><br>
    {{SCOPE: role or company · criteria · place}} · Measured in SeekOut on {{DATE}} · Counts are people in each bucket, never a number of moves.
  </figcaption>
</figure>
```

- **Caption.** One sentence with the plot's main figure: the largest feeder and the largest destination, each with its count.
- **Scope and date** are the measurement's own, as returned.

## Rules for its figures

These hold wherever the plot is placed, and for every sentence written about it.

- Every count is people in a bucket, never a number of moves: "312 people who previously worked at X", not "312 hires from X".
- A flow measured on a sample says so; keep that sentence beside the figures.
- Each market is measured on its own. A market where the company did not match was not measured: name it, never show 0.
- Departures are by calendar year; do not turn them into a rate.
- Every figure follows the [evidence rules](../evidence.md).
