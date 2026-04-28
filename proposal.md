# Proposal: Scroll-Based Parallax Floating Image

## Intent

Add a floating/parallax image that moves smoothly with scroll, is symmetric, relates to fresh groceries/food delivery theme.

## Scope

**In Scope:**
- Add parallax image to Hero section
- Implement smooth scroll animation
- Ensure responsive behavior

**Out of Scope:**
- Complex multi-layer parallax
- Mobile-specific variants

## Capabilities

| Capability | Description |
|------------|-------------|
| parallax-image | Scroll-triggered floating image animation |

## Approach

JS-assisted transform parallax with 0.5x scroll speed for smooth 60fps performance. Place symmetric fresh produce basket image in Hero section (right side or centered).

## Affected Areas

- `index.html` — Add image element to Hero section
- `styles.css` — Add parallax styles and animation

## Risks

- Mobile performance varies — test on real devices
- Motion sensitivity — keep speed natural (0.3x to 0.5x)

## Rollback Plan

Remove image element from index.html and remove parallax CSS/JS from styles.css.

## Success Criteria

- [ ] Image moves smoothly with scroll at 60fps on desktop
- [ ] Symmetric composition
- [ ] Relates to fresh groceries theme
- [ ] No visual jitter during scroll