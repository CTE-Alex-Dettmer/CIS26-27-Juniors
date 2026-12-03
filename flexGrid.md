Flexible Box (flexbox)

    A CSS layout mode that provides an efficient way to lay out elements in a container so the elements behave predictably when the container is resized or viewed on a different screen.

Flex Container

    An element that has the CSS property of 'display' set to flex.
        .items {
            display: flex;
        }

Flex Item

    A child element of a flex container that is positioned and sized according to various CSS flexbox properties.

# Flex Container Properties

flex-direction

    This property defines the direction of flex items within the container using values such as row, row-reverse, column, and column reverse.

gap

    This property defines the space between flex items.

justify-content

    This property justifies the flex items within the container using values such as flex-start, flex-end, center, space-between, space-around, and space-evenly.

flex-wrap

    This property determines if or how flex items wrap onto multiple rows in the even that the container is not wide enough to hold all items, using values such as nowrap, wrap, and wrap-reverse.

# Flex Item Properties

flex-basis

    This property sets the initial length of a flex item. The values can be auto (default), a percentage, or a length unit (px, em, rem, etc).

flex-grow

    This property sets a proportion that determines how much of the available container space should be assigned to the item in question. The default is 0, meaning the size should be based on the items.

flex-shrink

    This property sets a proportion that determines the item's minimum size. The default is 1, meaning the size should shrink at the same rate as other sizes when the container's width shrinks. A value of 0 means the item should not shrink.

# The Flex Property

flex

    This is the shorthand property for flex-grow, flex-shrink, and flex-basis, in that order.
        .item {
            flex: 0 1 auto;
        }

