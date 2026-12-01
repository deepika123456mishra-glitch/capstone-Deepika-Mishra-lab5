---

### Step 4: Copy & Paste `README.md`
Your PDF's Submission Guidelines explicitly check for these four items in `README.md`:

```markdown
# Capstone Project: Learnify — Online Learning Platform (Lab 5)

## Project Title & Theme
- **Project Title:** Learnify — Responsive Online Learning Platform
- **Theme Chosen:** Online Learning Platform

## Sections Implemented
1. **Header & Navigation:** Sticky Flexbox header featuring the Learnify brand logo, course search bar, internal navigation links, Login/Sign Up CTA buttons, and an accessible "Skip to main content" link.
2. **Hero Banner:** Full-width blue gradient banner with a bold headline, subtitle, and course search CTA form with a smooth fade-slide animation.
3. **Popular Categories Grid:** 8 interactive category cards (`Development`, `Design`, `Business`, `Languages`, `Academics`, `Music`, `Lifestyle`, `Science`) arranged with CSS Grid.
4. **Featured Courses & Visual Filters:** `<aside>` filter controls (`Level`, `Price`, `Certificate` checkbox) paired with a 3-column CSS Grid of course cards containing thumbnails, instructor names, star ratings, and pricing.
5. **Student Testimonials & Pricing Plans:** Three-column CSS Grid cards showcasing learner reviews and transparent subscription tiers (`Starter`, `Pro Learner`, `Team`).
6. **Inquiry Form & Footer:** Accessible contact form (`<label>`, `required`, `placeholder`) and a responsive Flexbox footer with navigation links and inline SVG social icons.

## Breakpoints & Layout Techniques Used
- **Layout Techniques:** CSS Flexbox (header, search bars, card footers, main footer) and CSS Grid (categories, courses, testimonials, pricing), `:root` CSS variables, and relative units (`rem`, `%`).
- **Desktop (`>= 1024px`):** Multi-column grids (6-column categories, 3-column courses/pricing) and horizontal header layout.
- **Tablet (`<= 768px`):** Header elements stack vertically, category grid shifts to 2 columns, and course/pricing/testimonial grids collapse into 1 column.
- **Mobile (`<= 480px`):** Hero search bar stacks vertically and all grids reflow into a single column for small screens.