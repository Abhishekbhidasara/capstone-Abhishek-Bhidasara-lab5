SkillPath - Online Learning Platform

Web Dev I, Lab Assignment 5 (Capstone: Responsive Website Project)

Theme: Online Learning Platform
Built with: HTML5 and CSS3 only (no JavaScript, no frameworks)

Description

SkillPath is a one-page landing site for an online course platform. It has these sections:

Header with logo, navigation links, skip link and a mobile menu
Hero banner with a heading, tagline and call-to-action buttons
Popular categories
Featured courses (6 cards) with a filter bar (visual only)
Student testimonials
Pricing plans (Starter, Pro, Team)
FAQ accordion
Contact form
Footer with links and social SVG icons
Breakpoints
Screen	Width	What changes
Large desktop	1400px and above	slightly larger root font size
Laptop / tablet	up to 1024px	course grid becomes 2 columns, categories 3 columns
Tablet	up to 768px	everything becomes 1 column, header collapses into a menu button
Phone	up to 480px	smaller root font size, 2 category columns, full width buttons
Layout techniques
CSS Grid for category, course, testimonial, pricing and footer layouts
Flexbox for header, hero, filter bar, contact section and card footers
CSS variables in :root for colours, fonts, spacing and shadow
Relative units (rem, %, em) with a root font size
One keyframe animation (hero text slides in) and hover transitions on cards and buttons
Mobile menu works with a hidden checkbox and a label (no JavaScript)
FAQ uses the details and summary elements
