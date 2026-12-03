# Lab 3 - Responsive Portfolio (Soyab.dev)

Lab 2 portfolio upgraded with Flexbox, CSS Grid, animations, hover effects
and responsive design. The Lab 2 look (black/yellow/green) is kept.

## Enhancements over Lab 2
- Hero: colour-changing animated text, floating profile image on the right
- Layout: float/width-% positioning replaced by Flexbox (header, hero, timeline, footer)
  and Grid (welcome cards, about, skills, projects, contact)
- Relative units: `px` replaced by `rem`, `%`, `vw`, `clamp()`; CSS variables for the theme
- Hover effects + smooth transitions on links, buttons, cards, tags, timeline, inputs
- Animations: colour change, floating image, fade-in sections, progress-bar fill
- Semantic HTML (`header`, `nav`, `section`, `footer`) + viewport meta tag

## How to view
Open `Assignment3.html` in a browser.

## Responsive behaviour (DevTools: F12 -> Ctrl+Shift+M)
| Breakpoint | Device | Behaviour |
|------------|--------|-----------|
| > 1024px | Desktop | Hero text left / image right; 3-column welcome grid; 4 skill/project cards in a row |
| <= 1024px | Laptop | Welcome cards in 2 columns |
| <= 768px | Tablet | Hero stacks (text above image); About, Contact, Welcome in 1 column |
| <= 480px | Mobile | Skill and project cards stack in 1 column |

## Files
- `Assignment3.html`, `Assignment3.css`
