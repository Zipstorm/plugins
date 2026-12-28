# Plot: Talent map

Use this plot to show where profiles matching the role are located. The map
distinguishes hiring locations from comparison markets. An individual market
may carry a count from its own search or from a location bucket in the primary
search. The map can also mark a requested place whose count is unknown.

## Place the map

Use the chart image attached to the share request when available. Keep the
geography, labels and legend together. If the image is unavailable, use the
HTML returned for the same measurement or a table of its place names, count
sources and measured counts. Use the original criteria and search versions.
Leave an unresolved location in the list when its position is unknown.

```html
<figure style="margin:0 0 20px">
  <img src="{{PLOT_IMAGE_FILE}}" alt="Talent map for {{ROLE}} across {{PLACES}}" style="display:block;width:100%;height:auto">
  <figcaption>{{ROLE}} · {{CRITERIA}} · Measured {{DATE}}. {{FINDING}}</figcaption>
</figure>
```

Use the scope and date of the [measurement](../measure-and-answer.md). Quote
each place's count separately. Preserve a measured zero, and label a place
with no count as unmeasured. Markets may overlap. Every figure follows the
[evidence rules](../evidence.md).
