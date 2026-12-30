# UI, Accessibility, and Quality Plan

## Layout and responsive behaviour
- Use a consistent spacing scale and typography hierarchy.
- Keep primary actions visually clear and predictable.
- Desktop: show board lists in a horizontal workspace.
- Tablet: preserve readable card widths and allow controlled horizontal scrolling.
- Mobile: simplify navigation and make cards and dialogs fit the viewport.

## Interaction design
- Provide visible hover, active, disabled, and focus states.
- Use restrained transitions for dialogs and list/card interactions.
- Respect `prefers-reduced-motion`.
- Keep destructive actions clearly labelled and confirm when appropriate.

## Keyboard and accessibility
- Ensure controls are reachable by keyboard.
- Use semantic buttons, headings, labels, and form controls.
- Keep focus visible and return focus sensibly after closing a dialog.
- Use Escape to close dismissible dialogs.
- Do not rely on colour alone to communicate task status.

## Edge cases
- Empty board or list.
- No search results.
- Blank or overly long titles.
- Invalid due date.
- Duplicate submissions caused by repeated clicks.
- Network timeout or server error.
- Unauthorized access or expired authentication.
- Card moved while a request is still pending.

## Quality checks
- Test the most important user journey end to end.
- Check API responses and database persistence.
- Test responsive widths.
- Check browser console and server logs.
- Verify that one user's data cannot be accessed by another user.
