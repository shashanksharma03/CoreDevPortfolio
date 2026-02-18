# Service Presentation - Specification

## Project Overview
- **Project Name**: Automation & Digital Solutions Presentation
- **Type**: Single-page scrolling presentation website
- **Core Functionality**: Present custom software development and digital marketing services to potential B2B clients
- **Target Users**: Business owners, decision-makers at companies seeking digital transformation

## Visual & Rendering Specification

### Aesthetic Direction
**Theme**: Sophisticated dark editorial with sharp cyan/teal accents - "Professional Industrial Tech"
- Dark background (#0a0a0a) with subtle noise texture
- Sharp teal accent (#00d4aa) for CTAs and highlights
- Clean white/gray text hierarchy
- Bold display typography with refined body text

### Typography
- **Display Font**: "Instrument Serif" - elegant, distinctive serif for headlines
- **Body Font**: "DM Sans" - clean, modern sans-serif
- **Accent Font**: "JetBrains Mono" - for pricing/numbers

### Color Palette
```css
--bg-primary: #080808
--bg-secondary: #111111
--bg-card: #161616
--text-primary: #ffffff
--text-secondary: #a0a0a0
--accent: #00d4aa
--accent-dim: #00a88a
--border: #2a2a2a
```

### Layout
- Full-screen sections with smooth scroll-snap
- Large typography (4-8rem headlines)
- Generous whitespace
- Grid-based pricing cards
- Minimal decorative elements

### Motion
- Smooth scroll-triggered fade-in animations
- Staggered element reveals on section entry
- Subtle hover effects on interactive elements
- Progress indicator

## Content Structure

### Section 1: Hero
- Company/service name
- Tagline: "We Build Problem-Solving Automation"
- Brief intro about the team (you + Shashank Sharma)

### Section 2: Who We Are
- Two-person team presentation
- Your role: Custom Software Development
- Shashank's role: Digital Marketing
- "Together we transform businesses"

### Section 3: Services Overview
- Custom Software Development
- Digital Marketing & Ads
- Workflow Automation
- Industrial Solutions

### Section 4: Software Pricing
- Simple Software: ₹10-15K
- Medium Software: ₹25K
- Industrial/Full System: ₹1L+
- Feature-based pricing table

### Section 5: Problem Solving Approach
- We understand your unique workflows
- We automate the complex
- We deliver results

### Section 6: Call to Action
- Contact information
- "Let's grow your business together"

## Interaction Specification

### Navigation
- Sticky header with section dots
- Click to navigate to sections
- Keyboard arrow navigation

### Animations
- IntersectionObserver for scroll triggers
- CSS transitions for smooth reveals
- Number counting animation for prices

## Acceptance Criteria
- [ ] All sections render correctly
- [ ] Smooth scroll navigation works
- [ ] Animations trigger on scroll
- [ ] Responsive on desktop (presentation mode)
- [ ] Professional, memorable aesthetic
- [ ] All pricing clearly visible
- [ ] Contact info displayed
