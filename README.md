# Drag and Drop

A drag-and-drop board: type an item, drop it in a column, move it between columns by dragging.

## What it does

- Adds a new draggable item to the first column from the input.
- Uses the HTML5 drag-and-drop API (`dragstart`, `dragover`, `drop`) to move items between the columns.
- Marks the column under the cursor while dragging, so the drop target is obvious.

## Stack

HTML, CSS and vanilla JavaScript.

## Run it

Open `index.html`.

## Files

- `index.html` - columns and input
- `main.js` - add item, drag state, drop handling
- `style.css` - layout and drag styling
