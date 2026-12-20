# Housing-value histogram demo plan

## Goal

Implement `plot_price_histogram(frame, bins=20)` in the notebook's DEMO FUNCTION cell. The function plots a count histogram of `MedHouseVal` in dollars, returns the Matplotlib figure and axes, and does not modify the input DataFrame.

## Implementation

- Convert `MedHouseVal` from units of USD 100,000 to dollars.
- Use Matplotlib histogram bars with counts, label the value and block-group count axes, and return `(figure, axes)`.
- Reject bin counts that are non-positive, non-integer, or boolean with a clear `ValueError`; otherwise rely on pandas and Matplotlib for input handling.

## Verification

- Check a tiny DataFrame: valid bins count each row, invalid bin counts raise the expected `ValueError`, and the input remains unchanged.
- For the course data, confirm the histogram counts all 20,640 rows across the default 20 bins.
