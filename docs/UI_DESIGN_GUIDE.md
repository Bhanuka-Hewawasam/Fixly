# Fixly UI Design Guide

## Visual direction

Fixly uses a confident, modern service-marketplace style:
- Violet is the primary brand accent for key actions and selected states.
- Midnight navy supports high-emphasis promotional surfaces.
- Soft lilac and neutral surfaces keep information comfortable to scan.
- Green communicates success or completion.
- Amber communicates caution; red is reserved for destructive and emergency states.

## Component rules

- Prefer MaterialTheme.colorScheme for shared surfaces, text and controls.
- Use distinct, consistent category accents only for category identity; do not use accent colors as status indicators.
- Use 16–24 dp corner radii for standard cards and 24–32 dp for prominent feature cards.
- Keep primary actions visually dominant and full-width when appropriate.
- Keep navigation labels visible and preserve role-specific destinations.
- Provide loading, empty, error and success feedback for asynchronous actions.
- Avoid placeholder personal details and fabricated ratings.

## Accessibility

- Add meaningful content descriptions to informative images and controls.
- Give custom clickable controls an appropriate semantic role and action label.
- Ensure touch targets are comfortably sized.
- Keep text readable at larger system font sizes.
- Maintain sufficient contrast in both light and dark themes.
- Make keyboard navigation and form IME actions predictable.
- Never communicate emergency state through color alone.

## Responsive checks

Review compact phones, larger phones, landscape orientation, display scaling and dark mode before considering a screen complete. Verify long category names, long user names and large font settings do not cause clipping.
