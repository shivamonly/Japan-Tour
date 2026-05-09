# Japan Tours - Landing Page

A cinematic, scroll-driven travel landing page for Japan tours.

## How This Website Was Built

### AI Tools Used

1. **Kimi K2.6 (Vision AI)**
   - Used to generate initial code from a Pinterest reference image
   - Analyzed the design and converted it to React + Tailwind code
   - Created the base layout, sections, and visual hierarchy

2. **Claude Code (Development AI)**
   - Refined and enhanced the Kimi-generated code
   - Added Framer Motion scroll animations
   - Integrated Lenis smooth scrolling
   - Fixed bugs (hero z-index layering, parallax timing)
   - Applied glassmorphism and UI polish
   - Made it Netlify-ready

### Development Workflow

1. **Reference Phase**: Found a Japan travel website design on Pinterest
2. **Generation Phase**: Fed the image to Kimi K2.6 to generate initial code
3. **Refinement Phase**: Ran `npm install` + `npm run dev` to test locally
4. **Enhancement Phase**: Used Claude to add scroll animations and fix issues
5. **Deployment Phase**: Added netlify.toml for Netlify deployment

## What Worked Well

✅ **Vision AI (Kimi)** - Great for converting visual designs to code  
✅ **Scroll animations** - Framer Motion provides smooth 60fps effects  
✅ **Smooth scroll** - Lenis integration works seamlessly  
✅ **Responsive design** - Tailwind makes mobile-first easy  
✅ **Component-based** - React makes code reusable and maintainable  
✅ **Reduced motion support** - Accessibility for motion-sensitive users  

## Implemented Improvements

1. **Reduced Motion Support**
   - Added `useReducedMotion` hook for accessibility
   - Animations disabled when user prefers reduced motion
   - Applied to Hero and About sections

2. **Accessibility**
   - Added ARIA labels to sections, navigation, buttons
   - Semantic HTML structure

3. **Smooth Scroll**
   - Integrated Lenis for smooth scrolling experience

## Tech Stack

| Category | Technology |
|----------|------------|
| Frontend | React 19, TypeScript |
| Build | Vite |
| Styling | Tailwind CSS |
| Animation | Framer Motion, GSAP |
| Smooth Scroll | Lenis |
| Deployment | Netlify |

## Getting Started

```bash
# Install dependencies
npm install

# Start development
npm run dev

# Build for production
npm run build
```

## Deployment

1. Push to GitHub
2. Connect repo to Netlify
3. Auto-detected settings:
   - Build: `npm run build`
   - Publish: `dist`

## Project Structure

```
app/
├── src/
│   ├── components/      # Reusable components (CustomCursor, UI)
│   ├── sections/        # Page sections (Hero, About, Contact, etc.)
│   ├── hooks/          # Custom hooks (useLenis, useReducedMotion, use-mobile)
│   ├── pages/          # Page components
│   ├── lib/            # Utilities
│   └── index.css       # Global styles
├── public/images/      # Static images
└── netlify.toml        # Deployment config
```

## License

© 2026 Japan Tours. All rights reserved.