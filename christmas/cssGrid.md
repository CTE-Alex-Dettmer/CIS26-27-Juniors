# CSS Grid Layout

    Grid Layout
        CSS layout mode that divides a webpage into a rectangular grid in which to position pages elements. Unline flexbox, this is a two-dimensional layout.

    Grid Container
        Any element that has the CSS property display set to grid to create a block-level grid container or inline-grid.
        Ex. <div style="display: grid;"></div>

    Grid Item
        A child element of a grid container that is by default placed into a single grid cell.

    grid-template-columns
        The property that defines the grid container's number of columns, and optionally, the width of each column.
        Ex. grid-template-columns: 50px 90px auto auto;
        = 4-column grid, 1st 50px wide, 2nd 90px wide, 3rd and 4th are equal widths.

    grid-template-rows
        The property that defines the grid container's number of rows, and optionally, the height of each row.
        Ex. grid-template-rows: 20px 40px;
        = 2-row grid, 1st 20px tall, 2nd 40px tall.
    
    justify-content
        The property that horizontally aligns grid items inside grid contaners using values such as start, end, center, stretch, space-between, space-around, space-evenly.

    align-content
        The property that vertically aligns the grid items inside the grid container using values: start, end, center, stretch, space-around, space-between, space-evenly.

# Controlling Grid Item Placement

    grid-row
        The property that lists the grid item's starting and ending row line numbers.
        Ex. grid-row: 1 / 3;
    
    grid-column
        The property that lists the grid item's starting and ending column line numbers.
        Ex. grid-column: 1 / 4;

    grid-area
        The property that lists the grid item's starting and ending row and column numbers.
        Ex. grid-area: 2 / 3 / 4;

# Naming Grid Items (sections)

    grid-area
    This concept names sections of the grid and allows you to assign elements to certain sections.

    grid-template-areas
    This property specifies the grid layout using the named grid items.