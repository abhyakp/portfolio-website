# Overview

This is a single-file portfolio website for Abhijith A Kumar, a Node.js and Flutter developer with 7 years of experience and 400+ projects. The website is built as a production-ready, static HTML file containing all CSS and JavaScript inline, designed to showcase development skills and projects without requiring any build tools or external dependencies.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Single-file approach**: All HTML, CSS, and JavaScript contained within a single `index.html` file for maximum portability and simplicity
- **Vanilla JavaScript**: No frameworks or libraries used, relying on native browser APIs for interactions and animations
- **Mobile-first responsive design**: CSS designed to work from 320px to 1440px+ screen widths
- **Component-based CSS structure**: Organized with CSS custom properties (CSS variables) for consistent theming and easy maintenance

## Design System
- **Color palette**: Dark theme with carefully chosen colors for accessibility
  - Primary background: `#0b1220` (dark blue)
  - Surface elements: `#0f1724` (lighter dark blue)
  - Primary accent: `#06b6a4` (teal)
  - Secondary accent: `#60a5fa` (sky blue)
  - Text colors: `#9aa4b2` (muted), `#e6eef6` (bright)
- **Typography**: System font stack for optimal performance and native feel
- **Spacing system**: Based on 8px grid system for consistent layout
- **Animation approach**: CSS-based transitions with minimal JavaScript for performance

## Content Structure
- **Semantic HTML**: Proper use of HTML5 semantic elements (`<header>`, `<main>`, `<section>`, `<footer>`)
- **SEO optimization**: Meta tags, structured data (JSON-LD), and semantic markup
- **Accessibility**: WCAG-compliant color contrast, keyboard navigation, screen reader support

## Interactive Features
- **Smooth scrolling navigation**: JavaScript-powered smooth scroll to sections
- **Mobile hamburger menu**: Toggleable mobile navigation drawer
- **Scroll-based animations**: IntersectionObserver API for triggering animations when elements come into view
- **Contact form**: mailto-based form submission for demo purposes (no backend required)

## Performance Considerations
- **Minimal dependencies**: Zero external libraries or CDNs
- **Optimized images**: Placeholder images used for development, easily replaceable
- **Efficient DOM manipulation**: Minimal JavaScript with focus on CSS-based animations
- **Progressive enhancement**: Core functionality works without JavaScript

# External Dependencies

## Placeholder Services
- **Image placeholders**: Uses `https://via.placeholder.com/` for project thumbnails and profile images
- **Email handling**: Uses `mailto:` protocol for contact form submissions (no server-side processing)

## Social Links (Configured but replaceable)
- **GitHub**: `github.com/abhijithak` (placeholder)
- **LinkedIn**: `linkedin.com/in/abhijithak` (placeholder)

## SEO and Analytics Ready
- **Structured data**: JSON-LD markup for search engines
- **Meta tags**: Comprehensive meta information for social sharing and SEO
- **Analytics integration points**: Ready for Google Analytics or similar services (can be added to `<head>`)

## Recent Updates
- **Profile Image Integration (Aug 10, 2025)**: Added Abhijith's professional profile photo to hero section with circular styling, teal border, and responsive layout
- **Resume Integration (Aug 10, 2025)**: Added downloadable PDF resume (resume.pdf) accessible via hero section download button

Note: Contact information and social links should be updated with actual information before deployment.