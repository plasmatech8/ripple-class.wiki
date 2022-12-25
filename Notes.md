The goal is to get the top/left offset required from the ripple target (`.ripple`) to the click coordinates without any problems with scrolling, non-static containers, or interference with child nodes on the click event.

```ts
// Using page coordinates and element offset from non-static parent.
// > Fails when parent of ripple target is contained inside of a non-static parent.
// > (btn.offsetLeft/Top needs to be distance from page origin, not the non-static parent)
circle.style.left = `${event.pageX - btn.offsetLeft + btn.scrollLeft - radius}px`;
circle.style.top = `${event.pageY - btn.offsetTop + btn.scrollTop - radius}px`;

// Using offset from target of the click.
// > Fails when child is clicked instead of the ripple target itself.
// > (event.offsetX/Y becomes the click offset of the child element instead of the ripple target)
circle.style.left = `${event.offsetX + btn.scrollLeft - radius}px`;
circle.style.top = `${event.offsetY + btn.scrollTop - radius}px`;

// Using client coords of the element to the client coords of the click
// > Works
const clientRect = btn.getBoundingClientRect();
circle.style.left = `${event.clientX - clientRect.left + btn.scrollLeft - radius}px`;
circle.style.top = `${event.clientY - clientRect.top + btn.scrollTop - radius}px`;
```